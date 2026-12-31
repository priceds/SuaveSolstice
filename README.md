# Suave Solstice

![Icon for Suave Solstice](solstice.png)

Two takes on the changing light of a day in Visual Studio Code. Apricot Dawn starts with sunlit ivory and orange. Indigo Tide pairs deep blue with a bright aqua status bar.

## Apricot Dawn

Apricot panels frame an ivory editor. Cherry keywords, cobalt functions and deep green strings make the control flow easy to follow.

![TypeScript in Apricot Dawn showing a function that filters color swatches](assets/dawn-typescript.png)

## Indigo Tide

Gold function names and coral keywords catch the eye on midnight indigo. Aqua strings and lilac types carry the cooler colors of the palette.

![TypeScript in Indigo Tide showing a function that filters color swatches](assets/tide-typescript.png)

## Install and switch themes

In VS Code 1.85 or later, open **Extensions** and search for `@id:SarveshPatil.suave-solstice`. If you have the VSIX file, run **Extensions: Install from VSIX...** from the Command Palette.

Open **Preferences: Color Theme** and search for **Suave Solstice**. Choose **Apricot Dawn** or **Indigo Tide**. Your font and file icons stay the same.

To follow your system appearance, merge these entries into `settings.json`.

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "Suave Solstice · Apricot Dawn",
  "workbench.preferredDarkColorTheme": "Suave Solstice · Indigo Tide"
}
```

## Palette

| Role | Apricot Dawn | Indigo Tide |
| --- | --- | --- |
| Editor | `#FFF9EB` | `#10132B` |
| Text | `#292044` | `#EFF4FF` |
| Status bar | `#342071` | `#58E5DA` |
| Keywords | `#AA2936` | `#FF7799` |
| Functions | `#2945B6` | `#FFD070` |
| Types | `#7724A6` | `#C39AFF` |
| Strings | `#00644F` | `#52EAC4` |
| Numbers | `#994000` | `#FF985F` |
| Comments | `#77617B` | `#919CC4` |

## JSON previews

Each screenshot shows the theme’s own color values. Six bracket colors help trace nested objects and arrays. Both variants include TextMate and semantic highlighting, Git decorations, diffs and terminal colors.

| Apricot Dawn | Indigo Tide |
| --- | --- |
| ![JSON in Apricot Dawn](assets/dawn-json.png) | ![JSON in Indigo Tide](assets/tide-json.png) |

## Build from source

From the repository root, run `npx @vscode/vsce package --no-dependencies --skip-license` with Node.js installed. Install the resulting VSIX with the Command Palette.

[Report a highlighting issue](https://github.com/priceds/SuaveSolstice/issues) with the theme name, language, VS Code version and a short code sample.
