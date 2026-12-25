# Xiaomi Band 11 4.100.211 ABI port

Recovered from the exact `.211` firmware package
`miwear.watch.q66u_v4.100.211_full_ccb3eabf.bin` (inner `vela_ap.bin`,
12,386,940 bytes, load base `0x0C0C0000`, SHA-256
`88b17bc5b6f7942985b59421ff0521ca37d14d51b388f0d8ad1ec2932e61126b`, build
`user-4.100.211-cn-202611301900`), together with its Hex-Rays decompilation.

All function addresses below are even Thumb entry VAs; callables set bit 0.

## Symbol pack status

`../Canopus-Private` (`targets/xiaomi-band-11-4.100.211`) already contained 52
of the 53 bindings required by `astrolink` in
`generated_xiaomi_band_11_4_100_211.rs` (46 callables + 6 globals). Only
`l2cap_register_psm_handler` was missing its `callable_address` because its
symbol record remained `CANDIDATE`.

### Audited promotion: `l2cap_register_psm_handler`

Decompilation of `sub_C871388` from the exact `.211` `vela_ap.bin` confirms
exact parity with `.155`/`.179`:

1. Appends node `a3` to `(*dword_200BE970) + 16` via
   `sub_C8712DE((*dword_200BE970) + 16, a3)` (`l2cap_queue_push`).
2. Reads transport `*(uint8_t *)(a3 + 6)` and accepts `{2, 3}`; for transport
   `3` (LE), restricts dynamic PSM to `128..=255` (`0x80..=0xff`).
3. Checks uniqueness via `sub_C86CF74(v10, v6) == a3` (`l2cap_find_le_psm`).
4. Allocates 8 bytes via `sub_C351724(8u)` (`bt_alloc`) and invokes callback
   `(*(fn *)a3)(9, v15)` (`COC_EVENT_PSM_REGISTERED = 9`).

The record `xiaomi-band-11-4.100.211.private_abi.l2cap_register_psm_handler.json`
was promoted to `STATIC_RECOVERED` with `proof.static = "recovered"` and
`callable_address = "0xc871389"`, while keeping `approval_state = "PENDING"`,
`policy = "restricted"`, and `proof.device = "not_probed"`.

## All 53 verified bindings

