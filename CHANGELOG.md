# Changelog

## 1.4.1 (Key Expiry footer removed)

The DEXO overlay no longer draws the bottom-left `Thursday, Key Expiry PM`
footer. All weekday strings, `AM `/`PM ` and `Key Expiry` in the libkentos
`.rodata` string table are replaced with empty strings. The licence/login
patch from 1.0.12 and the menu are unchanged.

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,872 | `701f5abc1e5bb1ba47d32bd1618421c1689eeaa4c0e9c4666530d34fd749fd90` |
| `libBangjo.so` | 9,023,752 | (unchanged) |

`tools/gate_test.py`: `GATE_TEST_OK` (login bypassed, floating button and menu work).
The 16 trailing zero bytes change the file size so the online loader treats it as a new version.

## 1.3.0 (GOT hooks in the original binary)

The working 1.0.12 `libkentos.so` is patched in place; the interface and all
other behaviour stay untouched.

* `eglSwapBuffers` is installed through the built-in `plthook_replace` on
  `libUE4.so` instead of a shadowhook inline hook on `libEGL.so`.
* Both `ANativeWindow_getWidth/Height` inline-hook calls are detached (they
  passed the wrong module name and never installed).
* The `initializeMotionEvent` inline hooks are replaced by a GOT hook of
  `AInputQueue_getEvent`; a small stub calls the original and feeds the menu
  through `0x1630e8(event, 1.0, 1.0)`.
* The stubs live in the unused login-window function at `0xe7354` (the login
  branch is disabled in 1.0.12).

Result: no instruction inside `libEGL.so`, `libandroid.so` or `libinput.so` is
modified, so ACE has no opcode mismatch to report there.

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,886 | `f4e659b59b2a17097e652752cdc5c4296441c54c6edc7f28dfdc7b928e3caeb9` |
| `libBangjo.so` | 9,023,752 | `25871d99c901f0260b6d83c262c539e39bab54a1d072d1ee6a5bad73c1a83d7b` |

## 1.2.0 (GOT hooks, fonts, no Bangjo UI)

* `libkentos.so` rebuilt without inline hooks: `eglSwapBuffers` and
  `AInputQueue_getEvent` are intercepted through GOT slots, no opcode is
  rewritten; shadowhook/Dobby are not linked, exports are zero.
* Authorization is not linked at all (login window, backend, exchange, reply and
  key transport are absent).
* `dexo_load_ui_font()` restores the Jost font and the FontAwesome icon range,
  so the menu keeps its interface.
* `libBangjo.so` is replaced by a valid 5,264-byte placeholder, removing its
  `Secure Access` login window and `Gengar Cheats` overlay.

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 5,721,525 | `93250e06bec9d951c71d222861e81a5f7c5574764f9b5cb7e3105648380ce2e4` |
| `libBangjo.so` | 5,264 | `85622f7f5fcc3dd5458cd2884647b6e49599b6edcfa6721f5ad009b23b368f9e` |

## 1.1.7 (restore working 1.0.12)

Reverted the reconstructed-library releases. `latest` again serves the patched
original `libkentos.so` (7,465,856, `e40f38eb…`) and the unchanged
`libBangjo.so` (9,023,752, `25871d99…`) — the configuration that shows the DEXO
menu with its normal interface and without the Bangjo login window.

The reconstructed builds 1.1.0–1.1.6 must not be shipped: they restored the
authorization flow, lost the embedded font/icons and drew Bangjo's overlay on
top of the DEXO frame. The anti-detect work continues on the patched binary
instead of replacing it.

## 1.1.6 (single UI)

* `eglSwapBuffers` is now patched in every loaded module, while the call target
  is the real implementation resolved from `libEGL.so` with `dlsym`. Bangjo
  hooks the same symbol through xhook in more than one place; patching only
  `libUE4.so` left its hook chained, so its login window and menu were still
  drawn over the DEXO frame.
* A watchdog re-applies the patch every 1.5 s because Bangjo calls
  `xhook_refresh()` from its own threads and can restore its hook.
* Step logs removed: the crash fix was verified on the device — the main
  process logged `ImGui backend ready` and stayed alive (only the unrelated
  `com.tencent.ig:plugin` xlog process crashed).

Artifacts (release `v1.1.6`):

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 5,725,621 | `643a5f7b41c44076559190684aa51a92f9c2768fd9392cd898e27fe2b1912bfe` |
| `libBangjo.so` | 9,023,752 | `25871d99c901f0260b6d83c262c539e39bab54a1d072d1ee6a5bad73c1a83d7b` |

