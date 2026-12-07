# Changelog

All notable changes to `qalainau/filament-warp-megamenu` are documented here.

## [Unreleased]

## [1.9.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- Menu items that you link with a URL lost their “current page” highlight (and the highlight of their group) after any redraw of the menu, such as adding one of *My links*. They now stay highlighted on their page.
- The menu for public pages (`<x-warp-megamenu::menu>` and `<x-warp-megamenu::button>`) placed inside a Livewire component could set itself up twice after a redraw and a `wire:navigate` visit, so one click opened and closed a panel at once. It now sets itself up only once.

## [1.8.1] - 2026-12-07

### Fixed

- With the launcher or a group menu open, adding or removing one of *My links* (or anything else that redraws the menu) moved the open panel off the right edge of the screen, so its buttons could not be reached. The panel now keeps its place after every redraw.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.8.0] - 2026-12-06

### Added

- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.7.2] - 2026-12-04

### Fixed

- `onboarding()` on phones: the bubbles pointed into the closed side menu (one bubble, *1 / 1*, with its arrow on nothing). When the *Menu* button and the groups are inside ☰, the tour now shows two bubbles under ☰: one says to tap ☰ to open the menu, the other to tap a group in it. New texts `js_tour.tour_menu_drawer` and `js_tour.tour_groups_drawer` in all ten languages; they are only sent to the page when `onboarding()` is on. Wide screens keep the three bubbles.
- *Recently opened records*: the second line (the kind of record, such as “Order”) stayed in the language the record was opened in. It now follows the current language. Records whose resource no longer exists keep the saved name.

## [1.7.1] - 2026-12-03

### Changed

- `onboarding()`: on touch screens, the bubble about groups says to tap a group (it said to rest the mouse on it or click it). New text `js_tour.tour_groups_touch` in all ten languages; it is only sent to the page when `onboarding()` is on.

## [1.7.0] - 2026-12-03

### Added

- **Searches that found nothing** (`->recordMissedSearches()`): the menu editor's *Show usage* lists the words people searched for in the last 30 days that found no page, with how often each was searched and how often a “not found” link was opened after it. Add them as keywords or add the missing page. Who searched is not saved; words that look like email addresses or long numbers are not saved at all.
- **Tab bar on phones** (`->mobileTabBar()`): below 1024 px, a bar at the bottom of the screen with up to four pages (each person's ★ favorites, or the pages you list) and a *Menu* button that opens the drawer.

Both are off by default; panels that don't turn them on look and work exactly as before (same HTML, same queries). The list of searches needs one new table: run `php artisan migrate` (until then, nothing is recorded and nothing breaks).

## [1.6.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.5.4] - 2026-11-30

### Fixed

- Under heavy load, “Clear recent” could empty the list on screen while the server kept it. It now says it couldn't confirm the change and shows what was saved.
- Under heavy load, the icon picker could stay empty until the page was reloaded, and marking announcements as read or clicking in the menu editor could show an error in the browser console. Dragging in the editor now redraws the draft if the reply is missing or cancelled.

## [1.5.3] - 2026-11-28

### Fixed

- **Text is easier to read when the panel color is a light one (Amber, Yellow…)**: the “Next” button of the first-visit tour has a darker background (white text was 2.1:1 on Amber), and the selected tab in the menu editor uses a darker text color (2.9:1 on Amber). Both now read at 4.5:1 or more with every Filament color. The dark theme is unchanged, and so is how the menu looks with the default color (only these two spots are a shade darker).

## [1.5.2] - 2026-11-28

### Fixed

- **Saving “Choose groups” on a busy server could look done when it was not shown**: when Livewire ended the call without its answer, the menu closed with no message and the bar kept the old groups, although the server had saved them. A yellow message now says the change could not be confirmed, and the menu is reloaded so it shows what was saved. The save is not sent twice.
- **Adding one of your own links on a busy server could say the address was wrong**: with no answer, the form stayed open with “Type a name and an address…” although the link had been added, so adding it again made a copy (and a cancelled call left an error in the browser console). The same yellow message now shows, the form closes and the menu is reloaded. A star that could not be confirmed after reading the stars again shows the message too.
- **× on your own links removes the link you clicked**: on a list that was not redrawn after a missing answer, × could remove the link that had moved into that place. It now removes the link with that address, or nothing if it is already gone.

## [1.5.1] - 2026-11-28

### Fixed

- **The menu no longer stops when the server is slow to answer a star or the to-do list**: on a busy server Livewire sometimes ends a call without its answer. Starring or unstarring a page then broke the menu ("Cannot read properties of undefined (reading 'includes')"), and the launcher's to-do list broke the same way. The star is not sent twice (it would undo itself); the menu reads the starred pages again so it matches what was saved. The to-do list, counts, charts and search are asked once more, and the to-do list keeps what it showed if there is still no answer.
- Saving the shown groups no longer leaves an error in the browser console when the call is cancelled.

## [1.5.0] - 2026-11-23

### Added

All five are opt-in: a Mega Menu that does not call them renders the same HTML, runs the same queries and loads the same CSS and JS as 1.4.4.

- **Favorites bar** (`favoritesBar()`): the pages a person starred, as icons in the top bar, one click away without opening the launcher. Starring, unstarring and reordering in the launcher update the bar without a reload. Pages the person cannot see are never shown.
- **Section tabs** (`MegaGroup::tabs()`): a column group with several sections shows them as tabs on the left and the chosen section on the right — for groups with many pages. Keyboard: ↑ ↓ between tabs, → into the section.
- **Panel switcher** (`panelSwitcher()`): one button in the top bar (and at the top of the mobile drawer) to move between your Filament panels. Only panels the person can access are listed, and a panel with tenancy opens in a tenant the person belongs to.
- **Visual presets** (`preset()`, `Preset::Soft`, `Preset::Outline`, `Preset::Contrast`): a finished look for the bar and panels in one line, in light and dark mode.
- **Announcements** (`announcements()`, `Announcement`): a "What's new" list in the launcher and a dot on the Menu button until the person opens it. Dates follow the panel's time zone, and read state is kept per person, panel and tenant. Run `php artisan migrate` to add the `warp_megamenu_announcement_reads` table (nothing else uses it).

## [1.4.4] - 2026-11-23

### Fixed

- **The "new" dot follows the panel's time zone**: the last day of `new()` ended at midnight UTC, so with the panel set to e.g. America/New_York the dot disappeared during the evening of its last day. The last day now ends at the end of that day in the panel's time zone, and the editor's "30 days from today" button counts from the panel's today.
- **Duplicate item for a page other than a resource's index**: an item written with `MegaItem::resource($resource, 'page')` or `MegaItem::page()` that opens the same URL as a Filament navigation item (a resource's extra page, a custom navigation item) now merges into that navigation item, instead of showing the same page twice.

