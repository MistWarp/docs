---
title: Extensions overview
sidebar_label: Overview
---

# Extensions overview

Extensions add extra blocks to the palette that are not part of the core block categories. An extension can add a whole new instrument set, drive a physical robot over Bluetooth, read a webcam, or inject raw JavaScript into your compiled project. Once loaded, its blocks appear as a new category at the bottom of the blocks palette.

## Adding an extension

Click the **Add Extension** button in the bottom-left corner of the editor (the icon below the blocks palette). This opens the extension window. The list is on the left. Choose an extension to see more about it on the right: who made it, what it can use, its documentation and its versions. Press **Add to project** to load it. Its blocks are added to your project immediately and are saved with the project, so anyone who opens the project later gets the same blocks. The window stays open, so you can add several.

You can do all of it from the keyboard: type to search, move with the arrow keys and press Enter to add.

The list is grouped by where extensions come from:

- **Scratch** has the extensions you know from Scratch.
- **Community** has extensions people published on MistWarp. Every version is checked before it appears. The heart votes for one you like.
- **MistWarp** has the extensions built into MistWarp.
- **TurboWarp** has the TurboWarp gallery.

## Extensions in your project

**In this project**, at the top of the list, has the extensions the project uses. Choose one to jump to its blocks, open its code or remove it.

When a community extension has a newer version, it is marked **Update** in the list. Projects never change version by themselves. If the new version drops or changes blocks your project uses, MistWarp tells you which ones and asks first.

Some extensions do more than add blocks:

- **Hardware extensions** (micro:bit, LEGO, Vernier sensors) open a connection dialog so you can pair a device over Bluetooth before the blocks do anything.
- **Camera extensions** (Video Sensing, Face Sensing) ask your browser for webcam permission the first time they run.

## Built-in vs remote extensions

There are two kinds of extension in the window:

- **Built-in** extensions are bundled with the editor and load instantly, offline. These include MistWarp Blocks, Patching, Music, Pen, Video Sensing, Text to Speech, Translate, Makey Makey, and the hardware extensions.
- **Remote** extensions are downloaded from a URL the first time you load them, so they need an internet connection to load. Face Sensing and everything under **Community** and **TurboWarp** are remote.

A few built-in extensions also need the internet to actually work (not just to load): Text to Speech and Translate call an online service every time you use them, and hardware extensions may fetch firmware or connection assets.

## Loading a custom extension

If an extension is not in the window, you can load it yourself from a URL, a local file, or pasted JavaScript source. Open the extension window and choose **Load from link or file**. See [Custom Extensions](/extensions/custom-extension) for the details, including the difference between sandboxed and unsandboxed extensions and what runs in a locked copy of the editor.

## Compatibility with Scratch

Some extensions are marked as incompatible with Scratch (MistWarp Blocks, Patching, and most custom extensions). Projects that use them will not run on scratch.mit.edu. Extensions that came from Scratch itself (Music, Pen, Video Sensing, Text to Speech, Translate, Makey Makey, and the LEGO / micro:bit / Vernier hardware extensions) stay compatible with Scratch.

## Writing your own

If you want to build an extension rather than just use one, start with [Building Extensions: Introduction](/building-extensions/introduction). When it works, you can [publish it](/building-extensions/share).

## See also

- [Custom Extensions](/extensions/custom-extension)
- [MistWarp Blocks](/extensions/mistwarp-blocks)
- [Patching](/extensions/patching)
- [Building Extensions: Introduction](/building-extensions/introduction)
