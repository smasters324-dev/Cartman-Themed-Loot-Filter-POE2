# Titan EC Filter v1.0 "Shwiggidy"

Modernized Cartman-themed loot filter for Path of Exile 2.

Titan EC Filter is built on a FilterBlade, VeryStrict, Warrior Focus export and modernized with updated economy mapping, Soul Core/Rune, Rare Jewel support, migration tooling, project documentation, and preservation of Feva's original Cartman-themed sound experience.

[![Watch the Original Cartman Sound Pack Showcase](https://img.youtube.com/vi/HTmtvTjyH7E/maxresdefault.jpg)](https://www.youtube.com/watch?v=HTmtvTjyH7E)

> Watch Feva's original Cartman sound pack showcase.

---

## Quick Links

## Quick Links

| Resource | Link |
|-----------|-------|
| Repository | [Cartman-Themed-Loot-Filter-POE2](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2) |
| Releases | [Download Latest Release](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/releases) |
| Issues & Feedback | [GitHub Issues](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/issues) |

---

## Features

- Built from a FilterBlade VeryStrict Warrior Focus base
- Updated economy mapping
- Soul Core support
- Rare Jewel support
- Cartman-themed audio alerts
- Migration tooling
- Comprehensive project documentation
- Community-driven maintenance
- SHA256 release verification

---

## Current Release

**Version:** Titan EC Filter v1.0 "Shwiggidy"

### Release Archive

```text
Titan EC LootFilter_v1.0.zip
```

### SHA256 Checksum

```text
3F119CF5A329841D14FAA684AAB9D8D60CF034544C495869DC74F025A264BAEE
```

---

## Installation

1. Download the latest release from the [Releases page](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/releases).
2. Extract the archive.
3. Copy the filter files and sound assets into your Path of Exile 2 filter directory.
4. Launch Path of Exile 2.
5. Open Loot Filter settings.
6. Select **Titan EC Filter**.

### Updating

1. Backup or remove your previous installation.
2. Download the latest release.
3. Replace all filter and sound files.
4. Verify the filter loads correctly in-game.

---

## File Integrity Verification

Verify downloads before installation.

### Windows PowerShell

```powershell
Get-FileHash "Titan EC LootFilter_v1.0.zip" -Algorithm SHA256
```

### Linux

```bash
sha256sum "Titan EC LootFilter_v1.0.zip"
```

### macOS

```bash
shasum -a 256 "Titan EC LootFilter_v1.0.zip"
```

### Expected Result

```text
3F119CF5A329841D14FAA684AAB9D8D60CF034544C495869DC74F025A264BAEE
```

---

## Documentation

Included documentation:

- README.txt
- ProjectStatus.txt
- Titan_EC_Migration_Checklist.txt
- Titan_EC_UberStrictPlus_TestMatrix.txt

Future development planning and feedback tracking:

- Titan_EC_v1.1_Notes.txt

---

## Audio Investigation Notes

An investigation was conducted into alert volume levels during v1.0 testing.

### Findings

- All `CustomAlertSound` entries already use volume **300**
- **300** is the Path of Exile filter volume maximum
- Source audio files are not inherently quiet
- Gameplay audio masking is currently the leading explanation

### Current Recommendation

No audio modifications are planned for v1.0.

Additional observations are being collected and tracked for future evaluation in v1.1.

---

## Community Feedback

Feedback is actively encouraged.

Please open a GitHub Issue if you encounter:

- Missing item highlights
- Incorrect economy classifications
- Audio issues
- Excessive item noise
- Filtering inconsistencies
- Economy tier concerns
- Feature requests

➡️ **Submit feedback here:**  
[GitHub Issues](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/issues)

---

## Credits

### Original Sound Pack

**Feva**

Creator of the original Cartman-themed loot filter sound pack.

- YouTube Channel: [FevaTube](https://www.youtube.com/@FevaTube)
- Original Showcase Video: [Watch on YouTube](https://www.youtube.com/watch?v=HTmtvTjyH7E)

All credit for the original sound pack and voice assets belongs to Feva.

<p align="center">
  <a href="https://www.youtube.com/watch?v=HTmtvTjyH7E">
    <img src="https://img.youtube.com/vi/HTmtvTjyH7E/maxresdefault.jpg" alt="Cartman Sound Pack Showcase">
  </a>
</p>

<p align="center">
  <strong>Watch Feva's Original Cartman Sound Pack Showcase</strong>
</p>

---

## Roadmap

### v1.1 (Planned)

- Community feedback review
- Audio masking evaluation
- Economy tier tuning
- Documentation improvements
- Additional testing and refinement

---

## Repository Structure

```text
Cartman-Themed-Loot-Filter-POE2/
├── Assets/
│   └── Sounds/
├── Docs/
│   ├── README.txt
│   ├── ProjectStatus.txt
│   ├── Titan_EC_Migration_Checklist.txt
│   ├── Titan_EC_UberStrictPlus_TestMatrix.txt
│   └── Titan_EC_v1.1_Notes.txt
├── Filter/
│   └── Titan EC Filter.filter
└── README.md
```

---

## Disclaimer

Path of Exile and Path of Exile 2 are trademarks of Grinding Gear Games.

This repository is a community project and is not affiliated with, endorsed by, or sponsored by Grinding Gear Games.
