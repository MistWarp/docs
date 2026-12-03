---
title: The menu bar
---

The menu bar runs across the top of the editor. It holds the dropdown menus (File, Edit, Project, Bookmarks), the Settings button, the project title, and, on the right, your save status and account. This page lists every menu and item.

The far-left **MistWarp** logo is a link to the home page. On narrow windows the menus collapse behind a **More** (☰) button; the items are identical.

Keyboard shortcuts shown below use `Ctrl` on Windows/Linux and `⌘` on macOS. The full list lives in [keyboard shortcuts](/editor/shortcuts).

## File

- **New** creates a fresh project. If your current project has unsaved changes you are warned first.
- **New window** (desktop app only) opens a second editor window.
- **Save now** (`Ctrl+S`) saves to wherever the project currently lives. When you are signed in and the project belongs to you, this uploads to MistWarp. See [project management](/editor/project-management).
- **Save as a copy** (`Ctrl+Shift+S`) saves a new, independent copy.
- **Remix** starts a new project based on the current one.
- **Save to MistWarp** / **Remix to MistWarp** uploads the project to your account. It is disabled with a **No new changes** tooltip when the saved project is already current. A new project, remix, or Scratch import can be shared from the save window; to change sharing on a saved project, use its project page.
- **See project page** opens this project's page on the community site (shown once the project exists on MistWarp).
- **Load from your computer** (`Ctrl+O`) opens an `.sb3` file from disk.
- **Save to (filename)** and **Save as...** save an `.sb3` to your computer. On browsers that support the File System Access API you can save back to the same file; otherwise you get a normal download.
- **Export** contains Scratch `.sb3` export and **Package project** (`Ctrl+P`).
- **Restore points** (`Alt+R`) opens the [restore point](/editor/restore-points) manager; **Create restore point** makes one immediately.

## Edit

- **Restore Sprite / Sound / Costume** brings back the last thing you deleted (disabled when there is nothing to restore).
- **Undo** (`Ctrl+Z`) and **Redo** (`Ctrl+Shift+Z`) undo whatever you did last where you are: block edits on the Scripts tab, typing in a Code mode script tab, a deleted sprite, costume or sound, or the last apply from [Code mode](/editor/code-mode/applying) for scripts and extensions. The item names what it will undo, for example **Undo apply to Sprite1**. Undoing applies is unavailable during collaboration.
- **Turn on Turbo Mode** / **Turn off Turbo Mode** toggles [turbo mode](/editor/stage#turbo-mode), which runs scripts as fast as possible. Shift-clicking the green flag does the same.
- **Addons** opens [addon settings](/editor/addons).
- **Desktop settings** (desktop app only) opens app-level options.
- **Change Username** sets the username reported to projects and cloud variables.
- **Enable / Disable Cloud Variables** toggles [cloud variables](/advanced/cloud-variables) for this session (disabled when they are unavailable).
- **Help** opens the in-editor Help window, a searchable reference to the editor, blocks, and extensions.
- **Products** opens the product catalog: items players can purchase, with test ownership and live publishing.
- **Game Items** opens the collectables window: cross-project persistent items players keep. Items are never sold directly; award them with blocks.

## Mode

A **Mode** menu appears only during the editor's occasional April Fools state. It offers **Normal mode** and **Caturday mode** (cat-themed blocks). It has no effect on how projects run and is off the rest of the year.

## Project

- **Project metadata** shows the open project's author, dates, and contents.

- **Project history** opens the project's commits and what changed in each, branches, and repository connections. See [Version history](/editor/git).
- **Live Collaboration** opens [live collaboration](/editor/collaboration).
- **Debugger** and **Variable Manager** appear when those tools are available, opening the [debugger](/editor/debugger) and [variable manager](/editor/variable-manager).
- **Add Extension** (`Ctrl+.`) opens the [extension library](/extensions/overview) to add or import an extension.
- **New Extension** creates an extension and opens its code in Code mode. See [Writing extensions in the editor](/building-extensions/in-editor).
- **Show Extensions in Code Mode** (`Ctrl+Shift+E`) switches to [Code mode](/editor/code-mode/extensions) and opens the project's extensions in the explorer.
- **Extension Problems** appears when an extension has errors and opens them in the Code mode Problems tab.

## Blocks and Code

The **Blocks** and **Code** buttons next to the menus switch between the block editor and the [Code mode](/editor/code-mode/overview) workbench (`Ctrl+Shift+Y`). Both modes edit the same project.

## Bookmarks

The Bookmarks menu manages [workspace bookmarks](/editor/bookmarks): saved camera positions in the block workspace so you can jump back to a script instantly. From here you can add, switch to, rename, delete, export, import, and clear bookmarks, and organise them into categories. Bookmarks are stored with the project.

Shortcuts: `Ctrl+Alt+T` adds a bookmark at the current position; `Ctrl+Alt+1` through `Ctrl+Alt+0` switch to the first ten bookmarks.

## Settings

The **Settings** button opens the [settings window](/editor/settings): theme, language, compiler and runtime options, [custom FPS](/advanced/custom-fps), [custom stage size](/advanced/custom-stage-size), and more.

## The right side

The account area on the right of the menu bar shows:

- **Save status**, which reflects whether the project has unsaved changes.
- A **live collaboration** presence indicator when a session is active.
- Navigation to the rest of the MistWarp site.
- Your **Rotur account**, or a sign-in prompt. Signing in enables Save to MistWarp, sharing, and cloud sync of your settings.

A **project title** field sits in the middle when you own the project. On project pages you may also see a view counter, a **Share** button, a **Remix** button, and a **See community** button, depending on the project and whether you are signed in. A **Feedback** link is always available.

## See also

- [Keyboard shortcuts](/editor/shortcuts)
- [Code mode](/editor/code-mode/overview)
- [Project management](/editor/project-management)
- [Settings](/editor/settings) and [addons](/editor/addons)
