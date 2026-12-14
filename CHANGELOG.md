# Changelog

Notable changes to Hyprkarl. Releases are annotated git tags on `main`;
entries here are written by hand when a release is cut. From v1.0.0, a
breaking change bumps the major version and is called out explicitly.

## v2.0.1 (2026-12-13)

- `hk-pkg-upgrade` asks to reboot only when a package actually changed. Before,
  it offered a reboot even when pacman refused the whole upgrade, such as
  when a kernel module needed a driver version the repos did not have yet.
  A failed or empty upgrade now waits for a key so its output stays readable.
- Floating windows spawned by Hyprkarl's launcher bindings (file manager,
  dictionary, editor) open on the active workspace again. Hyprland 0.57
  stopped treating `workspace = "current"` in a window rule as "the active
  workspace"; the string now creates a literal workspace named `current`,
  and sent the windows there. The rule is dropped: newly launched TUI
  windows open on the active workspace by default.
- Screenshots freeze the screen while you select, so an open panel still
  appears in the shot. The panel now closes when the capture starts instead
  of staying open afterwards.
- An update finishes applying with the commands it just downloaded. Before,
  the rest of the apply ran the previous version's code, so an update that
  moved Hyprkarl's files could leave broken links behind, such as agent
  skill links named `*`. The next apply removes those.
- `hk-video-compress` works with a relative input path. Before, ffmpeg ran
  from its log directory, couldn't find the file, and the command still
  reported success. A failed encode now stops with an error.
- A bar widget no longer draws a divider against the island's edge when
  the widgets before it are hidden. The recording indicator showed a doubled
  left border while the update indicator was hidden.
- AUR installs show "Done" as soon as the package is installed. Before, the
  installer rebuilt the `locate` index first, which took minutes on systems
  with many snapper snapshots. The nightly rebuild still keeps it current,
  and a migration stops it from indexing `.snapshots` directories.
- LocalSend opens floating and centered again. It now reports its window
  class as `org.localsend.localsend_app`, which the old rule didn't match.

## v2.0.0 (2026-10-23)

- Breaking: a menu's `widthRole` is replaced by two settings: `search: true`
  keeps the search field shown, and `width` is `small`, `medium`, or `large`.
  An update converts `widthRole` in your `menu.json`: `search` becomes a
  `medium` search menu and `reference` a `large` one. Every menu now scrolls
  past the theme's `shell.menu.rows` rows. The theme keys `shell.menu.width`,
  `searchWidth`, and `referenceWidth` are now `shell.menu.widths.small`,
  `medium`, and `large`, and `searchRows` is `rows`.
- The launcher lists the applications you launch most first before you
  type. Set `applications.order` to `name` in your `shell.json` to keep it
  alphabetical.
- btop follows the theme on fresh installs. The installer kept CachyOS's
  btop config, which used Noctalia's colors; it is now backed up and replaced
  with Hyprkarl's, and an update points btop's color theme at the theme.
- btop, Neovim, and Yazi's theme files are linked like Hyprkarl's other
  configs, even next to a config of your own, and Yazi's `theme.toml` now
  comes from the theme. These files belong to the theme: change colors
  through a theme. An update backs up a file of yours at one of their paths
  to `~/.local/state/hyprkarl/replaced-configs-*`.
- The checkout is reorganized so each folder says how its files reach you:
  `config/` is all linked, `defaults/` holds only fallbacks your own file
  replaces, and `templates/` holds what is copied. Hyprland's modules are
  linked next to `hyprland.lua` again, and the shell's `shell.json` and
  `menu.json` defaults are linked in `~/.config/quickshell/defaults/`. If an
  update reports that a file blocks a Hyprkarl link in `~/.config/hypr/`,
  rename your file.
- Yazi's starting config drops the unused smart-filter plugin.
- GNOME Keyring provides persistent application credentials.
  Installs and updates enable its user service and create a
  passwordless default keyring when none exists.
- Restart and Shut Down from the menu still go through after an NVIDIA driver
  update. The closing screen can't start until you reboot onto the new driver,
  so they now skip it and restart or shut down directly instead of closing
  your apps and stopping there.
- Caffeine turns on again after its inhibitor was killed from outside.
  Before, it failed with "Unit hyprkarl-caffeine.service was already loaded"
  until you logged out.
- Menus and the app launcher scroll smoothly again, with momentum after a
  touchpad swipe, instead of in plain wheel steps.
- The Icons and Keybindings menus open at their normal height instead of
  filling the screen until you search.
- Menu search ranks its results the way the app launcher does, best matches
  first, and no longer matches letters scattered through a label, so
  "monitor" no longer finds "Move window silently to scratchpad".

