# Game Internals

Invokyr (by Ludogram) is built with:

- **Unity 6000.3.14f1**, **IL2CPP** (`global-metadata.dat` v39), **URP 17.3**, D3D12;
- **Addressables 2.x**: 874 bundles in `StreamingAssets/aa`, with a *binary* `catalog.bin`;
- **Mirror** networking over FizzySteamworks (Steam) or EpicOnlineTransport (Epic), Dissonance voice, FMOD audio and I2 Localization.

The game code is **`vhs.dll`** (2,809 types), not `Assembly-CSharp.dll`.

**There is no skin, cosmetic or wardrobe system.** You can only change appearance in two ways:

- the **character** you pick at the lobby portraits;
- the **pyjama colour**, set by `CharacterConsumableChangeCloth` items.

So the plugin adds its own skin layer on top of the rigs the game spawns. It does not inject into an existing provider.

| Type | Role |
|---|---|
| `User.UserInstancesManager` | `List<FPlayerCharacterInfo> playerCharacterInfos`, `SrvGetWorldRigPrefab/SrvGetLocalRigPrefab(EPlayerCharacter)`, `NextCharacter/PreviousCharacter`. |
| `UserInstancesManager.FPlayerCharacterInfo` | `playerCharacter`, `playerGender`, `characterName`, `localRigPrefab`, `worldRigPrefab`, `portraitMaterial`, `deadPortraitMaterial`, `mirrorPortraitMaterial`. |
| `UserInstancesManager.EPlayerCharacter` | `None=-1, Red, Specs, Tank, Ziggy, Carl, Bobby, Susan, Lily` (0–7). |
| `UserInstancesManager.EPlayerGender` | `None, Female, Male, Other` |
| `Entities.Player.PlayerEntity` | 435 methods. The rig lifecycle is `SrvSpawnCharacterPrefabs(swapSource, character)` → `CliConnectWorldCharacterObjects(PlayerRigConfigWorld, ECharacterSwapSource)` / `CliConnectLocalCharacterObjects(PlayerRigConfigLocal, …)` / `CliDisconnect…`, plus `CmdSwapCharacter`, `SyncVar playerCharacter` (hook `OnPlayerCharacterChangedSync`), `DisplayThirdPersonRigState(rig, display)`. |
| `Entities.Player.Behaviours.PlayerRigConfig` (`…Local`, `…World`) | A networked rig with `_bodySkinnedMeshRenderer`, `_baseBodyMaterial`, `rigAnchor` (`FRigAnchor`: item 1H R/L, 2H, flashlight, head anchors), `_clothColor` (SyncVar), `_clothConfig`, `_clothCharacter`, `SrvSetCloth`, `CliApplyCloth` → `ChangeCloth(Material)`. |
| `SOClothConfig` / `ClothColor` | `PURPLE, DARKBLUE, BLUE, GREEN, YELLOW, RED, PINK, WHITE, GOLD`. `_womanClothData` / `_manClothData` → `M_PJ_Female/Male_Clothing_<COLOR>`. |
| `PlayerRigConfigWorld` | `deadRagDollControllerUpgraded` (the corpse is the same rig turned ragdoll), `headGearGearConfig` (GameMaster mask / X-ray goggles on `HeadAnchor`), `animatorHook`. |
| `_200_Dev.Portrait.PlayerPortrait` | Lobby portrait. `portraitRenderer`, `CliUpdateCharacterPortrait(EPlayerCharacter)`, `CurrentPortraitOwner`. Uses the `SG_Portrait` material with the texture in `_BaseMap`. |
| `_200_Dev.Networking.SteamLobby` (static) | `OnLobbyCreated(LobbyCreated_t)`, `OnLobbyEnter(LobbyEnter_t)`. Used to advertise the mod. |
| `EnvironmentElements.GameRoomSkin*`, `SkinSelector` | Room/environment skins bought in the hub. These are **not** character skins. |

**Characters and rigs.** These were extracted from the `WR_Player.<Gender>.<Name>.prefab` / `LR_Player.Male.prefab` Addressables and are listed in `SDK/.../Data/character_rigs.json`. All rigs are Auto-Rig Pro exports (`Armature/c_traj/root.x/spine_01.x…05.x/neck.x/head.x`, `shoulder.l/arm_stretch.l/forearm_stretch.l/hand.l`, `index1_base.l/index1.l…`, `thigh_stretch.l/leg_stretch.l/foot.l/toes_01.l`, twist bones).

| Character | Gender | Bones | Renderers (part) |
|---|---|---|---|
| Red | F | 229 | SM_Body (Body), SM_head-red (Head), SM_hair-red (Hair), SM_glasses-red (Glasses), SM_Teeth, SM_tongue (Mouth) |
| Specs | F | 229 | SM_Body, SM_Head-Specs, SM_Hair-Specs, SM_Eyes-Specs (Face), SM_glasses-red, SM_Teeth, SM_tongue |
| Susan | F | 229 | SM_Body, Susan_Head, Susan_Hair |
| Lily | F | 229 | SM_Body, Lily_Game_Head, Lily_Ball_Hair |
| Tank | M | 161 | SM_Body-Male, SM_Head-Tank, SM_Hair-Tank, SM_Head-Tank.001/.002/.004 (Face), SM_Teeth.001 |
| Ziggy | M | 161 | SM_Body-Male, SM_Head-Ziggy, SM_hair-Ziggy |
| Carl | M | 161 | SM_Body-Male, SM_Head-Carl, SM_Hair-Carl, SM_Head-Carl.001/.002 |
| Bobby | M | 161 | SM_Body-Male, Bobby_Head, Bobby_Hair |
| *(first person)* | – | 55 | `LR_Player.Male`/SM_Body: **one** arms rig shared by all eight |

- The female rigs share body bone names, and so do the male rigs. Their face bones differ: the female ones carry `_dupli_001` suffixes. So an outfit made for one character usually fits the rest of its gender group (`alsoFor`).
- Held items and gadgets attach to game transforms: `RH.ItemAnchor`, `LH.ItemAnchor`, `2H.ItemAnchor`, `FlashlightAnchor`, `HeadAnchor`, `TetherTransform`.
- World-rig Animators have **no Avatar** (Generic, controller `PlayerAnimator.V6-Male` for the men). The SDK builds a Humanoid Avatar itself.

**Shaders.** The extracted property blocks are in `Data/game_shaders.json`.

| Shader | Used for |
|---|---|
| `Shader Graphs/SG_VHS_Skin` | Skin, teeth, tongue (`_BaseColor` is a **texture**, `_NAOS`, `_DamageTint`, `_ShrinkId`) |
| `Shader Graphs/SG_CharacterHair` | Hair (`_Albedo`, `_NAOS`, wind, dither) |
| `Shader Graphs/SG_VHS_Character` | `_BaseMap`, `_AlbedoColor`, `_MaskMap`, wind, cocoon clip |
| *(name inferred)* `Shader Graphs/SG_VHS_Default` | Pyjamas, eyes, glasses (`_BaseMap`, `_DamageFeedback`, `_ShrinkId`, bevel decals) |
| `Universal Render Pipeline/Lit` | Some props |

Portrait materials (`M_<Name>_portrait`, `_mirror`) use the texture in `_BaseMap` plus `_Greyed`, `_SpeakPower` and `_ENABLEDEAD`.
