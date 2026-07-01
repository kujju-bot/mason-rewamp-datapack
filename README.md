# Mason Rewamp Datapack

A Minecraft datapack that rebalances Mason villager trades to be actually useful. Made for Fabric 1.20.x (pack format 26).

## Features

- **Concrete Powder Trades**: Masons now offer 8 concrete powder (random color) for 1 emerald as a late-game trade
- **Quartz Alternative**: The concrete powder trade randomly alternates with quartz (8 quartz for 1 emerald)
- **Vanilla Compatibility**: No mods required — works on vanilla, Fabric, Forge, Paper, etc.
- **All 16 Colors**: White, orange, magenta, light blue, yellow, lime, pink, gray, light gray, cyan, purple, blue, brown, green, red, black

## Installation

1. **Download** the latest release: [`mason-rewamp-datapack_v1.0.0.zip`](https://github.com/kujju-bot/mason-rewamp-datapack/releases/latest)
2. **Locate your world save folder**:
   - **Singleplayer**: `%appdata%/.minecraft/saves/<world_name>/` (Windows) or `~/Library/Application Support/minecraft/saves/<world_name>/` (macOS) or `~/.minecraft/saves/<world_name>/` (Linux)
   - **Server**: `<server_root>/world/` (or whatever your `level-name` is in `server.properties`)
3. **Open the `datapacks` folder** inside the world save (create it if it doesn't exist)
4. **Drop the downloaded `.zip` file** directly into the `datapacks` folder — **do not unzip it**
5. **Reload the world**:
   - Singleplayer: Press `F3 + T` or rejoin the world
   - Server: Run `/reload` or restart the server
6. **Verify**: Find a Mason villager and check their trades — the new concrete powder/quartz trade should appear at the master level

## Compatibility

| Platform | Version |
|----------|---------|
| Minecraft | 1.20.x (pack format 26) |
| Fabric | ✅ |
| Forge | ✅ |
| Paper/Spigot | ✅ |
| Vanilla | ✅ |

No mods required — this is a standard vanilla datapack.

## How It Works

The datapack overrides `data/minecraft/villager/mason.json` to add 17 new trade offers at the master level (level 5):

- 1× `minecraft:quartz` → 8× `minecraft:quartz` (for 1 emerald)
- 16× concrete powder variants → 8× concrete powder (for 1 emerald each)

When a Mason reaches master level, the game randomly selects from these 17 options, so each Mason gets a different concrete color (or quartz).

## Building from Source

```bash
git clone https://github.com/kujju-bot/mason-rewamp-datapack.git
cd mason-rewamp-datapack
# The datapack is ready to use — just zip the folder contents (pack.mcmeta + data/)
```

## License

MIT License — do whatever you want, just don't blame me if your Masons go bankrupt.

## Credits

Made by [kujju-bot](https://github.com/kujju-bot) for the Kujju ecosystem.