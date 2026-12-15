TITAN EC FILTER
===============

Version:
v1.1 RELEASE

Release Date:
December 2026

Filter Version:
Titan_EC_VeryStrict_v1.1_RELEASE.filter

Project Status:
Stable Production Build

Base:
Built from a FilterBlade export.
VeryStrict
Warrior Focus

BUILD PROFILE
=============

Current Base:

    FilterBlade VeryStrict
    Warrior Focus

Primary Focus:

    Campaign
    Early Maps
    Early Endgame

Secondary Focus:

    General Endgame Play

Titan EC v1.1 was built using the Warrior Focus
version of FilterBlade with VeryStrict settings.

The filter works throughout endgame, however many
visibility decisions and highlighted base types
still reflect a campaign-to-early-endgame Warrior
progression path.

Examples:

- Wider weapon visibility
- Wider armour visibility
- Progression-focused Waystone handling
- Build-oriented item visibility

--------------------------------------------------
NON-WARRIOR PLAYERS
--------------------------------------------------

This filter was built and tuned using:

    FilterBlade VeryStrict
    Warrior Focus

The filter will still function for all other
currently playable Path of Exile 2 classes.

However:

- Some highlighted bases may favor Warrior progression.
- Some weapon and armour visibility decisions may be less relevant.
- Economy-based sound assignments remain useful for all classes.
- Currency, Soul Core, Rare Jewel, Essence, Key, Tablet, Catalyst, Delirium, and Omen systems are class-independent.

Recommended for non-Warrior players:

    Use as-is if you primarily want the
    Cartman sound experience.

or

    Export a class-specific FilterBlade
    base and migrate the Titan EC layer
    using:

        Titan_EC_Migration_Checklist.txt

Future Planned Version:

    Titan_EC_UberStrict_v2.0

Target Base:

    Warrior Endgame
    UberStrict+

Expected Changes:

- Reduced leveling items
- Reduced gear-upgrade visibility
- Stronger economy filtering
- More aggressive endgame strictness
- Endgame-oriented Waystone handling

--------------------------------------------------
OVERVIEW
--------------------------------------------------

Titan EC combines modern FilterBlade logic with a
Cartman-themed sound pack while preserving
FilterBlade visuals, minimap icons, beams, and
economy logic.

This release is intended as a Warrior-focused
VeryStrict filter and serves as the baseline
release for future UberStrict+ migrations.

--------------------------------------------------
INSTALLATION
--------------------------------------------------

1. Copy:

    Titan_EC_VeryStrict_v1.1_RELEASE.filter

to:

    Documents\My Games\Path of Exile 2

2. Copy:

    EC Filter

folder containing the MP3 files to:

    Documents\My Games\Path of Exile 2

3. Start Path of Exile 2.

4. Open:

    Options
    → Game
    → Item Filter

5. Select:

    Titan_EC_VeryStrict_v1.1_RELEASE

--------------------------------------------------
FEATURES
--------------------------------------------------

Custom Cartman audio for:

- Currency
- Quality Currency
- Keys
- Ascendency
- Waystones
- Tablets
- Omens
- Essences
- Catalysts
- Delirium
- HeavyUtility
- WombGift
- Soul Cores
- Rare Jewels
- Tier S Socketables
- T1 Uniques

FilterBlade visuals remain intact.

--------------------------------------------------
EC SOUND CATEGORIES
--------------------------------------------------

EC-Shiny
    Jackpot and chase items.

EC-Rune
    Valuable runes and premium socketables.

EC-SoulCore
    Premium exchange-value Soul Cores.

EC-RareJewels
    Diamond
    Time-Lost Diamond
    Timeless Jewel

    Current whitelist based on:
    - Premium FilterBlade classification
    - Active jewel-base trade ecosystems
    - Long-term item desirability

    Subject to future league review.

EC-Exceptional
    Exceptional uniques and chase variants.

EC-HeavyUtility
    Gambling and chancing bases.

EC-Quality
    Quality currencies.

    Includes:
    - Blacksmith's Whetstone
    - Armourer's Scrap
    - Gemcutter's Prism
    - Glassblower's Bauble
    - Arcanist's Etcher

EC-Waystone
    Endgame Waystones.

EC-Key
    Pinnacle and Reliquary Keys.

EC-Tablet
    League and Atlas Tablets.

EC-Essence
    Premium Essence whitelist.

EC-AbyssalEchoes
    Omen of Abyssal Echoes.

EC-OmenOfLight
    Omen of Light.

EC-AbyssalOmen
    Premium Omen whitelist.

EC-Ascendency
    Ascendancy trial items.

EC-DeliriumLiquid
    Delirium liquid currencies.

EC-WombGift
    Wombgift currencies and variants.

EC-Catalyst
    Premium catalyst whitelist.

--------------------------------------------------
SOUL CORE POLICY
--------------------------------------------------

Premium Soul Core Override:

    Atziri's Soul Core of Devotion
    Atziri's Soul Core of Vitality
    Atziri's Soul Core of Inoculation
    Topotante's Soul Core of Dampening

Uses:

    EC-SoulCore.mp3

Visuals:

    Retains FilterBlade visuals through Continue.

Tier S Socketables remain:

    EC-Shiny

including:

    Raven-Touched Shard
    Jiquani's Thesis
    Guatelitzi's Thesis
    Quipolatl's Thesis
    Jiquani's Soul Core of Radiance
    Opiloti's Soul Core of Assault

--------------------------------------------------
TROUBLESHOOTING
--------------------------------------------------

No Cartman Sounds
-----------------

Check:

1. EC Filter folder exists.
2. MP3 files exist.
3. Filter is selected in-game.
4. Filter file is in the correct folder.

Visuals Look Like Default PoE
-----------------------------

Cause:

