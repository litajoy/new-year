# New Year Theme for XenForo 2.3

Seasonal decorations that sit on top of whatever style the forum already uses:

- a greeting banner at the top of every page ("С Наступающим Новым Годом!", switching to "С Новым Годом!" on 1 January)
- a string of twinkling coloured lights along the top of the page
- gently falling snow

Nothing in your style is changed. Disable or uninstall the add-on and the forum looks exactly as before.

It is light: one small stylesheet and a few kilobytes of script, no images or outside fonts. Visitors can close the banner and switch the snow off with the snowflake button. Visitors whose device is set to reduce motion get no snow and steady (non-twinkling) lights. Decorations are hidden when printing.

## Install

1. Admin control panel → **Add-ons** → **Install/upgrade from archive**.
2. Choose `dist/NewYearTheme-1.0.0.zip` and confirm.
3. Optional, for Russian admin labels: **Appearance → Languages → Import language**, choose `languages/ru-RU-new-year-theme.xml`, set **Overwrite language** to Russian (tick "Skip import checks" if asked).

## Settings

**Setup → Options → New Year theme** (Настройки → Новогоднее оформление):

| Option | Default |
| --- | --- |
| Show greeting banner | on |
| Greeting (December) | С Наступающим Новым Годом! |
| Greeting (January) | С Новым Годом! |
| Small line under the greeting | Здоровья, тепла и радости в новом году |
| Show string of lights | on |
| Show falling snow | on |
| Number of snowflakes | 60 |
| Hide decorations after | 2027-01-14 (Old New Year) |

## After the holidays

Decorations hide themselves after the "Hide decorations after" date. To remove them earlier, go to **Add-ons**, open the menu next to *New Year Theme* and choose **Disable**. Next December, change the dates and enable it again.

## Building (developers)

`php dev/build.php --zip` regenerates `src/addons/NewYearTheme/_data` and `languages/` from `dev/` and writes the zip to `releases/`.