## 1.1.5 (crash fixes, single UI)

* `dexo_entry.cpp` is compiled and linked. It was referenced only by the unused
  `dexo_kentos` CMake target, so 1.1.0 shipped without a constructor: no EGL
  hook, no input hook, no ImGui frame.
* Crash on the first frame: nothing called `ImGui::CreateContext()`, so
  `ImGui_ImplAndroid_Init()` dereferenced a null context inside
  `ImGui::GetIO()`. The context is created before the backends.
* Crash on the UE4 layer: `kGObjectsOffset` (`0x0f9ae670`) is not file-backed in
  the 4.7.0 `libUE4.so` (it lands in `.bss`). `dexo_module_offset_ok()` now
  accepts only file-backed segments, so the UE4 layer stays off instead of
  reading garbage.
* `eglSwapBuffers` is hooked only in `libUE4.so`, with a thread-local re-entry
  guard and a `glGetString` context check.
* `libBangjo` installs its own EGL hook and drew its login window and menu over
  the DEXO frame. The real `eglSwapBuffers` is resolved from `libEGL.so` with
  `dlsym`, so Bangjo's hook is no longer invoked and only the DEXO frame is
  drawn.
* Authorization removed from the build: `dexo_login_window`,
  `dexo_login_backend`, `dexo_exchange`, `dexo_reply` and `key_transport` are
  not linked.
* No inline hooks, no shadowhook/Dobby, zero dynamic exports, no hardcoded
  feedback endpoint.

Artifacts (release `v1.1.5`):

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 5,729,719 | `343b15fa40dee807b169424994e7e59d991a5d714a80fd7a6d228e0a6e7cdc39` |
| `libBangjo.so` | 9,023,752 | `25871d99c901f0260b6d83c262c539e39bab54a1d072d1ee6a5bad73c1a83d7b` |

## 1.1.0 (reconstructed build, anti-detect)

Global ACE (`libanogs.so` of `com.tencent.ig`) carries the detectors
`inline_hook_opcode_dismatch`, `ms_hook_opcode`, `ms_rule_op_is_change` and
`rule_op_is_change`, and reports them per module (`%s;mod_nm:%s`).
`libTDataMaster.so` reads `/proc/<pid>/maps`, and `libanogs.so`,
`libINTLCompliance.so`, `libtgpa.so` and `libcubehawk.so` enumerate modules via
`dl_iterate_phdr`. A module whose function prologues were rewritten is exactly
what those checks report.

The previous artifact rewrote code in three places: `eglSwapBuffers` in
libEGL.so, `android::InputConsumer::initializeMotionEvent` in libinput.so and
`lua_pcall`/`luaL_loadbufferx` in libUE4.so (shadowhook/Dobby). That is the
reported opcode mismatch.

Changes in this build:

* input is taken from the GOT slot of `AInputQueue_getEvent` inside libUE4.so,
  so no instruction in any module is modified (only a relocation slot);
* the Lua capture inline hooks are removed. libUE4.so exports no Lua symbols
  (its `.dynsym` has 78 entries, all JNI/ANativeActivity), so the old code
  could never bind a state anyway;
* shadowhook and Dobby are no longer linked; nothing in the sources called
  them;
* the dynamic export table is reduced to zero symbols (`stealth-exports.map`),
  instead of the 6682 symbols copied from the original export list;
