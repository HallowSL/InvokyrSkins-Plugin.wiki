# API for other mods

```csharp
[BepInDependency(InvokyrSkins.Plugin.Guid)]                 // "com.invokyr.customskins"
SkinAPI.LoadSkinBundle(path);                               // explicit bundle
SkinAPI.RegisterSkin(new CustomSkin{ Id=…, Character=GameCharacter.Red, Prefab=… });
SkinAPI.TryGetSkin("yourname.red_knight", out var s);
SkinAPI.GetSkins(GameCharacter.Tank);
SkinAPI.GetLocalSelection(c) / SetLocalSelection(c, id);
SkinAPI.GetWornSkin(playerNetId); SkinAPI.ComputeSkinKey(id);
SkinAPI.SkinRegistered += …; SkinAPI.SkinApplied += (netId, ch, skin) => …; SkinAPI.LocalSelectionChanged += …;
```

`Examples/` has an example dependent plugin, `example.ivskin.json` (an outfit with cloth variants, first-person arms and held items) and `example_followrig.ivskin.json`.
