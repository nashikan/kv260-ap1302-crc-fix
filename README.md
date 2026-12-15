# KV260: fix for random AP1302 firmware CRC mismatches

**日本語の説明は[下にあります](#日本語)。**

On the AMD Kria KV260 with the AR1335 camera (AP1302 ISP), loading the camera firmware randomly fails with:

```
ap1302 4-003c: CRC mismatch: expected 0xa152, got 0x....
ap1302 4-003c: Firmware load retries exceeded, aborting
```

The stock driver retries up to 3 times. If all 3 attempts fail, there is no camera until the next load.

This patch changes only the Linux driver `ap1302.c`. The firmware, the FPGA design and the kernel itself stay as they are, and the CRC check is not weakened.

## Cause

The AP1302 starts its own video output while the firmware is still being loaded. In my measurements the CRC went wrong only when an I2C write

- was in progress at a frame boundary of that output, or
- overlapped the firmware's internal stage processing.

In the 8 failed loads I compared, the data read back from the AP1302 matched the firmware file (the first 8 KiB could not be checked). So the CRC calculation seems to be disturbed, not the data. The root cause inside the chip is unknown.

The patch stops the transfer during the stage processing, and then writes in small pieces (up to 128 bytes) only in a safe part of each frame.

## Result

| | CRC mismatch on the first attempt | Camera init time |
|---|---|---|
| Stock transfer method | 11 of 48 loads | about 2.1 s (4.0 s with one retry) |
| With this patch | **0 of 160 loads** (60 of them under heavy CPU/memory/IO load) | **about 4.5 s** |

The trade-off is about 2.4 s more init time. The two rows come from separate test runs. 0 of 160 does not prove that it can never happen (95 % upper limit: 2.3 %).

What did **not** help: longer delays, I2C at 100 kHz, smaller transfers alone, the AXI IIC glitch filter, and a different I2C controller (GPIO bit-banging).

## Tested environment

One board only:

- KV260 (carrier Rev 2) with AR1335 + AP1302, I2C at 400 kHz
- Ubuntu 22.04, kernel `5.15.0-1080-xilinx-zynqmp`
- Firmware `ap1302_ar1335_single_fw.bin`, 79324 bytes, from `linux-firmware-xilinx-ap1302` 1:2.0-0ubuntu1~22.04.1
- FPGA app `kv260-smartcam`, and my own rebuild of it

With any other firmware, the driver falls back to the stock transfer method, so the fix has no effect. With another sensor mode whose frame period is not 31–36 ms, the load can fail. Use `fw_sync=0` there.

## Build and install

Run on the KV260, in the folder that contains the patch, after a reboot and **before** loading the camera FPGA app.

```bash
sudo apt install build-essential patch curl linux-headers-$(uname -r)

# 1. Get the original driver source
curl -fLo ap1302.c 'https://git.launchpad.net/~canonical-kernel/ubuntu/+source/linux-xilinx-zynqmp/+git/jammy/plain/drivers/media/i2c/ap1302.c?h=Ubuntu-xilinx-zynqmp-5.15.0-1080.84'
echo '8e039d3de697caa3c29ebb266060bb15c6f28c4fce85b52999ae32b3d9c26953  ap1302.c' | sha256sum -c

# 2. Patch and build
patch -p4 < ap1302-frame-sync-load.patch
echo 'obj-m := ap1302.o' > Makefile
make -C /lib/modules/$(uname -r)/build M=$PWD modules

# 3. Install next to the stock driver (the stock file is kept)
sudo install -D -m 644 ap1302.ko /lib/modules/$(uname -r)/updates/ap1302.ko
sudo depmod -a
modinfo -n ap1302        # must show .../updates/ap1302.ko
```

Load the camera app and check the log:

```bash
sudo xmutil unloadapp
sudo xmutil loadapp kv260-smartcam
sleep 60; sudo dmesg | grep ap1302
```

```
ap1302 4-003c: firmware loaded at attempt 1 (frame-synchronised), 4466 ms
```

This line appears only after the final CRC has matched. `(plain)` instead of `(frame-synchronised)` means that the fix was not used. The "taints kernel" messages are normal for a self-built module.

To go back to the stock driver:

```bash
sudo rm /lib/modules/$(uname -r)/updates/ap1302.ko
sudo depmod -a
sudo reboot
```

## Please note

- **If the camera init finally fails, reboot. Do not unload or switch the FPGA app.** There seems to be a separate kernel bug (use-after-free) in that case, and this patch does not fix it. For the same reason, do not unload the app while the init is still running.
- **A kernel update silently brings back the stock driver.** Rebuild for the new kernel, using the source of that version.
- This is a hobby project, not an official fix from AMD, onsemi or Canonical. No warranty. Use it at your own risk.
- The investigation and the code were done with the help of AI tools (ChatGPT and Claude Code), and tested on real hardware.

## License

GPL-2.0-only, the same as the original driver. The AP1302 firmware is not included.

---

# 日本語

AMD Kria KV260 と AR1335 カメラ（AP1302 ISP）の組み合わせで、カメラのファームウェア転送が、ときどき次のエラーで失敗する問題を避けるためのパッチです。

```
ap1302 4-003c: CRC mismatch: expected 0xa152, got 0x....
```

標準のドライバは最大3回やり直しますが、3回とも失敗するとカメラが使えません。

変更するのは Linux のドライバ `ap1302.c` だけです。ファームウェア、FPGA、カーネル本体は変えず、CRC の確認も緩めていません。

## 原因

AP1302 は、ファームウェアの転送が終わる前に、自分で映像の出力を始めます。測定した範囲では、I2C の書き込みが次のどちらかと重なったときだけ、CRC が合わなくなりました。

- 映像のフレームの境目
- ファームウェア内部の段階的な処理

失敗した8回について AP1302 から読み戻したデータは、元のファームウェアと一致していました（先頭の 8 KiB は確認できず）。データではなく、CRC の計算が乱されていると考えています。チップ内部の根本原因は分かっていません。

このパッチは、内部処理の間は転送を止め、その後は1フレームの中の安全な時間にだけ、128バイト以下ずつ書き込みます。

## 結果

| | 初回の CRC 不一致 | カメラの初期化時間 |
|---|---|---|
| 標準の転送方法 | 48回中11回 | 約2.1秒（1回やり直すと約4.0秒） |
| このパッチ | **160回中0回**（うち60回は高負荷） | **約4.5秒** |

代わりに、初期化が約2.4秒長くなります。2つの行は別々の試験の結果です。160回中0回は「絶対に起きない」という意味ではありません（95 % 信頼区間の上限は 2.3 %）。

**効果がなかったもの**：待ち時間の延長、I2C の 100 kHz 化、転送サイズを小さくするだけの変更、AXI IIC のグリッチフィルタ、別の I2C 回路（GPIO による制御）。

## 使い方

確認した環境は [Tested environment](#tested-environment)、コマンドは [Build and install](#build-and-install) を見てください。KV260 を再起動し、カメラ用の FPGA アプリを読み込む前に実行します。

`firmware loaded at attempt 1 (frame-synchronised)` と出れば成功です。`(plain)` と出た場合は、ファームウェアの版が違うなどの理由で、対策が使われていません。

## 注意

- **カメラの初期化に最終的に失敗したら、FPGA アプリを外したり切り替えたりせず、再起動してください。** 別のカーネルの不具合（use-after-free）があるようで、このパッチでは直りません。初期化の途中で外すのも避けてください。
- **カーネルを更新すると、何も表示されずに標準のドライバに戻ります。** 新しい版のソースで作り直してください。
- 1台の KV260 だけで確認した、個人の趣味の成果です。AMD、onsemi、Canonical の公式な修正ではなく、無保証です。自己責任でお使いください。
- 調査とコードの作成には AI（ChatGPT、Claude Code）を使い、実機で試験しています。

ライセンスは元のドライバと同じ GPL-2.0-only です。AP1302 のファームウェアは含めていません。