* the hardcoded feedback endpoint `tyomasam.beget.tech` and its bearer token
  are removed, so feedback stays queued locally.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` (reconstructed) | 6,436,936 | `2b4f703fe9a634324db7ed3ad878572612ef6d40e6add674f39ce5a839792e8b` |

Published as release `v1.1.0`; `releases/latest/download/libkentos.so` was
verified to return this file (6,436,936 bytes) and
`releases/latest/download/libBangjo.so` still returns 9,023,752 bytes with
SHA-256 `25871d99c901f0260b6d83c262c539e39bab54a1d072d1ee6a5bad73c1a83d7b`.
The loader compares the stored size, so it downloads the new library on the
next start; no APK reinstall is required.

`libBangjo.so` is unchanged: it hooks through xhook (GOT), not by rewriting
opcodes, and imports no symbol from libkentos.

## 1.0.12

* The original DEXO never showed the dialog. It silenced `reqLoginLobby` before the game used it, so no login packet was sent and the engine never armed its timeout. Our 1.0.9/1.0.10 attempts restored the real login and therefore created the watchdog condition.
* Fix: the `LoginHandler.send_login(...)` call inside the replacement `reqLoginLobby` is replaced by a Lua comment of exactly the same length (139 bytes). The function now returns without touching the network, so the engine-side login timeout cannot be armed at all.
* The lobby is opened from cached data exactly as in the original build; the cheat menu and FOV are unaffected.
* All 1.0.11 edits are kept. Asset size is unique (32 bytes above 1.0.11).

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,856 | `e40f38eb1e6fa5077697672d6e4e33e0337fff5094f73de4f61f21aa07d5939f` |
| `libBangjo.so` | 9,023,752 | `25871d99c901f0260b6d83c262c539e39bab54a1d072d1ee6a5bad73c1a83d7b` |

## 1.0.11

* 1.0.10 silenced every Lua writer of the timeout dialog, yet the dialog still appeared on top of a fully loaded lobby. The remaining source is the engine-side login watchdog, armed inside the replacement `reqLoginLobby` by `NetUtil.StartCheckLoginRsp()` at `0x111e93`.
* Fix: that call is replaced in place with a Lua comment (`NetUtil.StartCheckLoginRsp()` -> `-- no login watchdog check  `, same 28 bytes). The login packet is still sent and the lobby still loads, but the native watchdog can no longer raise the "Server did not respond" notification.
* All 1.0.10 edits are kept: the real `reqLoginLobby` survives, the 20 second timer body is commented out, and both silent-function lists name `LoginTimeOut`.
* The asset is 32 bytes longer than 1.0.10 so the loader sees a new size and downloads it.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,856 | `e40f38eb1e6fa5077697672d6e4e33e0337fff5094f73de4f61f21aa07d5939f` |
| `libBangjo.so` | 9,023,688 | `1845669d636735883ff108f443677c2be153e952ce05822a806e63e47dd36609` |

## 1.0.10

* Restores the lobby login. The cheat re-runs `ClientEntryBypass()` every 2 seconds (`AddTimerLoop(2.0, StartBypass_VIP_v4, -1, 1)`), and it calls `lolol()`, which sets `login_module.reqLoginLobby = function() return 0 end`. That is an anti-ban measure: no repeated login packets and no reaction to login failures. Side effect: the real lobby login never goes out, the game watchdog shows "Сервер не ответил. Вернитесь на страницу входа и повторите попытку.", and OK deadlocks on the disabled login.
* Fix: `lolol()` now silences `LoginTimeOut` instead of `reqLoginLobby` (`login_module.LoginTimeOut  = function() return 0 end`, same 52 bytes). The lobby login implementation survives and the dialog can no longer be raised.
* The late bypass list in the third Lua chunk is patched the same way, and the 20 second timer body is still commented out.
* After the patch `reqLoginLobby` appears exactly once in the file (the real implementation), with zero active `self:LoginTimeOut()` calls.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,856 | `e40f38eb1e6fa5077697672d6e4e33e0337fff5094f73de4f61f21aa07d5939f` |
| `libBangjo.so` | 9,023,656 | `a91f3488d5f1d9d561216c2394a83aaad043e65352e2174d440ad6b3673912da` |

## 1.0.9

* The 1.0.8 attempt edited the wrong copy of the login bypass. The DEXO Lua payload is one long script and a later block re-disables the login entry points:

```lua
local funcs = { ... "PakMonitorStart", "reqLoginLobby", ... }
for _, f in ipairs(funcs) do lm[f] = function() return 0 end end
```

* So `reqLoginLobby` became a no-op: the lobby login request was never sent, the account panel still opened from cached data, and the game login watchdog showed "Сервер не ответил. Вернитесь на страницу входа и повторите попытку.". Its OK button then deadlocked on the disabled login.
* Fix: that list entry now names `LoginTimeOut` instead of `reqLoginLobby` (`"PakMonitorStart", "reqLoginLobby"` -> `"PakMonitorStart" , "LoginTimeOut"`, same 34 bytes). The real lobby login runs again, and the timeout dialog can no longer appear.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,856 | `e40f38eb1e6fa5077697672d6e4e33e0337fff5094f73de4f61f21aa07d5939f` |
| `libBangjo.so` | 9,023,624 | `a2ffd40367d13373b3073ac98a9bced14ece3fec1f33ced9107a0f1358b22801` |

## 1.0.8

* Removes the spurious "Server did not respond. Return to the login page and retry." dialog that appeared over a working lobby and deadlocked the game when its OK button was pressed.
* Cause: the DEXO Lua bypass replaces `login_module.reqLoginLobby` and arms a 20 second `AddTimerOnce` that calls `self:LoginTimeOut()`. The login response arrives (the lobby is loaded) but that timer is never cancelled.
* Fix: the single `self:LoginTimeOut()` call inside the timer is commented out in place (`self:LoginTimeOut()` -> `-- no login timeout`, same 19 bytes), so nothing else in the ELF moves.
* libkentos.so is unchanged from 1.0.7 (licence bypass + forced feature flag).

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,856 | `e40f38eb1e6fa5077697672d6e4e33e0337fff5094f73de4f61f21aa07d5939f` |
| `libBangjo.so` | 9,023,592 | `92a4d829531efba69a4693bda88315feb46a5cb13dc4249e7b39be46c96e0562` |

## 1.0.7

* Enables the feature code by forcing the licence flag `DAT_0082f2c0` to 1.
* Without a key the login path never runs, so the flag (ELF `0x72f2c0`) stayed 0. The licensed original has it at 1 and every feature gate reads it.
* Forced at all three read sites: `0xdcdf4` (game overlay: ESP, FOV, aimbot), `0xe5220` (status path), `0xe88b4` (licence routine body) - each `ldrb w8,[x8,#704]` -> `mov w8,#1`.
* Keeps the 1.0.6 trampoline (body runs, verdict 1) and the login window nop.

Verification (Unicorn): 271 steps, `DAT_0082f8d0` bytes identical to the original.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,856 | `e40f38eb1e6fa5077697672d6e4e33e0337fff5094f73de4f61f21aa07d5939f` |
| `libBangjo.so` | 9,023,560 | `03c8b955d0b69a5992b3b2e45a683e5ebfbf635e0434fb1e493e976b77739697` |

## 1.0.6

* Fixes the 1.0.5 freeze before the login screen.
* Cause: the 1.0.5 trampoline did `bl body`, which overwrites `x30` with the
  return address into the cave. The body saves and restores that same `x30`, so
  its `ret` returned into the cave again; `mov w0,#1; ret` jumped there again -
  an endless loop on the render thread.
* Fixed trampoline: it allocates `0x40`, keeps the caller `x30` in the spare
  `[sp+0x30]` slot (the body only uses `[sp .. sp+0x2F]`), restores it after the
  body returns, forces `w0 = 1` and releases the extra `0x10`.
* Login bypass and the `DAT_0082f8d0` initialisation are unchanged.

Verification (Unicorn):

```text
original: 264 steps, DAT_0082f8d0 = 0b0e151208131e09...
1.0.5:    20001 steps (loop)  <- the freeze
1.0.6:    271 steps,  DAT_0082f8d0 = 0b0e151208131e09... (identical)
```

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,840 | `88d0696a0ffb525c7b51c2402dd76314b9c37c76619598d04f60e5036438064d` |
| `libBangjo.so` | 9,023,560 | `03c8b955d0b69a5992b3b2e45a683e5ebfbf635e0434fb1e493e976b77739697` |

## 1.0.5

* Fixes the regression introduced in 1.0.2/1.0.3: the menu opened but every
  feature stayed dead.
* Root cause: `FUN_001e8780` is not a pure licence predicate. Before any key
  check it performs a one time initialisation and decrypts the static string at
  `DAT_0082f8d0` (`__cxa_guard_acquire` + `FUN_001f58d0`). That string is read
  by 60+ sites outside the function (`0xe8b70`, `0xe8db0`, `0xea610`, ...), so
  the rest of the library consumes it.
* The old patch replaced the whole entry with `mov w0,#1; ret`, so the
  initialisation never ran and the rest of the library worked on undecrypted
  data. The menu still drew; every feature did not.
* New patch: entry `0xe8780` jumps to a trampoline in the code cave at
  `0xda47c`, which replays the two displaced prologue instructions, calls the
  real body at `0xe8788` (all side effects happen) and then overrides the
  result with `1`.
* The 1.0.3 change at `0xd8368` is reverted, because the unmodified library
  works on the device and that call belongs to the original behaviour.

Verification (`tools/probe_auth_trampoline.py`, Unicorn):

```text
1.0.3: body_entered=False reached_tail=False sp_balanced=False w0=1 steps=2
1.0.5: body_entered=True  reached_tail=True  sp_balanced=True  w0=1 steps=28
```

Side effect check (`tools/probe_auth_side_effect.py`, Unicorn, 32 bytes at
`DAT_0082f8d0`):

```text
original  initialized=True   after: 0b0e151208131e09760b1a151e177608121c760d6a5b...
1.0.3     initialized=False  after: 00000000...
1.0.5     initialized=True   after: 0b0e151208131e09760b1a151e177608121c760d6a5b...
```

1.0.5 reproduces the original bytes exactly.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,824 | `04cff22ad4bd47a3a50edb5855857c28f4f96d0b4c22e246b1ea918839cbff40` |
| `libBangjo.so` | 9,023,560 | `03c8b955d0b69a5992b3b2e45a683e5ebfbf635e0434fb1e493e976b77739697` |

## 1.0.4

* First real patch inside `libBangjo.so` (the release 1.0.3 shipped it unchanged).
* Root cause: the engine config path resolver at `0x481e14` picks between
  `/sdcard/config.txt` and `/sdcard/Android/data/<package>/files/config.txt`.
  On the device the package derived file does not exist, so the engine never
  read a configuration at all.
* Patch `0x481e48`: `tbz w0, #0, 0x481e80` is replaced with `nop`, so the
  resolver always returns `/sdcard/config.txt`, a stable path that is writable
  without root. Both branches converge at `0x481edc` and destroy the temporary
  package string, so the change is balanced.
* `libkentos.so` is the 1.0.3 build (login bypass + `0xd8368` nop) and is
  unchanged in this release.

Verification (`tools/probe_bangjo_config.py`, Unicorn, `w0 = 0`):

```text
original  path_branch=False pkg_branch=True  assign_arg=none     done=False
patched   path_branch=True  pkg_branch=False assign_arg=0x16a5ef done=True
```

`0x16a5ef` is the `/sdcard/config.txt` literal, so the patched resolver really
returns that path.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,872 | `37300e5f40c7e45915f742f5cbba247891e432054eeaaeb64a7ded7e0d3d3b2f` |
| `libBangjo.so` | 9,023,560 | `03c8b955d0b69a5992b3b2e45a683e5ebfbf635e0434fb1e493e976b77739697` |

## 1.0.3

* Fixed why every menu toggle had no visible effect.
* Root cause: `libkentos.so` opened a plthook handle for `libBangjo.so` and
  replaced the engine's `glDrawElements` GOT slot (`relocation glDrawElements`
  at `0x7d4af8` inside `libBangjo.so`) with a bare `ret`, so the whole overlay
  renderer of the engine became a no-op. At the same time the libkentos overlay
  renderer `FUN_001dcdb0` is gated by `[0x72f468]`, a `.bss` byte that is never
  written anywhere in the library, so it could not draw either.
