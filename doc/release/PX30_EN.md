# PX30 Release Note

## px30_bl32_v2.24.bin

| Date       | File                | Build Commit | Severity  |
| ---------- | ------------------- | ------------ | --------- |
| 2026-12-03 | px30_bl32_v2.24.bin | 8ad3dceb0    | important |

### New

1. Add ML-DSA support to `libcrypto`.

### Fixed

| Index | Severity | Update | Issue description | Issue source |
| ----- | -------- | ------ | ----------------- | ------------ |
| 1     | important | Fix decryption failure of GCM algorithm with HUK-derived keys when the input length is not a multiple of 16 bytes. | GCM decryption with HUK-derived keys reports an error for input lengths that are not multiples of 16 bytes. | 664591 |

------

## px30_bl32_v2.23.bin

| Date       | File                | Build Commit | Severity  |
| ---------- | ------------------- | ------------ | --------- |
| 2026-11-18 | px30_bl32_v2.23.bin | 10a982668    | important |

### New

1. Support OPTEE_OS to pass memory usage information to U-Boot, which reserves the corresponding memory accordingly.
2. Crypto Service adds new interfaces for CIPHER and AEAD operations using HUK-derived keys for REE-side invocation.

------

## px30_usbplug_spinand_cont_v1.43.bin

| Date       | File                                          | Build commit | Severity |
| ---------- | :-------------------------------------------- | ------------ | -------- |
| 2026-10-15 | px30_usbplug_spinand_cont_v1.43.bin | e29d2cb7edb4 | moderate |

### New

1. Add SPI NAND device TM1F1GUAI support.

------

## px30_bl32_v2.22.bin

| Date       | File                | Build Commit | Severity  |
| ---------- | ------------------- | ------------ | --------- |
| 2026-09-24 | px30_bl32_v2.22.bin | e48c4cffb    | important |

### New

1. Support the use of RSA public keys with lengths of 3072 and 4096 to replace the default public key in the TEE OS firmware.

### Fixed

| Index | Severity  | Update                                                       | Issue description                                            | Issue source |
| ----- | --------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------ |
| 1     | important | If the serial port is halted, no information will be printed | The non-secure world may halt the serial port, resulting in timeouts in serial port printing in the secure world, which in turn leads to timeouts in responding to external interrupts | 610227       |
| 2     | important | Fix the panic caused by RSA verification failure             | A failure in RSA verification may inadvertently trigger an fault injection attack, resulting in a TEE OS panic | 639776       |
| 3     | important | Fix crypto_service reserved field size mismatch with 32-bit TA | The 32-bit TA passes a 100-byte rk_cipher_config/rk_aead_config buffer, while the 64-bit TEE OS expects 104 bytes (8-byte void* reserved field), so the size check rejects the TA request | 646458       |
| 4     | important | Integrate CVE patchs                                         | CVE-2026-53764<br />CVE-2026-85059<br />CVE-2026-42546<br />CVE-2025-10263<br />CVE-2026-41434<br />CVE-2026-53763<br />CVE-2026-45614<br />CVE-2026-33662<br />CVE-2026-33317<br />CVE-2025-46733 | -            |

------

## px30_{usbplug, miniloader}_wo_ftl_v1.43.bin

| Date       | File                                          | Build commit | Severity |
| ---------- | :-------------------------------------------- | ------------ | -------- |
| 2026-09-29 | px30_{usbplug, miniloader}_wo_ftl_v1.43.bin | e29d2cb7edb4 | moderate |

### New

1. Add SPI NAND device TM1F1GUAI support.

------

## px30_bl31_v1.37.elf

| Date | File | Build commit | Severity |
| ---- | :--- | ------------ | -------- |
| 2026-06-24 | px30_bl31_v1.37.elf | be6660383 | important |

### Fixed

| Index | Severity | Update | Issue description | Issue source |
| ----- | -------- | ------ | ----------------- | ------------ |
| 1     | important | Fix DDR frequency scaling issues | DDR frequency scaling occasionally causes kernel panic problems | - |

------

## px30_bl31_v1.36.elf

| Date | File | Build commit | Severity |
| ---- | :--- | ------------ | -------- |
| 2026-06-03 | px30_bl31_v1.36.elf | 9ce22f446 | important |

