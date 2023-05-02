<a name="Top"></a>
<details>
<summary><strong>Contents</strong></summary><p>

- [10.1.0](#1010)
- [10.0.7](#1007)
- [10.0.5](#1005)
- [10.0.2](#1002)
- [10.0.1](#1001)
- [10.0.0](#1000)
- [9.2.7](#927)
- [9.2.6](#926)
- [9.2.5](#925)
- [9.2.1](#921)
- [9.2.0](#920)
- [9.1.5](#915)
- [9.1.1](#911)
- [9.1.0](#910)
- [9.0.6](#906)
- [9.0.5](#905)
- [9.0.1](#901)
- [9.0.0](#900)
- [8.0.0](#800)
- [7.3.0](#730)
- [7.2.1](#721)
- [7.2.0](#720)
- [7.1.0](#710)
- [7.0.0](#700)
- [6.2.2](#622)
- [6.2.1](#621)
- [6.2.0](#620)
- [6.1.0](#610)
- [6.0.0](#600)
- [5.4.74](#5474)
- [5.3.72](#5372)
- [5.2.70](#5270)
- [5.1.68](#5168)
- [5.0.66](#5066)
- [4.3.64](#4364)
- [4.2.62](#4262)
- [4.2.60](#4260)
- [4.0.54](#4054)
- [4.0.52](#4052)
- [3.3.51](#3351)
- [3.3.50](#3350)
- [3.3.47](#3347)
- [3.2.45](#3245)
- [3.1.40](#3140)
- [3.1.37](#3137)
- [3.0.2](#302)

</p></details>

## [10.1.0][Top]

- Added an `IconTexture` for the **AddOns** menu. (#35)
- Updated the `API_VERSION` to `100100`.
- Updated the folder structure.
- Updated the `Interface` version for **Retail** to `100100`. (#34)
- Updated the `X-Discord` ToC entry.

## [10.0.7][Top]

- Updated the `Interface` version for **Retail** to `100007`. (#33)

## [10.0.5][Top]

- Updated the `Interface` version for **Retail** to `100005`. (#31)
- Updated the `Interface` version for **Wrath Classic** to `30401`. (#30)
- Updated the skins for **Masque** 10.0.5. (#32)

## [10.0.2][Top]

- Minor code clean-up.
- Updated the `API_VERSION` to `100002`. (#28)
- Updated the `Interface` version for _Retail_ to `100002`. (#29)

## [10.0.1][Top]

- Fixed an issue that allowed the `HotKey`, `Duration` and `Name` text to extend beyond the button.

## [10.0.0][Top]

- Removed the _TBC Classic_ ToC file.
- Updated the `Interface` version for _Retail_ to `100000`.
- Updated the skins for Masque 10.0.0.

## [9.2.7][Top]

- Updated the `Interface` version for _Retail_ to `90207`.

## [9.2.6][Top]

- Added _Wrath of the Lich King Classic_ support.

## [9.2.5][Top]

- Updated the `Interface` version for _Retail_ to `90205`.

## [9.2.1][Top]

- Updated the `Interface` version for _Classic_ to `11403`.
- Updated the `Interface` version for _TBC Classic_ to `20504`.

## [9.2.0][Top]

- Updated the `Interface` version for _Retail_ to `90200`.
- Updated the `Interface` version for _Classic_ to `11402`.
- Updated the `Interface` version for _TBC Classic_ to `20503`.

## [9.1.5][Top]

- Switched to a unified package.
- Updated the `Interface` version for _Classic_ to `11401`.
- Updated the `Interface` version for _Retail_ to `90105`.

## [9.1.1][Top]

- Updated the `Interface` version for _Classic_ to `11400`.
- Updated the `Interface` version for _TBC Classic_ to `20502`.

## [9.1.0][Top]

- Updated the `Interface` version for _Retail_ to `90100`.

## [9.0.6][Top]

- Added _Burning Crusade Classic_ support.
- Added Wago.io support.
- Updated the `Interface` version for _Classic_ to `11307`.

## [9.0.5][Top]

- Updated the `Interface` version for _Classic_ to `11306`.
- Updated the `Interface` version for _Retail_ to `90005`.

## [9.0.1][Top]

- Changed `Masque_Version` to `API_VERSION`.
- Updated the `API_VERSION` to `90002`.
- Updated the `Interface` version for _Retail_ to `90002`.

## [9.0.0][Top]

### General

- Added _Classic_ support.
- Added the following fields to the skin info:
  - `Authors`
  - `Description`
  - `Group`
  - `Order`
  - `Title`
  - `Websites`
- Added the `Notes-frFR` ToC entry. (Peamouth44)
- Added the `X-Curse-Project-ID` ToC entry.
- Updated the `Interface` version for _Retail_ to `90001`.
- Updated the `Masque_Version` to `90001`.
- Updated the `X-Credits` ToC entry.
- Updated the `X-Website` ToC entry.

### Skin Updates

- All skins have been recreated from the source at a higher resolution.
- Added a custom `Shadow` texture.
- Added a custom `Gloss` texture to _Gears_, _Gears - Classic_ and _Gears - Dark_.
- Added a mask to some regions.
- Added a new `Border` texture.
- Added Enchant `Border` support.
- Added Masque's default `Backdrop` textures for _Action_, _Item_ and _Pet_ buttons.
- Added support for the following regions:
  - `ContextOverlay`
  - `IconBorder`
  - `IconOverlay`
  - `JunkIcon`
  - `NewAction`
  - `NewItem`
  - `QuestBorder`
  - `SearchOverlay`
  - `SlotHighlight`
  - `SpellHighlight`
  - `UpgradeIcon`
- Renamed the `Shine` region to `AutoCastShine`.
- The `AutoCastable` region now uses the `Border` texture.
- The following regions now use a color instead of a texture:
  - `Flash`
  - `Pushed`
- Updated the size and/or position of the following regions:
  - `AutoCastable`
  - `AutoCastShine`
  - `Backdrop`
  - `ChargeCooldown`
  - `Cooldown`
  - `Count`
  - `Flash`
  - `HotKey`
  - `Icon`
  - `Name`
  - `Pushed`

#### Gears

- The default _Gears_ skin is now a silver variant of the original _Gears_/_Sprockets_ skins.
- A new _Classic_ skin has been added that mimics the original coloring.

#### Gears - Dark

- The original "Gears - Black" has been renamed to "Gears - Dark", in line with its original source.

#### Gears - Random

- This skin has been removed.

#### Gears - Sparks

- The original "Spark" skin has been removed.
- Two new "Sparks" variants were added for the "Gears" and "Dark" skins that use a new "Sparks" texture for the `Gloss`.

## [8.0.0][Top]

- ToC to `80000`.

## [7.3.0][Top]

- ToC to `70300`.

## [7.2.1][Top]

- Added skin: Gears - Random.
- Added support for `Equipped` and `Cooldown` colors.
- Updated `Masque_Version`.
- Updated ReadMe.
- Updated Locales.

## [7.2.0][Top]

- ToC to `70200`.

## [7.1.0][Top]

- ToC to `70100`.

## [7.0.0][Top]

- ToC to `70000`.
- Renamed `Autocast` to `Shine`.

## [6.2.2][Top]

- Fixed links in ReadMe.

## [6.2.1][Top]

- SVN to Git conversion.
- Added `ChargeCooldown`.
- Updated License and ReadMe.
- Packager update.

## [6.2.0][Top]

- ToC to `60200`.

## [6.1.0][Top]

- ToC to `60100`.

## [6.0.0][Top]

- ToC to `60000`.

## [5.4.74][Top]

- ToC to `50400`.

## [5.3.72][Top]

- ToC to `50300`.

## [5.2.70][Top]

- ToC to `50200`.

## [5.1.68][Top]

- ToC to `50100`.

## [5.0.66][Top]

- ToC to `50001`.

## [4.3.64][Top]

- ToC to `40300`.

## [4.2.62][Top]

- Added History.txt

## [4.2.60][Top]

- Renamed to Masque_Gears.
- Removed `FontSize`.
- ToC to `40200`.
- Updated to Masque's API.

## [4.0.54][Top]

- Updated to new LBF features.

## [4.0.52][Top]

- ToC to `40000`.

## [3.3.51][Top]

- Removed `Border` color.

## [3.3.50][Top]

- `Equipped` border color.
- Code optimization.

## [3.3.47][Top]

- ToC to `30300`.
- Localization update.
- Updated the License.

## [3.2.45][Top]

- ToC to `30200`.

## [3.1.40][Top]

- Updated the License.
- Added `X-WoWI-ID` ToC entry.
- Updated `X-Category` ToC entry.

## [3.1.37][Top]

- ToC to `30100`.

## [3.0.2][Top]

- ToC to `30000`.

[//]: # (Links)

[Top]: #Top (Top of the Page)