## [1.4.3] - 2026-11-20

### Fixed

- **Console error `warpMegaMenu is not defined`**: on pages where Livewire re-renders the component inside another Alpine component, the browser console could show `warpMegaMenu is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.4.2] - 2026-11-19

### Fixed

- With the top navigation, the browser no longer reports “ResizeObserver loop completed with undelivered notifications.” when the page opens or the window is resized, whenever some groups go into **More**. Error trackers (Sentry, Bugsnag) and session replays no longer count it as an error on every page.

## [1.4.1] - 2026-11-16

### Fixed

- **Static analysis**: Larastan no longer reports “Call to an undefined method” for `Action::openMegaMenu()`. The plugin ships `extension.neon`, a PHPStan extension that reads Filament's macros (loaded automatically with `phpstan/extension-installer`; otherwise add it to `includes`). See “Static analysis” in the README.

## [1.4.0] - 2026-11-15

### Added

- `canAccessUsing()` and `canWriteUsing()` decide per page who can open the menu editor and *All pages* (for your app's own roles).

### Fixed

- Accessibility: the row of group tabs in the menu editor is now a group of toggle buttons (`aria-pressed`), because it also holds the buttons that move a group and add one. As a tab list it was not valid for screen readers.
- Recent records no longer show records the person can no longer open (the policy says no, the record was deleted, or the page is closed); the list fills up with older ones instead.
- *My links*, links in made menus and the editor's external links that point to a page of the panel are hidden while the person may not open that page.

## [1.3.3] - 2026-11-14

### Fixed

- Accessibility: the first-visit tour bubble now has a name for screen readers (the text of the current step).
- Accessibility: grey text in dark mode (panel and section descriptions, section headings, the keyboard hints, search messages, chart labels, and the hints of the menu editor) is now light enough to read (4.5:1). The selected group tab of the menu editor in dark mode, and the pages already in the group, are readable too; the pages already in the group are shown with a dashed border and lighter text instead of being made transparent.
- The "+" next to a link in the preview of the menu editor is no longer an empty link for screen readers.

## [1.3.2] - 2026-11-12

### Security

- Now requires Filament 5.11 or later (was 5.0). Older versions do not have Filament's `#[Unexposed]` attribute, which the plugin uses to keep internal methods of the menu and the menu editor (such as importing a menu file) from being called directly from the browser. The tests now also run on the lowest supported versions before each release.