| Constant (`canopus_target_generated`) | Entry / Global | Callable |
| --- | --- | --- |
| `CANOPUS_FW_BT_ALLOC_CALLABLE` | `0x0c351724` | `0x0c351725` |
| `CANOPUS_FW_BT_FREE_CALLABLE` | `0x0c34cd2c` | `0x0c34cd2d` |
| `CANOPUS_FW_UV_MUTEX_INIT_CALLABLE` | `0x0c3f544c` | `0x0c3f544d` |
| `CANOPUS_FW_UV_MUTEX_LOCK_CALLABLE` | `0x0c3f54e0` | `0x0c3f54e1` |
| `CANOPUS_FW_UV_MUTEX_UNLOCK_CALLABLE` | `0x0c3f54fc` | `0x0c3f54fd` |
| `CANOPUS_FW_UV_ASYNC_INIT_CALLABLE` | `0x0c3f4edc` | `0x0c3f4edd` |
| `CANOPUS_FW_UV_CLOSE_CALLABLE` | `0x0c3eafcc` | `0x0c3eafcd` |
| `CANOPUS_FW_FILES_GETFILEP_CALLABLE` | `0x0c332c42` | `0x0c332c43` |
| `CANOPUS_FW_FS_GETFILEP_CALLABLE` | `0x0c332d30` | `0x0c332d31` |
| `CANOPUS_FW_FS_PUTFILEP_CALLABLE` | `0x0c334a88` | `0x0c334a89` |
| `CANOPUS_FW_FILE_DUP3_CALLABLE` | `0x0c341cbe` | `0x0c341cbf` |
| `CANOPUS_FW_FILE_WRITE_CALLABLE` | `0x0c33ccbc` | `0x0c33ccbd` |
| `CANOPUS_FW_FILE_CLOSE_CALLABLE` | `0x0c340a68` | `0x0c340a69` |
| `CANOPUS_FW_NXSCHED_FOREACH_CALLABLE` | `0x0c355564` | `0x0c355565` |
| `canopus_fw_uv_loop_key` | `0x200bd524` | — |
| `canopus_fw_pipe_file_operations` | `0x2cb16484` | — |
| `CANOPUS_FW_BT_ADAPTER_REGISTER_CALLABLE` | `0x0c46ad4e` | `0x0c46ad4f` |
| `CANOPUS_FW_BT_ADAPTER_GET_STATE_CALLABLE` | `0x0c46ae0c` | `0x0c46ae0d` |
| `CANOPUS_FW_BT_ADAPTER_ENABLE_CALLABLE` | `0x0c91530e` | `0x0c91530f` |
| `CANOPUS_FW_BLE_SCAN_START_CALLABLE` | `0x0c46c04e` | `0x0c46c04f` |
| `CANOPUS_FW_BLE_SCAN_STOP_CALLABLE` | `0x0c46c0f0` | `0x0c46c0f1` |
| `CANOPUS_FW_BLE_ADVERTISING_START_CALLABLE` | `0x0c46bf60` | `0x0c46bf61` |
| `CANOPUS_FW_BLE_ADVERTISING_STOP_CALLABLE` | `0x0c46c024` | `0x0c46c025` |
| `canopus_fw_bt_miwear_ipc_instance` | `0x200db0f8` | — |
| `canopus_fw_bt_l2cap_owner` | `0x200be970` | — |
| `CANOPUS_FW_L2CAP_FIND_LE_PSM_CALLABLE` | `0x0c86cf74` | `0x0c86cf75` |
| `CANOPUS_FW_L2CAP_REGISTER_PSM_HANDLER_CALLABLE` | `0x0c871388` | `0x0c871389` |
| `CANOPUS_FW_L2CAP_DISCONNECT_HANDLER_CALLABLE` | `0x0c879c84` | `0x0c879c85` |
| `CANOPUS_FW_L2CAP_CONNECT_HANDLER_CALLABLE` | `0x0c879404` | `0x0c879405` |
| `CANOPUS_FW_L2CAP_ACCEPT_HANDLER_CALLABLE` | `0x0c879e74` | `0x0c879e75` |
| `CANOPUS_FW_L2CAP_SEND_HANDLER_CALLABLE` | `0x0c87f198` | `0x0c87f199` |
| `CANOPUS_FW_L2CAP_FIND_CHANNEL_CALLABLE` | `0x0c876c84` | `0x0c876c85` |
| `CANOPUS_FW_L2CAP_DISCONNECT_CHANNEL_CALLABLE` | `0x0c879c14` | `0x0c879c15` |
| `CANOPUS_FW_L2CAP_QUEUE_PUSH_CALLABLE` | `0x0c8712de` | `0x0c8712df` |
| `CANOPUS_FW_L2CAP_CREDIT_QUEUE_FLUSH_CALLABLE` | `0x0c87ed80` | `0x0c87ed81` |
| `CANOPUS_FW_BT_QUEUE_EXTERNAL_CALLABLE` | `0x0c87234c` | `0x0c87234d` |
| `CANOPUS_FW_QJS_GET_EXCEPTION_CALLABLE` | `0x0c3bbfb2` | `0x0c3bbfb3` |
| `CANOPUS_FW_QJS_FREE_VALUE_CALLABLE` | `0x0c3b3f52` | `0x0c3b3f53` |
| `CANOPUS_FW_QJS_NEW_C_FUNCTION2_CALLABLE` | `0x0c3c2380` | `0x0c3c2381` |
| `CANOPUS_FW_QJS_NEW_OBJECT_CALLABLE` | `0x0c3bdbf0` | `0x0c3bdbf1` |
| `CANOPUS_FW_QJS_NEW_STRING_LEN_CALLABLE` | `0x0c3c0308` | `0x0c3c0309` |
| `CANOPUS_FW_QJS_TO_CSTRING_LEN2_CALLABLE` | `0x0c3be774` | `0x0c3be775` |
| `CANOPUS_FW_QJS_FREE_CSTRING_CALLABLE` | `0x0c3bb2dc` | `0x0c3bb2dd` |
| `CANOPUS_FW_QJS_IS_FUNCTION_CALLABLE` | `0x0c3bc694` | `0x0c3bc695` |
| `CANOPUS_FW_QJS_CALL_CALLABLE` | `0x0c3cd320` | `0x0c3cd321` |
| `CANOPUS_FW_QJS_DEFINE_PROPERTY_VALUE_STR_CALLABLE` | `0x0c3c3388` | `0x0c3c3389` |
| `CANOPUS_FW_QJS_NEW_ARRAY_BUFFER_COPY_CALLABLE` | `0x0c3e7f5c` | `0x0c3e7f5d` |
| `CANOPUS_FW_QJS_GET_ARRAY_BUFFER_CALLABLE` | `0x0c3e8884` | `0x0c3e8885` |
| `CANOPUS_FW_QJS_GET_TYPED_ARRAY_BUFFER_CALLABLE` | `0x0c3e8d74` | `0x0c3e8d75` |
| `CANOPUS_FW_FEATURE_REGISTER_FEATURE_CALLABLE` | `0x0c49696c` | `0x0c49696d` |
| `canopus_fw_qjs_framework_instance` | `0x200d958c` | — |
| `canopus_fw_qjs_framework_vtable` | `0x2ca919b0` | — |
| `canopus_fw_qjs_application_vtable` | `0x2ca8d604` | — |

