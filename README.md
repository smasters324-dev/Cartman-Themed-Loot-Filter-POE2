# Titan EC Filter v1.1

<p align="center">
  <a href="https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/releases">
    <img src="https://img.shields.io/badge/version-v1.1-blue" alt="Version">
  </a>
  <a href="https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2">
    <img src="https://img.shields.io/badge/status-active-success" alt="Status">
  </a>
  <a href="https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/issues">
    <img src="https://img.shields.io/github/issues/smasters324-dev/Cartman-Themed-Loot-Filter-POE2" alt="Issues">
  </a>
</p>

Modernized Cartman-themed loot filter for Path of Exile 2.

Titan EC Filter is built on a FilterBlade VeryStrict Warrior Focus export and modernized with updated economy mapping, Soul Core and Rare Jewel support, migration tooling, project documentation, and preservation of Feva's original Cartman-themed sound experience.

---

## Video Showcase

<p align="center">
  <a href="https://www.youtube.com/watch?v=HTmtvTjyH7E">
    <img src="https://img.youtube.com/vi/HTmtvTjyH7E/maxresdefault.jpg" alt="Cartman Sound Pack Showcase">
  </a>
</p>

<p align="center">
  <strong>Watch Feva's Original Cartman-Themed Sound Pack Showcase</strong>
</p>

The Titan EC Filter project preserves and modernizes the original Cartman-themed audio experience created by Feva.

---

## Quick Links

