# Release Notes

All releases: https://github.com/abbas0444/nexus_theme/releases

## 1.2.0

- The sign-in screen has its own **Login Brand Name** and **Login Brand Logo** in Theme Settings, so it no longer has to borrow the site's app name.
- Theme Studio has a **View Login** button: it opens a preview of the sign-in screen in the theme you have selected, so you no longer have to sign out to see it.

## 1.1.0

**New: an optional login page.** `/login` can now be a two-column sign-in screen painted in the site's theme, with your logo, a headline, up to six points and an optional figure on a coloured panel. Switch it on under **Theme Settings → Login Page**; it is off by default, and unticking the box brings Frappe's own page straight back. Password sign-in, forgot password, sign-up, email-link login, social logins, LDAP and two-factor all keep working, because the page loads Frappe's own login script. See [Login Page](Login-Page).

## 1.0.1

**Fixes**

- The Permission Inspector page now lives at `/app/nexus-permission-inspector`. Frappe 16 ships its own single-document form called *Permission Inspector*, and the Desk sent `/app/permission-inspector` to that form instead of the Nexus Theme page. The workspace shortcut, sidebar and documentation point at the new address, and a patch removes the old page record on existing sites.
- In the inspector, typing a name in the person box now lists matching people, and picking one no longer clears the view.

**Upgrading**

```bash
bench update                      # or: cd apps/nexus_theme && git pull
bench --site yoursite.com migrate
bench restart
```

The restart matters here: Frappe keeps the Desk's module sidebar in the web server's memory, so without it the sidebar keeps the old link.

## 1.0.0

First public release.

- **Theme Studio**: 17 bundled themes, a live editor with basic and advanced controls, 8 curated palettes, a generator that builds an accessible theme from one brand colour, automatic light and dark pairing, sharing, export and import, and WCAG contrast checks on every save.
- **Sound Studio**: 11 Desk events, 3 synthesised presets each, your own uploads, per-event volume and a master switch.
- **Permission Inspector**: a plain-language view of what any person or role can do across every record type, the reason behind each permission, and safe editing through Frappe's own Custom DocPerm records.
- **Theme Settings**: site default theme, apply to login and website, allowed themes, custom themes and sharing switches, navbar logo, favicon, login background and a master switch for sounds.
