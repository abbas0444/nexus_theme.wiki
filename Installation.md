# Installation

## On Frappe Cloud

Open your site in the Frappe Cloud dashboard, choose **Apps → Install App**, and pick **Nexus Theme** from the Marketplace. Nothing else to do.

## On your own bench

Run these commands. Replace `yoursite.com` with your site name.

```bash
cd /path/to/your/bench
bench get-app https://github.com/abbas0444/nexus_theme.git
bench --site yoursite.com install-app nexus_theme
bench --site yoursite.com migrate
bench restart          # or restart `bench start` in development
```

## What installation does for you

- Creates the **Theme User** role and gives it to every Desk user, so Theme Studio and Sound Studio work at once. New Desk users get the role automatically when they are created or promoted.
- Loads the **17 bundled themes**.
- Creates the **Theme Settings** record with every option switched off, so the app changes nothing about your site until you decide.
- Adds **Theme Studio** and **Sound Settings** to the avatar menu, the **Nexus Theme** tile to the apps screen, and the **Nexus Theme** workspace with all its shortcuts.
- Registers the **Permission Inspector** page for System Managers.

## Updating

Run the usual update, then migrate and restart:

```bash
bench update                      # or: cd apps/nexus_theme && git pull
bench --site yoursite.com migrate
bench restart
```

Your custom themes and sound choices survive updates. New bundled themes never overwrite your own.

The restart matters after an update that renames a page: Frappe keeps the Desk's module sidebar in the web server's memory until the server restarts. Frappe Cloud restarts for you.

## Uninstalling

```bash
bench --site yoursite.com uninstall-app nexus_theme
```

This removes the Theme User role, the menu items, the tile and the app's own tables. It never touches Frappe's own permission records: everything the Permission Inspector changed stays exactly as Frappe's Role Permission Manager would have left it.

## Requirements

| Needs | Version |
|---|---|
| Frappe / ERPNext | 16 |
| Python | Whatever your Frappe 16 bench requires (3.14 or newer) |
| Database | MariaDB with InnoDB |
| Browser | Any modern browser with audio support |