## Entry signatures (`vela_ap.bin`, offset = `VA - 0x0C0C0000`)

| Function | VA | File offset | First 12 bytes |
| --- | --- | --- | --- |
| `ble_advertising_start` | `0x0c46bf60` | `0x3abf60` | `2d e9 f0 47 ad f5 32 7d 00 af 8a 46` |
| `ble_scan_start` | `0x0c46c04e` | `0x3ac04e` | `2d e9 f0 43 05 46 ad f5 33 7d 00 af` |
| `bt_queue_external` | `0x0c87234c` | `0x7b234c` | `2d e9 f0 4f 83 b0 df f8 c4 a0 81 46` |
| `l2cap_connect_handler` | `0x0c879404` | `0x7b9404` | `2d e9 f0 47 82 b0 16 7a 14 46 06 f0` |

All four sequences are byte-for-byte identical to `.155` and `.179`.

## Audited structure offsets

No structure offsets changed relative to `.155`/`.179`:

- **libuv & NuttX**: `0x0c3f4edc` (`uv_async_init`) checks read fd `a1[78]`
  (`+312`), writes write fd `a1[79]` (`+316`), clears busy `+24` and pending
  `+60`; `0x0c3f0fe8` (`uv__loop_new`) allocates `0x2c8` (712) bytes using
  `0x200bd524`; `0x0c34cad4` (`uv_key_get`) rejects `key > 3` and indexes
  `taskinfo + 4*(key+4)`; `0x0c332d30`/`0x0c332c42`/`0x0c334a88` confirm
  `tcb+8`, `group+96`, 8 descriptors per row, file refcount `+4`;
  `0x0c8dd6a8` (`nx_pipe`) registers `/var/pipe/%d` with `0x2cb16484`.
- **GAP**: `0x0c46bf60` (`ble_advertising_start`) allocates a 16-byte callback
  record and sends IPC opcode `67`; `0x0c46c024` (`ble_advertising_stop`,
  exported null-checking wrapper at `adv_start + 0xc4`) tail-calls internal
  helper `0x0c46c004`, which sends IPC opcode `68`; `0x0c46c04e`
  (`ble_scan_start`) allocates a 616-byte (`0x268`) handle and sends IPC opcode
  `237`; `0x0c46c0f0` (`ble_scan_stop`, exported null-checking wrapper at
  `scan_start + 0xa2`) tail-calls internal helper `0x0c46c0d0`, which sends IPC
  opcode `238`.
