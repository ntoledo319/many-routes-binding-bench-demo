# Binding Bench — free Godot 4.5.1 input remapping playground

A small, original, MIT-licensed Godot 4.5.1 project that shows keyboard rebinding done properly: click a binding, press a new key, duplicate keys are refused with a message, Escape cancels, Reset restores defaults. A fixed controller axis moves the same dot, with an adjustable dead zone and a controller on/off switch operating on the engine `InputMap`.

- **Try it in the browser (desktop keyboard, WebGL2, ~38 MB engine download):** https://ntoledo319.github.io/many-routes-binding-bench-demo/
- **Free source:** [`binding-bench-free-source.zip`](binding-bench-free-source.zip) — open `project.godot` in Godot 4.5.1 and run it. Includes `test.gd` engine checks.
- **Full kit ($19, itch.io):** https://binding-bench.itch.io/binding-bench — the paid Binding Bench kit adds separate keyboard and controller slots per action, conflict refusal across devices, explicit Save/Discard, settings persistence and recovery from a corrupted settings file, 47 engine checks, a two-process save/reload probe and an integration guide.

## What the free playground does and does not do

| | Free playground (this repo) | Binding Bench kit |
|---|---|---|
| Rebind keyboard keys with duplicate refusal | yes | yes |
| Controller axis, dead zone, enable toggle | fixed axis | per-action controller slot |
| Save / Discard, persisted settings | no — in memory only | yes |
| Recovery when the settings file is unreadable | no | yes — loads the previous valid save |
| Leaves Godot `ui_*` actions untouched | yes | yes |
| Licence | MIT | commercial, embed in any number of games |

Tested on Godot 4.5.1 Standard (GDScript), Linux x86_64. Controller input in tests is engine-generated; no physical controller was tested. Physical controller compatibility is untested.

## Practical write-ups

- [Stop a rebind key from also triggering gameplay](https://binding-bench.itch.io/binding-bench/devlog/1725430/stop-a-rebind-key-from-also-triggering-gameplay)
- [Test that a remap actually persisted](https://graceai.love/many-routes/binding-bench/test-remap-persistence.html)
- [Held input and remapping](https://graceai.love/many-routes/binding-bench/held-input-remapping.html)

## Licences

The playground code is MIT (`LICENSE.txt`). The web export bundles the Godot engine; see `GODOT_LICENSE.txt` and `GODOT_COPYRIGHT.txt`. Code and text were written with AI assistance and checked with the included tests.

Questions or bugs: open an issue here.
