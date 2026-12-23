# Match the sign-in page to the app

The sign-in page should look like the next screen of the user's app. Take the theme from the code that renders the app, so that every value has a source you can name.

Do section 1 with the codebase analysis (SKILL.md step 3), and section 2 when the tenant and app exist (step 5).

## 1. Read the app's brand

Start from the screens next to sign-in: the landing page, the header, and any existing sign-in page. Follow their classes and variables to the final values, through the CSS variables, Tailwind theme, component library theme or design tokens. A token that no screen uses isn't the brand.

### Color mode

Decide which modes a visitor can actually get:

| The app | `color_mode` | Colors to pass |
| --- | --- | --- |
| Light only | `single` | The light colors, in the main fields |
| Dark only, such as `class="dark"` fixed on `<html>` | `single` | The dark colors, in the main fields |
| Follows the system: `prefers-color-scheme`, Tailwind's `dark:` with its default media strategy, or a theme library's `system` setting | `light_dark` | Light in the main fields, dark in the `dark_*` fields |
| Has a switch, but starts in one mode for everyone | `single` | The starting mode's colors, in the main fields |

Dark styles alone don't prove a dark mode. Templates such as shadcn/ui ship a `.dark` block that does nothing until something sets the class, so find what sets it.

The sign-in page follows the visitor's system setting. It can't read a choice made with a switch in the app.

### Values

Find these for each mode the app has:

- **Brand color.** The background of the main call-to-action button. If that button is black, white or gray, then that is the brand color. Don't swap it for a brighter accent.
- **Page background.** The background behind the content.
- **Card background.** The background of the app's cards, dialogs or forms. If it has none, use the page background.

Pass colors as 6-digit hex. Convert `oklch()`, `hsl()` and named colors with a script or the installed color library, not by estimate. Flatten a transparent color onto the background it sits on. For a gradient, use its dominant stop.

Then find the values both modes share:

- **Corner style.** From the main button's radius: `square` for 0 to 2px, `pill` for fully round, otherwise `rounded`.
- **Font.** The font the text renders in. If `update_theme` doesn't offer it, use the closest one it does, such as `inter` for Geist or Helvetica, and `source_serif_4` for a serif.
- **Product name.** The name in the app's title, header or manifest.
- **Default language.** If the app is in one language only and it is `en`, `fi` or `sv`, use that. Otherwise leave it out, and the pages follow the visitor's browser.

### Logo and tab icon

Look in the header component, `public/` or the assets folder, the metadata and manifest icons, and inline SVG components.

- **It must be the user's own.** Starter templates ship other companies' marks, such as `next.svg`, `vercel.svg`, `vite.svg`, `react.svg` and the framework's default favicon. A customer or partner logo isn't theirs either. If there's no logo of their own, leave the logo fields out and ask for one in the proposal.
- **Logo.** Prefer the version in the app's header.
- **Tab icon.** Use the square mark: the favicon, `icon.png` or `apple-touch-icon.png`.
- **Dark logo.** With `light_dark`, use the app's own dark version, such as a second file, or the same SVG with the color it gets in dark mode (`currentColor`, `dark:invert`). If the main logo reads well on the dark card, one logo is enough.

### Placeholder branding

If the app is still an unchanged starter template, its look is the framework's and not the user's. Say so in the proposal, and offer to match it anyway or to skip branding.

**Done when** you know the color mode and where it's set, and have a value and source file for every field, or a reason to leave it out.

## 2. Apply it

1. **Check that the theme is free to change.** The theme belongs to the tenant, so every app on it shares the sign-in page. Call `get_theme`. A tenant nobody has branded has the Authalla logo (`/oauth2/authalla_logo.png`) and the brand color `#9333ea`. If the theme is already changed, or `list_apps` shows other apps on the tenant, show the user the current and new values and ask before you replace them.
2. **Prepare the images.** Authalla takes PNG, JPEG, GIF or WebP, up to 2 MiB. Convert SVG and ICO to a PNG with a transparent background, about 512px on the longest side, in a temporary directory. Use a tool that is already there, such as `rsvg-convert`, `magick` or the project's `sharp`. Replace `currentColor` with the mode's hex value first. Look at each PNG before you upload it, and check that it's visible on its card background.
3. **Upload.** Call `create_logo_upload_url` and post each file with `curl`. The URL works for 15 minutes and takes several files. Each response has its own `logo_url`.
4. **Set the theme.** Make one `update_theme` call with the tenant and every value from section 1. The logos go in `logo_url` and `dark_logo_url`, and the tab icon in `icon_url`.
5. **Set the product name.** If the tenant has none, pass the app's name to `update_tenant` as `product_name`. Sign-in emails then use it.
6. **Compare.** If you have a browser tool, open the app and its sign-in page side by side, in each mode the app has. Correct what doesn't match.

If the user wants the original look back, `reset_theme` restores Authalla's defaults.

Reference: https://docs.authalla.com/docs/branding

**Done when** `get_theme` returns the values from section 1.
