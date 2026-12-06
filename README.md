# GrandTeleport — Unofficial Minecraft 26.3 Fabric Port

This repository contains an unofficial port of GrandTeleport for Minecraft 26.3.

**Original credits:** The original mod was coded with Codex, with playtesting and supervision by [hookuru_](https://github.com/hookuru).

**Original project:** [GrandTeleport](https://github.com/hookuru/GrandTeleport)

This is an unofficial, independent port and is not affiliated with or endorsed by the original author. It is provided as-is.

---

## License

This port retains the original Grand Teleport licensing terms.

Source code and documentation are licensed under the MIT License.
Bundled custom sound effects are not covered by the MIT License and remain subject to separate restrictions. They must not be extracted, redistributed, sold, sublicensed, or reused separately.

See [LICENSE](LICENSE) for full details.

---

## Download

Pre-built versions are available in the [Releases](../../releases) section.

Download the JAR matching your Minecraft version and Fabric installation.

Do not install the original mod and this port together in the same instance.

## Building

Requirements:
- Java version compatible with the selected Minecraft target.
- Fabric development environment.

To build on Windows:

```powershell
.\gradlew.bat build
```

On Linux/macOS:

```bash
./gradlew build
```

Generated JAR files can be found in:

```text
build/libs/
```
Choose the regular `.jar` file (not the `-sources` or `-dev` variants) and place it in your Minecraft instance's `mods` folder.

---

## Troubleshooting

If you encounter problems:

- Check that Fabric Loader and Fabric API are installed and compatible.
- For rendering issues, check compatibility with Sodium and other rendering mods.

### Build runs out of memory

If the build fails with errors such as `OutOfMemoryError` or `Java heap space`, try increasing the Java heap allocation.

**Windows (Command Prompt):**
```cmd
set _JAVA_OPTIONS=-Xmx4G
gradlew.bat build
```

**Windows (PowerShell):**
```powershell
$env:_JAVA_OPTIONS="-Xmx4G"
.\gradlew.bat build
```

**Linux / macOS:**
```bash
export _JAVA_OPTIONS="-Xmx4G"
./gradlew build
```

If the issue persists and your system has enough available RAM, try increasing the allocation to `-Xmx8G`.

These settings apply only to the current terminal session.

For issues related to the original mod's functionality, consult the [original repository](https://github.com/hookuru/GrandTeleport).
