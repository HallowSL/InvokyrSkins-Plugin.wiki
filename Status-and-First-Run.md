# Status and First Run

This was written against the game's IL2CPP metadata and asset files. It has **not been compiled or run**: this workspace has no .NET SDK, no Unity editor, and none of the game's generated interop assemblies. Check these on first run:

1. **Build.**
   - **Interop names** are the most likely friction:
     - global-namespace game types (e.g. `SOClothConfig`) may land in the `Il2Cpp` namespace;
     - private fields are exposed as same-named properties (`_clothColor`);
     - the Harmony targets take `PlayerRigConfigWorld/Local`, not `GameObject`.
   - **IL2CPP arrays and dictionaries:** check the `Il2CppReferenceArray` / `Il2CppSystem.Collections.Generic.Dictionary` usage in `SkinSync` (`handlers`, `spawned`, `connections`).
2. **Apply.** The log should say `Applied '<id>' to <Character> (world rig, netId N)`.
   - Watch for `bone(s) not in the game rig` warnings.
   - Check the skin follows the animation, shows on the corpse after death, and that your own third-person body stays hidden in first person (renderer-state mirroring).
3. **Hiding.** Check that hiding by empty `sharedMaterials` survives the game's alteration effects, such as invisibility and shrink. Those may drive `_bodySkinnedMeshRenderer` materials directly.
   - **Known limitation:** effects the game applies only to its own body renderer (damage tint, shrink id, scanner) won't show on custom renderers unless the game sets them globally.
4. **Cloth colours.** Check `ChangeCloth` fires on spawn and on colour change, and that `_clothColor.ToString()` gives `RED`, `GOLD`, etc.
5. **Sync.**
   - Host with the mod: check the log says `Advertised InvokyrSkins in the Steam lobby data`; a modded joiner should see `Host runs InvokyrSkins`.
   - Then confirm both see each other's skins.
   - **Test with an unmodded friend before trusting `Sync=On`.** An unknown Mirror message id disconnects the receiver.
   - Epic or direct (KCP) sessions don't advertise, so they're local-only unless `Sync=On`.
6. **Follow rig.**
   - The direction of the rest offsets depends on the extracted rest pose matching the in-game bind pose. Try `example_followrig` with a Mixamo character first.
   - If arms twist, toggle `Follow Rig.ArmIK`. Turn on `VerboseLog` and report.
7. **Unverified data.**
   - The `SG_VHS_Default` shader name is inferred from the catalog.
   - The portrait texture size (the SDK default is 512×512) isn't confirmed.
   - The `SG_VHS_Eyes` / `SG_Glass` property blocks weren't extracted.
   - `Developer.DumpGameData` writes the real values.
