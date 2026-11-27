# Engine Stripping (IL2CPP)

**Engine-code stripping (important when extending the plugin).** Invokyr's IL2CPP build strips Unity methods the game never calls. Il2CppInterop still generates them, but they fail at runtime. The plugin only calls members that exist in this `GameAssembly.dll` (checked with `Tools/meta.py`).

| Stripped in Invokyr | Used instead |
|---|---|
| `AssetBundle.LoadFromFile`, `LoadFromMemory(Async)`, `LoadAsset`, `LoadAllAssets`, `GetAllAssetNames` | `LoadFromFileAsync(path).assetBundle`, `LoadAllAssetsAsync(type).allAssets`, `LoadAssetAsync(name, type).asset` (completed synchronously) |
| `Renderer.forceRenderingOff` setter | empty `sharedMaterials` array, re-applied every frame |
| `Cursor.visible` getter | the setter only |
| `HumanPoseHandler` (absent from this build) | muscle posing is editor-only (SDK); the runtime follow rig is plain maths (`QMath`) |
| `SteamMatchmaking.SetLobbyMemberData` | lobby-wide `SetLobbyData` by the host |
| `NetworkBehaviour.netId` getter | `GetComponent<NetworkIdentity>().netId` |

Present, unlike in HANDS OVER: `Shader.GetPropertyCount/Name/Type` (the dumper writes property lists), `Material.renderQueue`, `Renderer.renderingLayerMask`, and IMGUI `GUILayout`.
