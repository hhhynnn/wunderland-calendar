# Wunderland Calendar

Plan Markdown tasks in day, week, month, and year views, or review them in a filterable task list. Drag tasks to reschedule them, organize them with tags, and use the annual heatmap to see when tasks are due or completed. Wunderland Calendar reads both Tasks-style emoji dates and Dataview inline task fields.

## Getting started

1. Open **Wunderland Calendar** from the ribbon and pick a view from the toolbar.
2. Create a task in the calendar or add a checkbox with a date to a Markdown note, such as `- [ ] Send the weekly update 📅 2026-12-18`.
3. Use the toolbar to filter tasks, or open the sidebar view to see your list alongside the daily timeline.

Press **Command + Enter** on macOS or **Alt + Enter** on Windows to save from the task editor.

## Install from a release

Download `main.js`, `manifest.json`, and `styles.css` from the same release. Place them in the vault's `.obsidian/plugins/wunderland-calendar` folder and enable **Wunderland Calendar** in **Settings → Community plugins**.

When moving from `gantt-calendar-personal`, close Obsidian and copy its `data.json` into the new plugin folder to bring your settings with you. Keep this file inside your vault. It can hold synchronization credentials. Reopen Obsidian, disable `gantt-calendar-personal`, and enable **Wunderland Calendar**. Custom hotkeys use the new plugin's command IDs and can be reassigned in **Settings → Hotkeys**.

## Build from source

With Node.js 22 or newer, run these commands from the repository root.

```sh
npm ci
npm ci --prefix upstream
npm run build
```

The three installable files are generated in `dist/`. The `upstream/` folder contains the TypeScript, styles, tests, and dependency lockfile from Gantt Calendar 1.6.2 at commit `529bed09d78cd8fdfa4750c9b7feaa2406a4d62e`. The build bundles that source with esbuild and applies the JavaScript and CSS patches in `patches/`. Those patches preserve changes originally made directly to the personal build. A patch that cannot be applied stops the build.

`npm test` runs the upstream regression suite and builds and syntax-checks the patched plugin. When editing the patches, rebuild and smoke-test the result in Obsidian.

## Network access

The calendar and task list work offline with Markdown files in your vault. Configured integrations contact the service you choose and require access to that account or server.

- Feishu uses Feishu’s OAuth and Open Platform APIs to sign in and sync tasks. Depending on the sync direction and filters you configure, task titles, descriptions, dates, and completion status can be sent to Feishu.
- The Microsoft To Do connector uses Microsoft Graph for task access. Calendar connectors use Google Calendar, Outlook, iCloud, or the CalDAV server you configure to access calendar data. These services receive the authentication and calendar data needed for the requested integration.

## Credits and license

Wunderland Calendar is derived from Gantt Calendar 1.6.2. Sugar (`sustcsugar`) is the original author and a contributor through the upstream project. [Gantt Calendar source](https://github.com/sustcsugar/obsidian-gantt-calendar/tree/1.6.2)

The plugin is distributed under the MIT License. [License and original copyright notice](./LICENSE)
