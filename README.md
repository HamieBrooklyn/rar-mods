# Rar Mod Pack

Shared client and server mods for the Rar Minecraft server.

## Required versions

- Minecraft Java Edition 26.2
- NeoForge 26.2.0.32-beta

## Recommended install

1. Install Minecraft 26.2 with NeoForge 26.2.0.32-beta.
2. Download
   [AutoModpack 4.0.5 for NeoForge 26.2](https://cdn.modrinth.com/data/k68glP2e/versions/4rbeqlE5/automodpack-mc26.2-neoforge-4.0.5.jar)
   into the instance's `mods` directory.
3. Start Minecraft and connect to the Rar server.
4. Accept the AutoModpack certificate whose SHA-256 fingerprint is:

```bash
5a44649d27f33e740f0c3a1fabd2e81b1da631312c5594ea1a97cc0c4def4daa
```

AutoModpack will download the current pack and keep added, updated, and removed
mods synchronized on later launches.

## Manual fallback

From the Minecraft instance directory:

```bash
git clone https://github.com/HamieBrooklyn/rar-mods.git mods
```

An existing fallback checkout can be updated with `git -C mods pull --ff-only`.