### New

1. Add check pd_vo power status.

------

## px30_bl32_v2.21.bin

| Date       | File                | Build Commit | Severity  |
| ---------- | ------------------- | ------------ | --------- |
| 2026-04-29 | px30_bl32_v2.21.bin | 5f256dc1a    | important |

### Fixed

| Index | Severity  | Update                                   | Issue description                                            | Issue source |
| ----- | --------- | ---------------------------------------- | ------------------------------------------------------------ | ------------ |
| 1     | important | Fix the low-probability data abort issue | The reboot of the device during secure storage may trigger it with a low probability | -            |

------

## px30_bl32_v2.20.bin

| Date       | File                   | Build Commit | Severity |
| ---------- | ---------------------- | ------------ | -------- |
| 2026-03-10 | px30_bl32_v2.20.bin | 14421695d    | important |

### New

1. Support CTR mode.
2. OAEP decode compatible with MGF1 = SHA1.
3. Support DICE data read/write.
5. Support kt_cipher_mac and rk_oem_otp_key_aead.
5. Supports user TA cipher.
6. Support rk_verify_config_ip.

### Fixed

| Index | Severity | Update                 | Issue description                 | Issue source |
| ----- | -------- | ---------------------------------- | ---------------------------------------- | -------- |
| 1     | important | Enable CE instruction set by default | Algorithm runs slow without CE support | 6343517  |
| 2 | important | Issue of incomplete data in ta_ver.db caused by power failure | ldelf_init_with_ldelf:126 ldelf failed with res: 0xffff0007 | 613634 |

------

## px30_bl31_v1.35.elf

| Date       | File                  | Build commit | Severity  |
| ---------- | :-------------------- | ------------ | --------- |
| 2026-02-12 | px30_bl31_v1.35.elf | afdac37e9 | important |

### New

1. Improve the stability of OTP.

------

## px30_ddr_333MHz_v2.12.bin

| Date       | file                      | Build commit | Severity  |
| ---------- | ------------------------- | ------------ | --------- |
| 2025-09-11 | px30_ddr_333MHz_v2.12.bin | e8ca401      | important |

### Fixed

| Index | Severity  | Update                      | Issue description | Issue source |
| ----- | --------- | --------------------------- | ----------------- | ------------ |
| 1     | important | Improve the security of DDR | -                 | -            |

------

## px30_usbplug_v1.42.bin

| Date       | File                   | Build commit | Severity  |
| ---------- | -----------------------| ------------ | --------- |
| 2025-09-12 | px30_usbplug_v1.42.bin | a29b4938e   | important |

### Fixed

| Index | Severity  | Update                          | Issue description | Issue source |
| ----- | --------- | ------------------------------- | ----------------- | ------------ |
| 1     | important | Improve the security of USBPLUG | -                 | -            |

------

## px30_bl32_v2.19.bin

| Date       | File                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2024-10-31 | px30_bl32_v2.19.bin | 9f2aca7d1    | important |

### Fixed

| Index | Severity  | Update                                            | Issue description                                            | Issue source |
| ----- | --------- | ------------------------------------------------- | ------------------------------------------------------------ | ------------ |
| 1     | important | fixed RSA OAEP MGF1 algorithm                     | TA will report an error when using RSA algorithm OAEP MGF1 padding method | -            |
| 2     | important | fixed condition of whether secure boot is enabled | Under unstable hardware conditions, it may be mistakenly believed that secure boot is enabled | -            |

------

## px30_bl32_v2.18.bin

| Date       | File                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2024-09-02 | px30_bl32_v2.18.bin | 6c78a7d8c    | important |

### New

1.  Support software TA encryption key, customers can use TA encryption function without burning the key.

------

## px30_ddr_333MHz_v2.11.bin

| Date       | file                      | Build commit | Severity  |
| ---------- | ------------------------- | ------------ | --------- |
| 2024-08-19 | px30_ddr_333MHz_v2.11.bin | 01f75b4      | important |

### Fixed

| Index | Severity  | Update                                                | Issue description                                            | Issue source |
| ----- | --------- | ----------------------------------------------------- | ------------------------------------------------------------ | ------------ |
| 1     | important | Solve the ddr4 power on probability capacity anomaly. | If the power is off and the power is on, the ddr4 probability will lack 1/4 or 1/2 capacity. | -            |