### Fixed

- A page whose navigation label is empty was not added to *Recently opened* (an error was reported in the log each time it was opened). It is now listed under a name made from its class.
- **No more “Nothing found” while records are still being searched:** typing `#1042` showed *Nothing found for “#1042”* for a moment, then the order once the answer arrived — people pressing Enter right away thought the number did not work. While the search waits for you to stop typing and for the answer, it now shows *Searching records…* instead, and pressing Enter during that moment opens the first result once the answer arrives (before, Enter did nothing, or opened the first link under *Nothing found*).
- **The kind of record under a number starts with a capital letter:** in a panel that keeps model labels in lower case (`$hasTitleCaseModelLabel = false`), the line under a record opened by its number read *order*; it now reads *Order*.
- **Translations:** German — the editor's button that goes back to previewing the menu as yourself now reads *Zurück zu meiner Ansicht* (was *Als ich ansehen*). Brazilian Portuguese — the search is called *pesquisa* everywhere (it was *busca* in some places).

## [1.3.1] - 2026-11-11

### Changed

- **The original text under each field while typing another language:** with a language chosen in *Names in*, every field you can type per language now shows its original text under it (*Original: Paper cups*). Before, the original showed only as the placeholder, so it disappeared as soon as the field held a translation — in the panel menu and in menus you make.
- **No tour bubbles on the menu editor:** with `->onboarding()`, the three bubbles for people opening the menu for the first time no longer start on the *Edit the menu* page, where they covered the heading and the explanations. They still start on every other page.

### Fixed

- **Line breaks in Japanese and Chinese:** panels, the launcher and the menus on public pages now use `line-break: strict`, so a line no longer starts with ー, a small kana or a closing punctuation mark (a card read 「メニュ／ーも」).

## [1.3.0] - 2026-11-11

### Added

- **Menus you make in several languages:** with `->editorLocales([...])`, the *Names in* list now also shows when you edit a menu you made. Choose a language and type its texts — the menu's name, the names and descriptions of groups and links, column headings, tags, the card, the link at the top right and the buttons under the panel; the original text shows as the placeholder and the preview and group tabs switch to that language. `<x-warp-megamenu::menu>`, `button` and `footer` and the button in the panel bar show the texts of `app()->getLocale()`, and the original text where none was typed, so one menu can serve a site in several languages. The texts are saved with the menu and travel with *Export / import*; removing a link removes its texts too. Before, a menu you made had its texts in one language only.

### Fixed

- **Links to a part of a page in made menus:** a link with `#` (`/#reviews`, `/pricing#teams`) was marked as the current page (`aria-current="page"`, the accent colour on the link and its group) whenever the page around it was open, so on a home page with several such links every one of them and their groups looked current. A link with `#` is now never the current page; links without one work as before.

## [1.2.0] - 2026-11-10

### Security

- **Icon colour of links in made menus:** the icon colour saved with a link of a menu made in the editor is now used only when it is a colour name (`success`, `info`, …). Before, a value sent by changing the editor's request by hand was written into the `style` attribute of the link, so someone who may edit menus could change how the bar looks for everyone.

### Fixed

- **Groups named in Japanese, Chinese, Korean and other scripts:** `Str::slug()` turned such names into an empty string, so every group got the key `group:` (the bucket for pages without a group): the groups were merged into one panel, with the last group's name and description. Names that slug to nothing now get a key made from the name itself (`group:u-…`). Keys of names written in Latin letters do not change, so menus saved in the editor keep working.

### Changed

- **Tenant index on the layout history:** a new migration (`update_warp_megamenu_layout_versions_add_tenant_index`) indexes `warp_megamenu_layout_versions` by `tenant_type`, `tenant_id`, `panel`, `audience` and `publish_at`. The history is read per tenant, so in an app with many tenants the history and the scheduled changes no longer scan the other tenants' rows. Run `php artisan migrate` (it runs by itself when the migrations are not published; published apps publish again with `--tag=filament-warp-megamenu-migrations`).

## [1.1.1] - 2026-11-09

### Changed