- **LE CoC**: `0x0c879404` (`l2cap_connect_handler`) reads CID `+0`, PSM `+2`,
  flags `+8`, callback `+12`, address `+16`, address type `+22`, transport
  `+23`, and forwards `request+24` to `0x0c86db94`, which reads MTU `+28`,
  credits `+36`, and MPS `+38` (request offsets `52`/`60`/`62`).
  `0x0c879c84`/`0x0c879c14` use disconnect policy `9`. `0x0c87ed80` drains
  credit queue count at `+14`.
- **QuickJS**: `0x0c7302e4` reads `0x200d958c`, `0x0c7584c4` installs vtable
  `0x2ca919b0`, `0x0c74a3cc` installs vtable `0x2ca8d604`.
  `0x0c3e8748`/`0x0c3e8884` confirm `JSVALUE_CLASS_OFFSET=6`,
  `ARRAY_BUFFER_DATA=32`, and `ARRAY_BUFFER_DETACHED=4`.

## Build and verification

Verified in WSL2 Ubuntu (`rustc 1.98.0`, `clang 18.1.3`, `ld.lld 18.1.3`,
`llvm-ar-18`, `thumbv8m.main-none-eabi`):

- `canopus symbol validate targets/xiaomi-band-11-4.100.211/symbols/xiaomi-band-11-4.100.211.private_abi.l2cap_register_psm_handler.json`: `symbol OK`
- `canopus target generate xiaomi-band-11-4.100.211` and `--check`: up to date
  (`CANOPUS_FW_L2CAP_REGISTER_PSM_HANDLER_CALLABLE = 0xc871389` emitted cleanly)
- `canopus build --target xiaomi-band-11-4.100.211`:
  - `build/xiaomi-band-11-4.100.211/astrolink.elf` (114,712 bytes)
  - SHA-256: `48468ca371dcf0f9dfad5051d5b76b061d9c9ba0ff3b3cf4bd83490f94518607`
  - `PASS (15 sections, 71225 resident bytes, 0 undefined, 1221 relocs, 1 ctors, 1 dtors)`
- `canopus package --build --installer` (`version_code = 46`, subsequently bumped to `47` in `Canopus.toml` to avoid colliding with PR #1):
  - All 11 targets built and verified (`PASS`)
  - `dist/astrolink-0.1.1.canopus` (1,200,128 bytes)
  - SHA-256: `fe4c0031c46772ea7836147f7537c073bd020b11437bfd6056134210f190fcdc`
  - `canopus package verify dist/astrolink-0.1.1.canopus`: `package OK: astrolink v0.1.1 (11 artifact(s))`
  - Watchface installers written to `dist/installer/{xiaomi-band-10-pro,xiaomi-band-11,xiaomi-band-9,xiaomi-band-9-pro}/`
    (including `dist/installer/xiaomi-band-11/astrolink-xiaomi-band-11-4.100.211.bin` and `.cmi.bin`)
- `cargo test --features target-xiaomi-band-11-4-100-211`: 13 unit + 26 core +
  3 target matrix tests passed
- `cargo clippy --all-targets --features target-xiaomi-band-11-4-100-211 -- -D warnings`: passed

## Physical-device validation

Verified on real Xiaomi Smart Band 11 (`4.100.211`) hardware with the built
package (`dist/astrolink-0.1.1.canopus`, `version_code = 46`):

- Canopus module installation and resident activation succeeded
  (`BOOT_RESIDENT`, QuickApp Feature loaded and functional, implying
  `getCapabilities().supported == true`).
- BLE discovery and bidirectional peer connection/messaging completed with
  another device.

## Limits

Explicit SDU boundary sweeps (`0/1/511/512` B), repeated disconnect/reconnect
stress testing, the isolated 18-check Mirage probe, and long-term
coexistence/stress testing have not been recorded separately by this document.
