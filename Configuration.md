# Configuration

| Key | Default | |
|---|---|---|
| `Selection.<Character>` | `""` | Skin id worn on that character (set by the F8 menu) |
| `Network.Sync` | `Auto` | `Auto` (only with a host that advertises the mod), `On` (always, everyone needs the mod), `Off` (local only) |
| `Network.StrictOwnership` | true | The server only accepts selections for the sender's own PlayerEntity |
| `UI.MenuKey` / `UI.CycleKey` | `F8` / `F7` | Input System key names |
| `Skins.ApplyFirstPerson` | true | Use a skin's first-person arms |
| `Skins.ApplyPortraits` | true | Use a skin's portrait texture in the lobby |
| `Follow Rig.ArmIK` | true | Two-bone arm IK onto the game hands when they're in front of the chest (held items) |
| `Follow Rig.ArmIKForwardStart/End` | 0.10 / 0.25 | Hand distance in front of the chest (m) where IK blends in |
| `Follow Rig.Jiggle` | true | Spring-bone chains |
| `Developer.DumpGameData` | false | Writes `rig_<Character>.json` and `shaders.json` (with property lists) to `BepInEx/InvokyrSkins_Dump` |
| `Developer.ExtraSkinFolder` | | Extra folder to scan, e.g. your SDK `Builds/` |
| `Developer.VerboseLog` | false | Logs every remap, hide and sync message |
