# Installing v0.103

This patch is for **Shiritsu Justice Gakuen: Nekketsu Seishun Nikki 2 (Japan), SLPS-02120**, on PlayStation / PS1 / PSX.

1. Download **Justice-Gakuen-2-English-School-Life-v0.103.zip** from the [v0.103 release](https://github.com/ThallhattanCafe/Shiritsu-Justice-Gakuen-Nekketsu-Seishun-Nikki-2/releases/tag/v0.103) and extract it.
2. Start with your **original, unmodified Japanese BIN/CUE**. Do not apply this patch over v0.64 or another English build. Keep the original files.
3. Use a BPS-compatible patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). Select your original **BIN** as the ROM and the included **.bps** as the patch, then apply it. Do not patch the CUE, an ISO conversion or a CHD directly.
4. Name the resulting file **Justice Gakuen 2 - English School Life v0.103.bin** and place it beside the included **Justice Gakuen 2 - English School Life v0.103.cue**. The CUE is a small text descriptor; it contains no game data. If you use a different BIN filename, edit the quoted FILE line in the CUE to match it exactly.
5. Load the **CUE** in your PlayStation emulator. Configure your controller and provide your own BIOS if your emulator requires it.

Back up your memory card before switching versions. Prefer loading a normal in-game save: an old emulator save state can retain old text or graphics in memory. Memory-card filenames may need to be matched to the new game filename in your emulator. Full save compatibility across every emulator has not been tested.

## Check your files

Original BIN size: **663,216,960 bytes**.

Original BIN SHA-256:
```
62dbc6ca47ec8d9dfbb5797f35d4e720d63e00b5a8e0edd080b149c3ff4f1823
```

Patched v0.103 BIN SHA-256:
```
a09cea7d0f7ddd84dd8b9115da96fc5868c25fd65bf3a6686674cf7573065e25
```

BPS SHA-256:
```
58564b5cdad2cb92d7b6ed8575b2988ac7500cbbca6cc00e099c7216d4cf0151
```

On Windows, run `Get-FileHash -Algorithm SHA256 "C:\path\to\your-file.bin"` in PowerShell. If the original hash differs, stop and check the dump; do not bypass a patcher mismatch warning.

## What to expect

All 18,807 extracted scenario entries are translated, along with additional combat instructions and move-list graphics. Some graphics remain Japanese. See [Translation status](https://github.com/ThallhattanCafe/Shiritsu-Justice-Gakuen-Nekketsu-Seishun-Nikki-2/wiki/Translation-status) for the remaining work and test coverage.

Targeted testing used PCSX-ReARMed with HLE/interpreter settings. Real-BIOS and DuckStation testing is still pending. This is a work-in-progress preview, not a fully playtested English release.

The download contains the BPS patch, CUE text descriptor, documentation and checksums only. It contains no ROM, BIN, ISO, CHD, BIOS, emulator or translation dump.