| Resource | Link |
|-----------|------|
| Repository | [Cartman-Themed-Loot-Filter-POE2](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2) |
| Releases | [Latest Releases](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/releases) |
| Issues & Feedback | [GitHub Issues](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/issues) |
| Feva YouTube Channel | [FevaTube](https://www.youtube.com/@FevaTube) |

---

## Features

- Built from a FilterBlade VeryStrict Warrior Focus base
- Updated economy mapping
- Soul Core support
- Rare Jewel support
- Includes 36 individual Cartman-themed MP3 audio alerts
- Quality Currency audio integration
- Cartman-themed audio experience based on Feva's original sound pack
- Migration tooling
- Comprehensive project documentation
- Reusable patch library for advanced customization
- Community-driven maintenance
- SHA256 release verification

---

> > **Current Release:** Titan EC Filter v1.1
>
> ✅ Stable Public Release

## Release Information

**Version:** Titan EC Filter v1.1

### Release Archive

`TitanECLootFilter_v1.1.zip`

### SHA256 Checksum

```text
A7F466C8D01F3F79CF5C419B5FDB44E17AC05B589CF6FB9A6CB9DB1701C8AA03
```

---

## Installation

1. Download the latest release from [GitHub Releases](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/releases).
2. Extract the archive.
3. Copy the filter files and sound assets into your Path of Exile 2 filter directory.
4. Launch Path of Exile 2.
5. Open the Loot Filter settings.
6. Select **Titan EC Filter**.

### Updating

1. Backup or archive your previous installation.
2. Download the latest release.
3. Replace all filter and sound files.
4. Verify the filter loads correctly in-game.

---

## File Integrity Verification

Verify the downloaded archive before installation to ensure the file has not been modified or corrupted.

### Expected SHA256

```text
A7F466C8D01F3F79CF5C419B5FDB44E17AC05B589CF6FB9A6CB9DB1701C8AA03
```

### Windows PowerShell

```powershell
Get-FileHash "Titan.EC.LootFilter_v1.0.zip" -Algorithm SHA256
```

### Linux

```bash
sha256sum "Titan.EC.LootFilter_v1.0.zip"
```

### macOS

```bash
shasum -a 256 "Titan.EC.LootFilter_v1.0.zip"
```

The resulting SHA256 hash should match the value listed above exactly.

### Expected Result

```text
A7F466C8D01F3F79CF5C419B5FDB44E17AC05B589CF6FB9A6CB9DB1701C8AA03
```

---

## Documentation

The repository includes extensive documentation to support installation, customization, maintenance, and future development.

### Core Documentation

- `README.txt` – Project overview, installation guidance, and release information
- `ProjectStatus.txt` – Current project status, development history, and milestones

### Audio Documentation

The Titan EC sound pack contains **36 individual MP3 files**, including the restored EC-Quality currency sound category introduced in v1.1.

Supporting documentation includes:

- `Cartman_Sounds.txt` – Complete reference of audio cues used throughout the filter
- `EC_SoundDictionary_v1.0.txt` – Audio asset dictionary and alert-to-file mappings

The sound pack is organized under:

```text
Assets/Sounds/
```

### Development Documentation

- `Titan_EC_Migration_Checklist.txt` – Migration and upgrade procedures
- `Titan_EC_KnownIssues.txt` – Known issues, limitations, and troubleshooting information

### Patch Library

- `Titan_EC_Patches.txt` – Reusable loot filter override blocks, customization examples, and experimental modifications

The Patch Library serves as a toolbox for advanced users who wish to customize the filter beyond the official release.

Example use cases include:

- Economy tier overrides
- Visibility adjustments
- Alternative item highlighting
- Custom alert sound mappings
- Experimental filter blocks
- Community-requested customizations

---

## v1.1 Changelog

### Quality Currency Audio Restoration

Post-release testing identified a missing audio override family affecting several Quality Currency items.

#### Fixed

- Blacksmith's Whetstone
- Armourer's Scrap
- Gemcutter's Prism
- Glassblower's Bauble
- Arcanist's Etcher

#### Changes

- Added dedicated `EC-Quality.mp3` override assignments.
- Restored Cartman audio alerts for all Quality Currency items.
- Completed a full sound asset audit.

#### Audit Results

- Verified all documented sound assets are assigned to active filter rules.
- Determined that `EC-Quality.mp3` was the only sound file not assigned to an active override family.
- No additional missing sound categories were identified.

#### Impact

- Audio alerts restored.
- No filtering changes.
- No economy mapping changes.
- No visual styling changes.
- No minimap icon changes.

Release Archive:

```text
TitanECLootFilter_v1.1.zip
```

SHA256:

```text
A7F466C8D01F3F79CF5C419B5FDB44E17AC05B589CF6FB9A6CB9DB1701C8AA03
```

Affected items include:

- Blacksmith's Whetstone
- Armourer's Scrap
- Gemcutter's Prism
- Glassblower's Bauble
- Arcanist's Etcher

A full sound audit was completed during development and confirmed that `EC-Quality.mp3` was the only sound asset not assigned to an active override family. No additional missing sound categories were identified.


### Findings

- All `CustomAlertSound` entries use volume **300**
- 300 is the Path of Exile filter volume maximum
- Source audio files are not inherently quiet
- Gameplay audio masking is currently the leading explanation

### Current Recommendation

No audio modifications are planned for v1.1.

Additional observations are being collected and tracked for future evaluation in v1.2.

---

## Community Feedback

Community feedback is actively encouraged.

Please open a GitHub Issue if you encounter:

- Missing item highlights
- Incorrect economy classifications
- Audio issues
- Excessive item noise
- Filtering inconsistencies
- Economy tier concerns
- Feature requests

### Submit Feedback

👉 [Open a GitHub Issue](https://github.com/smasters324-dev/Cartman-Themed-Loot-Filter-POE2/issues)

---

## Repository Structure

```text
Cartman-Themed-Loot-Filter-POE2/
│
├── Assets/
│   └── Sounds/
│       ├── 36 Cartman-themed MP3 audio files
│       └── Custom loot alert sound assets
│
├── Docs/
│   ├── Cartman_Sounds.txt
│   ├── EC_SoundDictionary_v1.0.txt
│   ├── ProjectStatus.txt
│   ├── README.txt
│   ├── Titan_EC_KnownIssues.txt
│   ├── Titan_EC_Migration_Checklist.txt
│   └── Titan_EC_Patches.txt
│
├── Filter/
│   ├── Titan_EC_VeryStrict_v1.0_RELEASE.filter
│   └── Titan_EC_VeryStrict_v1.1_RELEASE.filter
│
├── LICENSE
│
└── README.md
```

The repository is organized to separate production assets, documentation, sound resources, and customization tools for easier maintenance and future development.

---

## Credits

### Original Sound Pack

**Feva**

Creator of the original Cartman-themed sound pack.

- YouTube Channel: [FevaTube](https://www.youtube.com/@FevaTube)
- Original Showcase Video: [Watch on YouTube](https://www.youtube.com/watch?v=HTmtvTjyH7E)

All credit for the original Cartman-themed sound pack and voice assets belongs to Feva.

### Project Maintenance

**Scott Masters**

Project modernization, economy updates, release management, testing, documentation, migration support, and ongoing maintenance.

---

### Future Development

- Community feedback review
- Audio masking evaluation
- Economy tier tuning
- Documentation improvements
- Additional testing and refinement

---

## Disclaimer

*Path of Exile* and *Path of Exile 2* are trademarks of Grinding Gear Games.

This repository is a community project and is not affiliated with, endorsed by, or sponsored by Grinding Gear Games.
