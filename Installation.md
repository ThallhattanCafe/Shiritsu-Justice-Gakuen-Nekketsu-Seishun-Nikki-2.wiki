# Installing v0.64

You need your own dump of **Shiritsu Justice Gakuen: Nekketsu Seishun Nikki 2 (Japan), SLPS-02120**, in BIN/CUE format, and a PS1 emulator. Supply your own PlayStation BIOS if your emulator requires one.

## 1. Check the original image

Keep a backup of your original BIN and CUE. Always patch the original Japanese BIN, including when updating from an older English patch.

The supported source BIN is **663,216,960 bytes** with SHA-256:

```text
62dbc6ca47ec8d9dfbb5797f35d4e720d63e00b5a8e0edd080b149c3ff4f1823
```

On Windows, check it in PowerShell with the command below, replacing the example path with your file:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath 'C:\path\to\your-original-game.bin'
```

If the hash differs, stop: this release has not been verified against that image. Do not bypass checksum warnings. A CUE, ISO or CHD is not the expected input.

## 2. Apply the patch

1. Download **Justice-Gakuen-2-English-School-Life-v0.64.zip** from the [v0.64 release](https://github.com/ThallhattanCafe/Shiritsu-Justice-Gakuen-Nekketsu-Seishun-Nikki-2/releases/tag/v0.64), under Assets. The automatic GitHub source-code archives are not the patch download.
2. Extract the ZIP. It contains a BPS patch, this guide, checksums and a CUE text file.
3. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or another BPS-compatible patcher.
4. For **ROM file**, select your original Japanese **BIN**. For **Patch file**, select **Justice-Gakuen-2-English-School-Life-v0.64.bps**.
5. Choose **Apply patch** and save the patched BIN separately from the original. Large PS1 images can take time and memory to process.

## 3. Set up the CUE

Rename the patched output to exactly **Justice Gakuen 2 - English School Life v0.64.bin**. Put the included **Justice Gakuen 2 - English School Life v0.64.cue** beside it. The CUE is a short text file pointing to that filename; it contains no game data.

Avoid accidental `.bin.bin` or `.cue.txt` extensions when Windows hides extensions. The CUE should read:

```cue
FILE "Justice Gakuen 2 - English School Life v0.64.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

The patched BIN should be **663,216,960 bytes**, with SHA-256:

```text
713e848fb9779162a3b5661a307badafae75b73ba43f7c0fae690f197aadd7c1
```

## 4. Start the game

Configure your emulator and controller, then open the **patched CUE**. Enter School Life mode. Some text is still Japanese in this preview.

Targeted testing used PCSX ReARMed with HLE/interpreter settings. Real-BIOS and DuckStation testing is pending; those configurations are not yet verified for this release. Enhancement settings were not part of the release checks.

Boot from the disc image for a clean test rather than loading an old emulator save state. Back up memory cards before testing a new patch version. Old save-state compatibility is not guaranteed.

## Troubleshooting

- **Checksum mismatch:** use the original Japanese BIN, not a CUE, compressed image or previously patched BIN. Compare the source hash above.
- **Disc not found:** keep the CUE and BIN together; the filename inside the CUE must match the BIN exactly.
- **Japanese text remains:** untranslated scenes are expected. Check that you opened the patched CUE and that the output hash matches.
- **Crash or broken text:** [report the problem](https://github.com/ThallhattanCafe/Shiritsu-Justice-Gakuen-Nekketsu-Seishun-Nikki-2/issues) with emulator version, BIOS or HLE setup, school, character, in-game date, reproduction steps and a screenshot. Do not attach game images or BIOS files.

See [Translation status](https://github.com/ThallhattanCafe/Shiritsu-Justice-Gakuen-Nekketsu-Seishun-Nikki-2/wiki/Translation-status) for the remaining testing work.
