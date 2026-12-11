# New Year Theme for XenForo 2.3

Seasonal decorations that sit on top of whatever style the forum already uses:

- a picture of Christmas lights as the header background, with the forum title in soft shiny gold
- a draped string of twinkling lights under the navigation bar
- tiny snowflakes gently falling and turning

Nothing in your style is changed. Disable or uninstall the add-on and the forum looks exactly as before.

It is light: one small stylesheet, one 50 KB picture and a few kilobytes of script. Visitors whose device is set to reduce motion get no snow and steady lights. Decorations are hidden when printing.

The header picture is a seamless strip made from a stock image (Freepik, "realistic christmas light background"); check its licence terms, which may ask for credit.

## Install

1. Admin control panel → **Add-ons** → **Install/upgrade from archive**.
2. Choose the newest zip in `dist/` and confirm. To upgrade, do the same with the newer zip.
3. Optional, for Russian admin labels: **Appearance → Languages → Import language**, choose `languages/ru-RU-new-year-theme.xml`, set **Overwrite language** to Russian (tick "Skip import checks" if asked).

## Settings

**Setup → Options → New Year theme** (Настройки → Новогоднее оформление):

| Option | Default |
| --- | --- |
| Show festive header picture | on |
| Show the golden forum logo (full on computers, emblem on phones) | on |
| Title on the header picture | Форум по Лечебному Голоданию |
| Hide the forum logo | on |
| Show string of lights | on |
| Show falling snowflakes | on |
| Number of snowflakes | 60 |
| Hide decorations after | 2027-01-14 (Old New Year) |

## After the holidays

Decorations hide themselves after the "Hide decorations after" date. To remove them earlier, go to **Add-ons**, open the menu next to *New Year Theme* and choose **Disable**. Next December, change the dates and enable it again.

## Building (developers)

`php dev/build.php --zip` regenerates `src/addons/NewYearTheme/_data` and `languages/` from `dev/` and writes the zip to `releases/`.
