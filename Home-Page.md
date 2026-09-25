# Home Page

*New in 2.1.* An optional landing page for the Desk: a greeting, shortcuts, and a tile for every workspace you can open.

![The Nexus home page](https://raw.githubusercontent.com/wiki/abbas0444/nexus_theme/images/nexus-home.png)

## Switching it on

An administrator ticks **Use the Nexus Home Page** in [Theme Settings](Theme-Settings) and saves.

![The Home Page section of Theme Settings](https://raw.githubusercontent.com/wiki/abbas0444/nexus_theme/images/dt-theme-settings-home.png)
 From the next page load the Desk opens on the home page for every Desk user. Untick it and the Desk goes straight back to Frappe's own landing.

| Setting | What it does |
|---|---|
| **Use the Nexus Home Page** | Opens the Desk on the home page. Off by default. |
| **Home Layout** | *Grid* for tiles, or *Compact list* for a denser list |
| **Show Greeting** | The "Good morning / afternoon / evening" line with the date |
| **Show Shortcuts** | The *Create New*, *Reports* and *Notifications* buttons |

## What is on it

- **A greeting** by time of day, with the date.
- **Shortcuts**: *Create New* opens the [Command Palette](Command-Palette) ready for the name of what to create; *Reports* opens the report list; *Notifications* opens Frappe's notification panel.
- **A tile for every workspace you can open**, from the same list Frappe's own sidebar uses, so nobody sees anything they could not already reach. A small badge counts your open to-dos in that module.
- **All apps**, a link to Frappe's own desktop.

It follows your theme, your [Density](Density) and right-to-left languages:

![The home page on a dark theme](https://raw.githubusercontent.com/wiki/abbas0444/nexus_theme/images/nexus-home-dark.png)

The *Compact list* layout:

![The home page in the Compact list layout](https://raw.githubusercontent.com/wiki/abbas0444/nexus_theme/images/nexus-home-list.png)

## Good to know

- Anyone can open the page on purpose at `/app/nexus-home`, or with *Open Home* in the command palette, whether or not it is the landing.
- It never replaces the setup wizard on a site that is not set up yet.
- The counts are cached for a minute, so a to-do closed a moment ago may still be counted briefly.

## For developers

```python
nexus_theme.api.get_home_data()   # greeting name, tiles with to-do counts, settings
```

```javascript
window.openNexusHome();
```