## v1.1.1 (2026-10-06)

- The app launcher ranks its results instead of listing every match
  alphabetically. Name matches come first, then generic names, keywords,
  commands, and categories; app descriptions no longer match at all. Apps you
  launch often move up among similar matches.
- [Updating](docs/updating.md) shows the full steps for following `develop`,
  including fetching its branch, which the install clone leaves out.

## v1.1.0 (2026-10-03)

- Tokyo Night uses its purple as the main accent, with blue and teal after
  it, so the shell, window borders, and wallpaper stand apart from its blue
  base instead of blending into it.
- Loam's secondary accent is its amber instead of a slightly yellower copy of
  its green, so Yazi, Qt highlights, btop, and fastfetch get a second color.
- Fastfetch belongs to the theme: each theme renders its whole config, with
  the logo in the theme's own accents. Change it with `fastfetch` keys in a
  theme overlay, or replace it with your own `~/.config/fastfetch/config.jsonc`.
  An unedited starting copy in `~/.config/fastfetch/` is removed so the
  theme's takes over; an edited one is kept. Log in again after updating.

## v1.0.2 (2026-10-03)

- Notifications render the markup apps send in their text (bold, italic,
  underline, links) instead of showing the tags. Images in the text are
  dropped.

## v1.0.1 (2026-10-03)

- The update icon now sits left of the clock in the default bar.
- `hk-update all`, which the update icon runs, now asks "Apply this update
  now?" after its review, since saying yes starts the apply. `hk-update sync`
  on its own still asks whether to stage the revision.