- **“More below” on long panels:** a panel taller than the screen (often the launcher) now shows a small *More below* label and a light shadow at its bottom edge while there is more to scroll to, so the pages below the edge are not missed where scrollbars stay hidden (macOS with a trackpad, touch screens). Clicking the label scrolls the panel down without moving the focus out of the search box; the label goes away at the end of the list. The label is translated into the 10 languages of the plugin.

## [1.1.0] - 2026-11-09

### Added

- **Open a panel from an action:** `->openMegaMenu('group:sales')` on any Filament action — a table row action, a form action, a page header action — opens that group's panel as if the group were clicked in the bar (from *More*, beside the sidebar group, or in the drawer on phones). Without a group it opens the launcher. It takes a group key, a group name, a navigation group enum or `'menu:…'`.
- **Open from your own button:** the browser event `warp-megamenu-open` (`$dispatch('warp-megamenu-open', { group: 'group:sales' })`) does the same from any Blade view, widget or render hook.
- **The launcher at the right end of the bar:** `->launcherPosition('end')` puts the *Menu* button at the right end of the bar, before the search box and the user menu; its panel opens toward the left.

## [1.0.0] - 2026-11-08

### Added

- **Mega panels from your navigation:** every navigation group opens as a wide panel, with no configuration. `MegaGroup` (description, columns, width, a card, *View all*, *+ New* buttons, bento and flow layouts, plain dropdowns), `MegaSection` (headings, dividers, spans, items in columns) and `MegaItem` (descriptions, coloured icons, tags, keywords, coloured *new* dots, locked items, help links, child items, external links and Filament actions). `HasMegaMenuItem` to write an item next to its resource.
- **Numbers:** `->stat()` read only when a panel opens, Filament badges, `->poll()` and `->zeroBadges()`.
- **The launcher:** search over pages and records (ignoring case, accents, width and kana), `RecordLookup` to open a record by its number, favorites, recently opened pages and records, *Recommended* and *To do*.
- **Opening:** click or hover with a delay, switching between groups, a *More* button for groups that do not fit, keyboard navigation, a `g m` shortcut, `g 1`–`g 9` (or `MegaGroup::shortcut()`) to open a group's panel, shown on the group button, animations that respect reduced motion, right-to-left pages.
- **Sidebar flyout**: the sidebar lists only the groups, each opening its panel (also from the collapsed sidebar); `groupsOnly: false` keeps Filament's list of pages. A **full-screen drawer** on phones.
- **Changing the menu:** each person chooses their groups; with `->editable()`, allowed people edit the menu on a live preview of the real panel (names, descriptions — also under a group name —, icons with an icon picker, tags and their colours, the “new” dot with its last day and colour, the panel of the *Menu* button (button name, the parts of its left column, pages recommended to everyone, its card), the *View all* link and the card with its picture — each clicked in the panel and edited on its own —, order, columns, groups — and new groups added from templates (columns, columns and a card, tiles, steps with arrows) —, pages dragged in from a list of the panel's pages, hidden pages, links, buttons under a panel added, renamed, hidden and moved, and a format — colours, font, size, bold, italic, underline — for every part), saved per panel and tenant, and undo it all.
- **Menus you make:** any number of menus made in the editor (groups, columns, links to web addresses or panel pages — dragged in from a list of the panel's pages —, cards with an uploaded picture, buttons under each panel, the same formats), shown as a button in the panel bar or placed on public pages of the app with `<x-warp-megamenu::menu name="…" />` and `<x-warp-megamenu::button menu="…" />` (no Filament, Alpine or Livewire needed on those pages).
- **Menus per role** (`->audience()`), **preview as someone else**, a **history** of every saved menu with going back, **publishing later** at a date and time, **export and import** of all menus, and **names in other languages** (`->editorLocales()`) in the editor.
- **Usage** in the editor (people who opened each page in 30 days, pages nobody opened), **automatic recommendations** (`->autoRecommended()`), other names and **shortcuts** for pages (`->shortcut('g o')`), and **colour rules** for numbers.
- **Search** finds the create pages as *Actions* and shows **recent searches**; each person can put the groups in **their own order** and add **their own links**; a **tour** for new people (`->onboarding()`); a **small chart** in a panel (`MegaChart`).
- **Items made from data** in menus you make (`->menuSources()`), **schema.org** navigation for search engines, and a **footer** component (`<x-warp-megamenu::footer>`).
- **All pages:** a printable page with every page and its description (`->sitemap()`).
- Favorites, recent pages, the edited menu and choices are kept per user, panel and tenant (`tenantKeyUsing()`, `php artisan warp:assign-tenant`).
- Render hooks, publishable views, and ten languages.
