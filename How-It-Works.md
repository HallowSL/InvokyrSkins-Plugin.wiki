# How It Works

1. **Loading.** At startup the plugin scans `BepInEx/plugins/**` (plus `Developer.ExtraSkinFolder`) for `*.ivskin` AssetBundles.
   - Each bundle holds one or more JSON manifests as TextAssets named `<id>.ivskin`, plus plain Unity assets: the prefab, materials, textures, portrait, and the follow-rig JSON.
   - Bundles can't carry custom scripts, because IL2CPP can't load them.
2. **Applying.** The plugin postfixes `PlayerEntity.CliConnectWorldCharacterObjects` and `CliConnectLocalCharacterObjects`, which run on every client for every player, including after a character swap. It works out which skin that player wears for its current character, then:
   - **GameRig skins:** instantiates the prefab under the rig's `SK-*` model root and re-binds every SkinnedMeshRenderer's bones and root bone **by name** to the live game skeleton. Bones not in the game rig fall back to the nearest mapped parent and are logged.
   - **FollowRig skins:** keeps the prefab's own skeleton and drives it from the game skeleton every `LateUpdate` (see §4a).
   - **Hiding parts:** `FullBodyReplacement` hides every game renderer except `keepRenderers`. `Outfit` hides only `hideParts` and `hideRenderers`.
     - Hidden renderers get an **empty `sharedMaterials` array**, because `Renderer.forceRenderingOff`'s setter is stripped in this build.
     - The game re-assigns materials (for example on a cloth change), so hidden renderers are re-hidden every frame.
   - **Mirroring state:** each skin renderer copies `enabled`, `shadowCastingMode` and layer from the game renderer it replaces (`mirrorFrom`, or the same part, or the body). That way the game's own logic for "hide my third-person rig in first person" (`DisplayThirdPersonRigState`), spectating, mirrors and death keeps working. The ragdoll corpse is the same rig, so the skin stays on the corpse.
   - **Held-item offsets:** applied to the game anchors while the skin is worn and restored afterwards.
3. **Shaders.** Materials are re-bound to the game's own shader with the same name. The game's shaders are harvested from the live rig materials because they load through Addressables, with `Shader.Find` as a fallback. The SDK's proxy shaders carry the exact names and property blocks, so the values you set carry over.
4. **Pyjama colour.** A postfix on `PlayerRigConfig.ChangeCloth(Material)` passes the game's current cloth material and the `_clothColor` name to the skin. Each material slot can:
   - use the game's cloth material (`useGameCloth`), or
   - pick a per-colour variant from the bundle (`clothVariants: {"RED": "...", "GOLD": "..."}`).
5. **First person.** All characters share one first-person arms rig (`LR_Player.Male`). A skin can ship a `firstPerson` prefab skinned to those 55 bones, and the game's arms are hidden while it's worn.
6. **Portraits.** If the portrait owner wears a skin with a `portrait` texture, `PlayerPortrait.CliUpdateCharacterPortrait` gets a per-renderer copy of the portrait material with `_BaseMap` replaced. The greyed, dead and speaking floats keep working.
7. **Choosing a skin.** Invokyr has no wardrobe UI, so the plugin adds:
   - **F8:** an IMGUI menu with a tab per character, "Default look" and the skin list. It runs on the Input System's `Keyboard.current`.
   - **F7:** cycles skins for the character you're playing.
   - Choices are saved per character in the config (`[Selection] Red = yourname.red_knight`), so swapping characters swaps skins.
8. **Network sync** (`Core/SkinSync.cs`).
   - **Messages.** The plugin registers its own Mirror message id straight into `NetworkClient.handlers` and `NetworkServer.handlers` (a `Dictionary<ushort, NetworkMessageDelegate>`). It can't use `RegisterHandler<T>`, because IL2CPP can't instantiate it for a new type. It sends raw segments via `NetworkConnection.Send(ArraySegment<byte>, 0)`.
   - **Payloads** are strings: `H|1` (hello), `S|<playerNetId>|0:id;3:id` (my choices), `T|netId=char:id,…/…` (server table).
   - **Safety.** Mirror disconnects a peer on an unknown message id, so nothing is sent to a peer that hasn't proven it has the mod:
     - the server only answers clients that sent `H`;
     - clients only send `H` when the host advertised the mod. A modded host writes `invokyrskins=<version>` into its Steam lobby data in `SteamLobby.OnLobbyCreated`; joiners read it in `OnLobbyEnter`.
     - With `Network.Sync=On`, clients always send `H`, so everyone needs the mod. With `Off`, skins are local only.
   - **Ownership.** The server only accepts a selection for a `PlayerEntity` owned by the sending connection (`StrictOwnership`).
   - **Missing skins.** If someone wears a skin you don't have, you see their default character (logged once).
   - **Ids.** Skin ids are strings. `SkinAPI.ComputeSkinKey(id)` gives a deterministic FNV-1a key for other mods.
