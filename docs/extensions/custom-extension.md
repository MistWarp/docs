---
title: Custom extensions
---

# Custom extensions

**Load from link or file** loads an extension that is not in the extension window. You can point it at a URL, upload a local file, or paste JavaScript source code directly.

Open **Add Extension** and choose **Load from link or file**.

## Ways to load

- **From a URL** - paste a link ending in `.js`. The URL is saved with the project, so the extension reloads from the same URL whenever the project is opened.
- **From a file** - upload a `.js` file from your computer. The extension's code is embedded in the project.
- **From text** - paste the JavaScript source directly.

## What a custom extension can do

Custom extensions start by themselves, whether you add one or open a project that has one. They run [unsandboxed](/building-extensions/unsandboxed): an extension can read and change anything in the project and its editor, so all of its blocks work.

It cannot reach your account, your saved projects, your backups or your settings, because MistWarp keeps the project apart from them. If it wants to do something on Rotur, MistWarp asks you first. The same goes for raw JavaScript blocks from [Patching](/extensions/patching).

MistWarp also asks before a project uses your camera, microphone or location. The project gets nothing until you choose **Allow**. If you say no twice, it cannot ask again until you open the project again. Reading the clipboard does not ask.

You edit, save and undo as usual. A few things work differently in a project like this:

- It takes a little longer to open.
- Data that extensions store in the browser, and Code mode changes you have not applied, are kept for that project only. If you opened the project from a file, they are gone when you close it, unless you save it to MistWarp first.
- To open another project file, use the **File** menu instead of dropping it on the editor.

In a [live session](/editor/collaboration), the code runs for everyone who joins, each in their own locked copy. It can see the names of the people in the session.

If the project closes its own editor, choose **Open again**. It opens the last saved or backed up version.

Class accounts cannot use custom extensions or JavaScript blocks. In the MistWarp desktop app, custom extensions run in [a sandbox](/building-extensions/sandbox) instead. Extensions that need more than that, and raw JavaScript blocks, start turned off. A notice lists them, with a **Turn on** button for each.

:::warning
**Turn on** gives code full access, so it could change or delete your projects. Only use it if you trust whoever made the project.
:::

On a project's page everything runs, because the player is kept apart from your account.

## After loading

Custom extension blocks appear as their own category, just like built-in extensions. The extension is saved with the project, so you do not have to reload it every session, and other people who open the project get the same blocks (loaded from the same URL, or embedded if you loaded from a file or text).

## See also

- [Extensions Overview](/extensions/overview)
- [Building Extensions: Introduction](/building-extensions/introduction)
- [Unsandboxed extensions](/building-extensions/unsandboxed)
