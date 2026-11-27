# Installation

1. Install **BepInEx 6 Bleeding Edge, `BepInEx-Unity.IL2CPP-win-x64`** into `D:\SteamGames\steamapps\common\Invokyr`.
2. Start the game once so BepInEx generates `BepInEx/interop/*.dll`. That includes `vhs.dll`, `Mirror.dll` and `com.rlabrecque.steamworks.net.dll`.
3. Run `dotnet build -c Release`. Add `-p:GameDir="…"` if the game is somewhere else. The DLL is copied to `BepInEx/plugins/InvokyrSkins/`.
4. Put `.ivskin` files anywhere under `BepInEx/plugins/`. The SDK installs to `plugins/InvokyrSkins_Custom/`.

## Picking a skin in game

- **F8** opens the skin menu. It has a tab per character and a "Default look" entry.
- **F7** cycles skins for the character you're playing.
- Choices are saved per character in `BepInEx/config/com.invokyr.customskins.cfg` (`[Selection]`).
