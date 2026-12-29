<div align="center">

<img src="assets/icon.png" alt="KiraLume icon" width="110">

# KiraLume

**Three colour themes for your VS Code workspace.**

Pick your light, set your mood, and make it yours.

[![CI](https://github.com/kirasync2748/KiraLume/actions/workflows/ci.yml/badge.svg)](https://github.com/kirasync2748/KiraLume/actions/workflows/ci.yml)
[![Extension Release](https://github.com/kirasync2748/KiraLume/actions/workflows/release.yml/badge.svg)](https://github.com/kirasync2748/KiraLume/actions/workflows/release.yml)
[![Marketplace Version](https://vsmarketplacebadges.dev/version-short/kirasync2748.kiralume.svg)](https://marketplace.visualstudio.com/items?itemName=kirasync2748.kiralume)
[![Marketplace Downloads](https://vsmarketplacebadges.dev/downloads-short/kirasync2748.kiralume.svg)](https://marketplace.visualstudio.com/items?itemName=kirasync2748.kiralume)

</div>

---

|                                          Dawn                                           |                                              Daylight                                               |                                              Midnight                                               |
| :-------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------: |
| [![KiraLume Dawn in VS Code](assets/screenshots/dawn.png)](assets/screenshots/dawn.png) | [![KiraLume Daylight in VS Code](assets/screenshots/daylight.png)](assets/screenshots/daylight.png) | [![KiraLume Midnight in VS Code](assets/screenshots/midnight.png)](assets/screenshots/midnight.png) |
|                        Warm paper tones with teal and burgundy.                         |                                  Cool light with blue and purple.                                   |                                   Deep navy with blue and violet.                                   |

Select a preview to see it at full size. KiraLume colours the editor, terminal and surrounding workbench, including source control, debugging, notebooks and settings. Syntax and semantic colours work with the language support installed in VS Code.

## Install KiraLume

KiraLume requires VS Code 1.96.0 or later.

- **Marketplace:** Open the Extensions view, search for `kirasync2748.kiralume`, and select **Install**. You can also open the [KiraLume Marketplace listing](https://marketplace.visualstudio.com/items?itemName=kirasync2748.kiralume).
- **VSIX:** Download `KiraLume.vsix` from [GitHub Releases](https://github.com/kirasync2748/KiraLume/releases). In the Command Palette, run **Extensions: Install from VSIX** and select the downloaded file.

After installing, run **Preferences: Color Theme** from the Command Palette and choose **KiraLume Dawn**, **KiraLume Daylight**, or **KiraLume Midnight**.

## Make it yours

Open **Preferences: Open User Settings (JSON)** and add your own colours. For example, these settings select Midnight and adjust its editor background, cursor and comments:

```json
{
  "workbench.colorTheme": "KiraLume Midnight",
  "workbench.colorCustomizations": {
    "[KiraLume Midnight]": {
      "editor.background": "#101323",
      "editorCursor.foreground": "#aabaff"
    }
  },
  "editor.tokenColorCustomizations": {
    "[KiraLume Midnight]": {
      "comments": "#a5b0ca"
    }
  }
}
```

For automatic switching with your system colour scheme, choose your preferred light and dark themes:

```json
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredLightColorTheme": "KiraLume Daylight",
  "workbench.preferredDarkColorTheme": "KiraLume Midnight"
}
```

If a colour looks unexpected, check the file's language mode and run **Developer: Inspect Editor Tokens and Scopes** from the Command Palette. Language extensions supply syntax scopes and semantic tokens; some extension webviews use their own colours.

## Feedback

Have a bug or an idea? [Open an issue](https://github.com/kirasync2748/KiraLume/issues) and include a screenshot when it helps show what you mean.