Missing Continue after a CustomAlertSound rule.

Correct format:

    CustomAlertSound ...
    Continue

Without Continue:
FilterBlade visuals are lost.

Filter Parse Error
------------------

Common causes:

- Missing quotation mark
- Missing Continue
- Missing MP3 file
- Invalid BaseType entry
- Copy/paste error

Rare Jewels Not Triggering
--------------------------

Current whitelist:

    Diamond
    Time-Lost Diamond
    Timeless Jewel

Current whitelist based on:

- Premium FilterBlade classification
- Active jewel-base trade ecosystems
- Long-term item desirability

Soul Core Not Triggering
------------------------

Current whitelist:

    Atziri's Soul Core of Devotion
    Atziri's Soul Core of Vitality
    Atziri's Soul Core of Inoculation
    Topotante's Soul Core of Dampening

Filter Updated From FilterBlade
-------------------------------

If Cartman sounds stop working after
updating the base filter:

1. Paste:

    [[0101]] TITAN EC SOUND OVERRIDES

2. Reapply manual sound patches.

3. Use:

    Titan_EC_Migration_Checklist.txt

4. Run:

    Titan_EC_UberStrictPlus_TestMatrix.txt

Recovery
--------

Restore:

    Titan_EC_VeryStrict_v1.1_RELEASE.filter

and restore the original:

    EC Filter

sound folder.

--------------------------------------------------
CHANGE HISTORY
--------------------------------------------------

v1.0 RELEASE

Base:
- FilterBlade VeryStrict
- Warrior Focus

Major Changes:
- Added Cartman sound layer.
- Added Continue architecture.
- Preserved FilterBlade visuals.
- Built modular override layer.

Category Changes:
- Currency integration.
- Ascendency integration.
- Key hierarchy review.
- Omen integration.
- Essence whitelist.
- Soul Core whitelist.
- Rare Jewel whitelist.

Socketables:
- Tier S → EC-Shiny
- Tier A → EC-Rune

Uniques:
- T1 → EC-Shiny
- MultiSpecialHigh → EC-Shiny
- Overquality → EC-Exceptional
- Oversocket → EC-Exceptional

Audio:
- Sound pack reviewed.
- Loudness analyzed using FFmpeg loudnorm.
- No normalization changes required for v1.0.

--------------------------------------------------
v1.1 RELEASE

Base:
- FilterBlade VeryStrict
- Warrior Focus

Major Changes:
- Added Quality Currency override family.
- Restored EC-Quality audio assignments.
- Completed full sound asset audit.

Affected Items:
- Blacksmith's Whetstone
- Armourer's Scrap
- Gemcutter's Prism
- Glassblower's Bauble
- Arcanist's Etcher

Audio:
- Restored missing Quality Currency cartman alerts.
- Verified EC-Quality.mp3 assignment.
- Verified all documented sound assets are assigned to active filter rules.
- No additional missing sound families identified.

Audit Results:
- Full sound override review completed.
- Sound dictionary validated against implementation.
- Override architecture confirmed functional.

Notes:
- No filtering changes.
- No economy mapping changes.
- No visual styling changes.
- No minimap icon changes.
- Maintenance release focused on audio override completeness.

Release Archive:
    TitanECLootFilter_v1.1.zip

--------------------------------------------------
CREDITS
--------------------------------------------------

Filter Framework:
Built from a FilterBlade export.

Original Sound Pack:
Inspired by and built from the Cartman loot filter
sound pack created by Feva.

Original Creator:
Feva

YouTube Channel:
https://www.youtube.com/@FevaTube

Original Video:
I Made a Cartman Loot Filter for Path of Exile 2
| Download + Installation

Video Link:
https://www.youtube.com/watch?v=HTmtvTjyH7E

Please consider supporting the original creator
if you enjoy the sound pack.

Titan EC Development:
Scott Masters

Project Contributions:
- Sound categorization
- Economy review
- Market validation
- FilterBlade integration
- Documentation
- Migration workflow
- Test matrix creation

--------------------------------------------------
ASSET DISCLAIMER
--------------------------------------------------

This project combines:

- A FilterBlade loot filter configuration
- Community-created Cartman sound assets
- Custom sound mapping and filter development

The author of Titan EC does not claim ownership of:

- FilterBlade
- Path of Exile 2
- The original Cartman sound pack
- Any underlying copyrighted characters,
  audio, or media

Credits remain with their respective
creators and rights holders.

Titan EC represents a custom configuration,
integration, economy review, documentation,
and sound assignment layer built on top of
those existing resources.

If you share this package:

- Include this README.
- Respect the original creators.
- Do not claim authorship of third-party assets.

--------------------------------------------------
NOTES
--------------------------------------------------

Designed around the current PoE2 economy.

Future updates may be required if:

- League economies change
- FilterBlade changes
- UberStrict+ migration occurs

--------------------------------------------------
PACKAGE CONTENTS
--------------------------------------------------

Filter:
    Titan_EC_VeryStrict_v1.1_RELEASE.filter

Sound Pack:
    EC Filter

Documentation:
    README.txt
    ProjectStatus.txt
    Titan_EC_Migration_Checklist.txt
    Titan_EC_Patches
    Titan_EC_KnownIssues
    Titan_EC_v1.1_Notes	
    EC_SoundDictionary.txt	
    Cartman_Sounds.txt	
    VeryStrictFilterBase.filter

--------------------------------------------------
ENJOY
--------------------------------------------------

Built for players who want:

- Modern FilterBlade logic
- Cartman voice lines
- Economy-aware filtering
- Minimal clutter

Current Status:

Stable Production Build

Recommended:

Use for one full league before
making major design changes.

Future major changes should target:

    Titan_EC_UberStrict_v2.0

rather than modifying the v1.1 release.
