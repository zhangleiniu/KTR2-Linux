# Flashing

These steps install upstream release v2026.12.06 and erase all Android user data.

The release image does not contain the fixes in this fork. On the test device it
found no Wi-Fi networks, so first setup could not be completed. To avoid this,
[add the fixes to `userdata`](BUILD.md#adding-the-fixes-to-the-release-image)
after step 2 and use the modified image in step 3.

## Before you start

- **Partition table.** The device must match the scatter file:

  | Partition | Address | Size in scatter |
  |---|---|---|
  | `boot_a` | `0x29a00000` | 64 MiB |
  | `init_boot_a` | `0x31a00000` | 8 MiB |
  | `userdata` | `0x28d000000` | 16 GiB |

  Reading the addresses needs root on Android. Do not flash if they differ.
- **Backup.** Save `boot_a`, `init_boot_a` and the calibration partitions
  (`nvram`, `nvdata`, `nvcfg`, `proinfo`, `protect1`, `protect2`). Keep them
  private: they contain device identifiers.
- **Way back.** Returning to Android needs the stock `userdata.img`, which we
  could not find publicly. Get it first if you may want to go back.

## Rules

- Use `Download Only`. Never use `Format All` or `Firmware Upgrade`, even if an
  error message suggests it.
- Write only the three partitions above.

## Steps

The one-click flasher passes the wrong file to SP Flash Tool and stops with
`GPT layout change. FW upgrade or Format all first.` These steps call SP Flash
Tool directly on Windows, with the correct file.

1. Download the bundle from the
   [upstream release](https://github.com/fwz233-RE/KTR2-Q10-Steam-Linux/releases)
   and extract it to a short path without spaces or non-ASCII characters.
2. Compare the SHA-256 of the three images with
   [`flash/SHA256SUMS.txt`](../flash/SHA256SUMS.txt).
3. Save the following as `write.xml`, replacing each `C:\ktr2` with your path:

   ```xml
   <?xml version='1.0' encoding='utf-8'?>
   <cflashtool-config version="1.0">
     <general>
       <connect-args baud_rate="115200" timeout_ms="600000" com_port_name="" com_port_type="USB-PCIE" version="1.0" conn_stage="2nd DA">
         <flash-xml>C:\ktr2\spflash\download_agent\flash.xml</flash-xml>
         <auth-file></auth-file>
         <cert-file></cert-file>
       </connect-args>
       <runtime-parameter checksum_level="1" log_channel="UART" system_os="WINDOWS" da_log_level="INFO" battery_status="1" version="1.0" initialize_dram="YES"/>
       <log-info clean_hours="720" log_path="C:\ktr2\logs" version="1.0"/>
     </general>
     <commands>
       <WRITE-PARTITIONS version="1.0">
         <source-file version="1.0" file_type="LOCAL_FILE" file_name="C:\ktr2\spflash\MT6878-6g128-linux-steam-3part-20261206-scatter.xml"/>
         <flash_list>
           <pt name="boot_a">C:\ktr2\spflash\boot_a_q10_6g128_linux_20261206.img</pt>
           <pt name="init_boot_a">C:\ktr2\spflash\init_boot_a_q10_6g128_linux_20261206.img</pt>
           <pt name="userdata">C:\ktr2\spflash\userdata_q10_6g128_linux_20261206.simg</pt>
         </flash_list>
       </WRITE-PARTITIONS>
     </commands>
   </cflashtool-config>
   ```

4. Turn the device off and unplug it. In the `spflash` directory, run:

   ```
   SPFlashToolV6.exe -i C:\ktr2\write.xml
   ```

5. When the log shows `scan device START`, connect the device. If it does not
   turn off properly, connect it while running and hold the power button to
   force a restart; the tool takes over during the restart.
6. After sending the images, the tool may report a 120 s timeout. This happened
   on both successful installs. Leave the device connected for about 10 minutes,
   then start it.

The first start formats the rest of `userdata` as the Steam partition and unpacks
Steam. Do not turn the device off during this step. Flashing `userdata` again
erases that partition too.

## Returning to Android

Untested. Upstream's method is to write the stock `W260413` `boot.img`,
`init_boot.img` and `userdata.img` with
[`MT6878-6g128-android-3part-restore-scatter.xml`](../flash/MT6878-6g128-android-3part-restore-scatter.xml),
again with `Download Only`. File names must match those in the scatter file.
Restoring only the two boot partitions is not enough, because `userdata` would
still contain Linux.