------

## px30_bl32_v2.17.bin

| Date       | File                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2024-07-09 | px30_bl32_v2.17.bin | 7ab599eca    | important |

### New

1.  Other security enhancements.
2.  RPMB change read data to multiple times.
3.  Increase MPI_MEMPOOL_SIZE size.

------

## px30_ddr_333MHz_v2.10.bin

| Date       | file                      | Build commit | Severity  |
| ---------- | ------------------------- | ------------ | --------- |
| 2024-05-27 | px30_ddr_333MHz_v2.10.bin | 29a6ff7      | important |

### Fixed

| Index | Severity  | Update                                                    | Issue description                                            | Issue source |
| ----- | --------- | --------------------------------------------------------- | ------------------------------------------------------------ | ------------ |
| 1     | important | Solve the problem of lp3 power-on probability not booting | On and off the power copy machine, lp3 probability does not turn on the problem | -            |

------

## px30_bl32_v2.16.bin

| Date       | File                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2024-04-16 | px30_bl32_v2.16.bin | 185dc3c92    | important |

### New

1. Optimization parameter check to enhance security.
2. Support printing TEE memory usage information.
3. Hardware crypto supports addresses exceeding 4G.
4. Support printing FWVER information.

------

## px30_ddr_333MHz_v2.09.bin

| Date       | file                      | Build commit | Severity |
| ---------- | ------------------------- | ------------ | -------- |
| 2023-12-20 | px30_ddr_333MHz_v2.09.bin | 131f35b      | moderate |

### New

1. Add DQS weak pull up/down.

------

## px30_bl31_v1.34.elf

| Date       | file                | Build commit | Severity |
| ---------- | ------------------- | ------------ | -------- |
| 2023-12-26 | px30_bl31_v1.34.elf | 46064b2d5    | moderate |

### New

1. Support DDR Extended temperature range which should used with 2x, 4x refresh rate ddr bin file.

------

## px30_bl32_v2.15.bin

| Date       | File                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2023-08-28 | px30_bl32_v2.15.bin | b5340fd65    | important |

### New

1. Support pstore for optee log.
2. Enable dynamic SHM.
3. Support check ta encryption key is written.

------

## px30_{usbplug, miniloader}_v1.37.bin

| Date       | file                                   | Build commit | Severity |
| ---------- | :------------------------------------- | ------------ | -------- |
| 2023-08-01 | px30_{usbplug, miniloader}_v1.37.bin | c949b248     | moderate |

### New

1. Support SLC Nand secure boot.

------

## px30_bl31_v1.33.elf

| Date       | file                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2023-02-03 | px30_bl31_v1.33.elf | 0152b20d0    | important |

### New

1. Support AMP.
2. Improve the stability of fiq-debugger.
3. Support pll-deep-mode when system suspend.

------

## px30_ddr_333MHz_v2.08.bin

| Date       | file                      | Build commit | Severity |
| ---------- | ------------------------- | ------------ | -------- |
| 2022-10-27 | px30_ddr_333MHz_v2.08.bin | e5b9702      | moderate |

### New

1. Reserved words for maskrom to add special parameters.

------

## px30_bl31_v1.32.elf

| Date       | file                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2022-10-25 | px30_bl31_v1.32.elf | 6f45bba91    | important |

### Fixed

| Index | Severity  | Update                         | Issue description                     | Issue source |
| ----- | --------- | ------------------------------ | ------------------------------------- | ------------ |
| 1     | important | Compatible with the old loader | Boot fail if old loader+new trust.img | -            |

------

## px30_bl32_v2.14.bin

| Date       | File                | Build commit | Severity  |
| ---------- | :------------------ | ------------ | --------- |
| 2022-09-16 | px30_bl32_v2.14.bin | d84087907    | important |

### Fixed

| Index | Severity  | Update                                                       | Issue description                                            | Issue source |
| ----- | --------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------ |
| 1     | important | Solve the problem that OPTEE is stuck during startup when printing is closed | User use /rkbin/tools/ddrbin_tool to close printing ,  then rk_atags will notify OPTEE to disable printing, When OPTEE starts, it will be stuck and unable to enter U-Boot | -            |

------