* Patch `0xd8368`: the `plthook_replace(handle, "glDrawElements", ret_stub,
  &old)` call is replaced with `nop`. `libkentos.so` keeps its own PLT entry, so
  the DEXO menu still renders, and the engine keeps its real `glDrawElements`.
* Kept the 1.0.2 login bypass (`0xe8780` -> `mov w0,#1; ret`, `0xec878` -> nop).
* `libBangjo.so` unchanged.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,872 | `37300e5f40c7e45915f742f5cbba247891e432054eeaaeb64a7ded7e0d3d3b2f` |
| `libBangjo.so` | 9,023,528 | `c5b4aa2be47d87dd595ba328fce6ebcd34851ad5eefda0257ce236a3df23aefc` |

## 1.0.2

* Removed the DEXO login window and online key activation from `libkentos.so`.
* Licence checker `FUN_001e8780` now returns success.
* Preserved the floating menu button and the normal in-game menu.
* `libBangjo.so` unchanged.
* Added the decompiled application sources, reconstructed modules, patch script
  and differential Unicorn test.
* Confirmed on a real device: the CRACK_DEXOv2 loader downloaded the release,
  the login window did not appear and the main menu opened immediately.

Artifacts:

| File | Size | SHA-256 |
| --- | ---: | --- |
| `libkentos.so` | 7,465,824 | `9b64d3c786320df5136de0268f4b576cddd6caab6ffca5c706687fe999b83e37` |
| `libBangjo.so` | 9,023,528 | `c5b4aa2be47d87dd595ba328fce6ebcd34851ad5eefda0257ce236a3df23aefc` |

## 1.0.1

* Previous DEXO online libraries.