- Version numbers are now defined: major breaks a stability promise, minor
  adds, patch fixes. See [Versions](docs/updating.md#versions).
- `hk-version` appends `-dirty` when tracked files in the checkout have local
  changes.

## v1.0.0 (2026-10-03)

The desktop shell, configuration model, theme system, and updater were all
rebuilt, so installs from the AGS-era `develop` branch (at or before
`3df882e`) have no automatic upgrade. Follow
[Upgrading to 1.0](docs/upgrading-to-1.0.md).

### Desktop shell

- Breaking: Quickshell replaces the AGS bar, rofi menus, the launcher and
  calculator, mako, the OSD, hyprpolkitagent, and hyprlock. One shell draws the
  bar and its feature panels (display, audio, network, Bluetooth, power,
  calendar), the command menu, launcher and open-with picker, calculator,
  wallpaper carousel, notifications, OSD, and polkit prompt. `hk-shell` starts,
  restarts, and controls it.
- The lock screen runs as its own process, so restarting the shell never
  unlocks the session. It locks before reading the theme, authenticates
  passwords through `/etc/pam.d/login`, and scans fingerprints when fingers
  are enrolled. Hypridle locks before every suspend.
- Panels and modals share keyboard navigation: arrows or H/J/K/L within a
  section, Tab between sections, Escape or Q to close.
- The display panel changes resolution, refresh rate, scale, and enabled
  outputs with a ten-second keep-or-revert trial, and an arranger positions
  and rotates monitors. The layout persists in XDG state, outside your config.
- Menus are data: `defaults/menu.json` plus your
  `~/.config/quickshell/settings/menu.json`, with fuzzy search across submenus
  and dynamic entries for themes, keybindings, icons, Docker services, and
  fingerprints.
- Caffeine pauses idle locking and sleep with an idle inhibitor; manual
  suspend and lid close still lock.
- The shell runs from `~/.config/quickshell/`, so personal QML can import any
  part of it. Each built-in (launcher, menu, notifications, OSD, calculator,
  wallpaper picker, polkit prompt, bar) can be switched off and replaced by
  your own QML answering the same IPC target, without editing Hyprkarl's
  files. Any `hk-*` command, including `hk-lock`, can be replaced by a script
  of the same name in `~/.local/bin/`.

### Configuration

- Breaking: personal configuration lives outside the checkout, so updates
  never touch it and no Git branch is needed. Hyprland modules, hooks, and
  themes go in `~/.config/hyprkarl/`; shell and menu settings and personal QML
  go in `~/.config/quickshell/`.
- Breaking: shipped Hyprland modules moved to `defaults/hypr/`. Personal
  Hyprland settings go in `~/.config/hypr/hyprland.local.lua`, which loads last.
- Breaking: application configs keep receiving Hyprkarl's defaults. Terminals
  and Hypridle, Hyprpaper, and Hyprsunset load Hyprkarl's settings, then your
  `local.*` file; Hypridle's timeouts and actions are variables you redefine
  there. Portal and terminal choices are defaults your own file replaces. GTK
  and Qt follow the theme. Only btop, fastfetch, Neovim, and Yazi are copied
  once, when you have none of their files. Ghostty's config is now
  `config.ghostty`.
- Hyprkarl no longer installs desktop-file overrides to hide applications; the
  launcher hides them through `applications.hidden` in `shell.json`.
- Shell behavior comes from `defaults/shell.json` with your
  `~/.config/quickshell/settings/shell.json` merged over it: objects merge,
  arrays replace. The `modules` object turns built-in parts of the shell on or
  off. Bar widgets include configurable command widgets and your own QML
  widgets, and one personal QML root can add independent surfaces or replace
  the bar.
- Lifecycle hooks run your executables after login, updates, theme changes,
  and wallpaper changes.
- A `hyprkarl` skill for coding agents (Claude Code, Codex, and others that
  read `~/.agents/skills`) explains where each kind of change belongs, so an
  agent customizing the system works with Hyprkarl instead of around it.
  Installing or updating links it where those agents look, including for
  agents installed later.

### Themes

- Breaking: the theme compiler is part of Hyprkarl. A theme is one typed
  `theme.yaml` source instead of a directory of per-app files; old custom
  themes must be recreated. A personal theme, or a same-name overlay with only
  the values you change, lives in `~/.config/hyprkarl/themes/<name>/`.
- `hk-theme set` builds the theme under `~/.local/state/hyprkarl/` and switches
  to it without editing the checkout. A failed build leaves the current theme
  in place.
- Added the `loam` and `tokyo-night` themes, per-theme icon families, light
  theme support for GTK, and an optional generated wallpaper.
- Themes set the mouse cursor theme (`desktop.cursor_theme`, Adwaita by
  default) for Hyprland and for apps that draw their own cursor. Cursor size
  stays in Hyprland's `envs.lua`.

### Updates

- Breaking: `hk-update sync` fetches and shows incoming commits, then records
  the revision you reviewed; `hk-update apply` moves to it, seeds new starting
  configs, restows, rebuilds the theme, and restarts the shell. Within
  `apply`, packages are installed and retired ones reviewed once, then
  numbered one-time migrations run. The `tui` and `dotfiles` actions and their
  `--force` and `--adopt` flags are gone. Update state lives under
  `~/.local/state/hyprkarl/update/`.
- Breaking: `install.sh` replaces `setup-all.sh` and the `setup-*.sh` scripts.
  It bootstraps the updater and runs the same `hk-update apply` an update
  does. It moves the system's own configs that block Hyprkarl's links to
  `~/.local/state/hyprkarl/replaced-configs-<date>/`.
- Breaking: Hyprkarl logs in through greetd instead of SDDM, starting the
  session automatically at boot, as CachyOS's current Hyprland edition does.
  Upgrades switch the display manager at the next boot and offer SDDM for
  removal.

### Commands

- Breaking: the `hk-menu-*` commands are gone; call
  `hk-shell menu toggle <menu-id>`. `hk-ags` became `hk-shell`, and
  `hk-menu-keybindings --print` became `hk-keybindings-list`.
- Yazi gained image actions to set a wallpaper, clear metadata, and convert to
  JPG. Screenshots no longer close an open panel. `hk-dictionary` uses the
  FreeDict server.
- Retired packages, reviewed once by `hk-update packages`: AGS and its astal
  libraries, dart-sass, rofi, rofi-calc, wofi, waybar, mako, hyprlock,
  hyprpolkitagent, kvantum, dolphin (replaced by Nautilus), and wifitui-bin
  (replaced by wifitui).

## v0.1.0

First tagged release, marking the settled runtime shape:

- Lua-based Hyprland configuration (`config/hypr/`), with keybindings and
  window rules split into per-topic modules
- AGS/Astal TypeScript bar with data-only widget and layout configuration,
  flyouts, autohide, and a typecheck harness
- Theme system covering Hyprland, the bar, rofi, terminals, mako, hyprlock,
  GTK, and Qt, with three shipped themes (hyprkarl, everforest, gruvbox) and a
  companion [theme generator](https://github.com/KarlJussila/hyprkarl-theme-generator)
- The `hk-*` command suite and rofi menu system
- Baseline-commit update model (`hk-update`) with a guided TUI, plus manual
  sandbox test harnesses under `tests/`
- Stow-based install (`setup-all.sh`) with re-run safety guards

Breaking change for pre-release installs: verb-first commands were renamed to
noun-first (`hk-launch-browser` → `hk-browser-launch`, `hk-record-screen` →
`hk-screen-record`, `hk-find-icon` → `hk-icon-find`, and 13 more — see
`docs/commands.md`). Custom bindings or scripts referencing old names need
updating.
