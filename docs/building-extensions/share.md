---
title: Sharing your extension
---

# Sharing your extension

You can publish an extension on MistWarp, or host the file yourself.

If you only want to use your own extensions in your own projects and distribute them with the [packager](/packager/overview), you do not need to host or submit anything. The packager always bundles and runs extensions unsandboxed as part of the exported project.

## Publishing on MistWarp

Sign in and open [mistwarp.org/extensions](https://mistwarp.org/extensions), then choose **Publish**. You need:

- One `.js` file of up to 1 MB. Send the code as you wrote it, not minified.
- A name, a short description and up to five tags.
- The ID that your `getInfo()` returns, written out in the code as in `return {id: 'myextension', ...}`.
- A version number such as `1.0`, and notes about what changed.

Claude reads every version before it is published, which usually takes a few minutes. You get a notification when it is out, or one that says what to fix. An extension is denied when it does something people would not expect from its description, takes account data, loads code from somewhere else, hides what it does, or contains text written to the reviewer. Comments are removed from the published file, except license notices.

Published extensions appear on the site and in the editor for everyone. They run with full access, because the exact file was checked. An extension that can run code the project supplies, such as one with a "run JavaScript" block, opens the project in a [locked copy of the editor](/extensions/custom-extension).

To release an update, choose **New version** on the extension's page. Version numbers only go up, and an older version stays available for projects that use it until they update. If you rename or remove blocks, people are warned before they update.

You can send five extensions or updates a day.

The extension's page has a **Try it** section, where anyone can drag its blocks into a workspace and run them without starting a project. People can switch to an older version there, and compare the code of two versions.

### Managing your extensions

**Your extensions** at [mistwarp.org/extensions](https://mistwarp.org/extensions?tab=mine) lists everything you sent. The menu with three dots, there and on each extension's page, has:

- **Edit details** changes the description, tags and link at once. The name changes with your next version, because it is checked with the code.
- **Hide from the store** takes it off the list. **Show in the store** puts it back.
- **Delete** takes it out of the store for good, with its banner and votes. Nobody else can get its address.

On the extension's page you can also:

- Choose **Add a banner** to show your own picture instead of the puzzle piece. Use a PNG, JPG or WebP file. It is cropped to twice as wide as it is high, and works best at 1200 by 600 pixels. You can pick one when you publish, too.
- Choose **Withdraw** next to a version that is still waiting to be checked.
- Choose **Take back** next to a published version that has a problem. People get the version before it, and the next one needs a higher number. The only published version cannot be taken back, so hide or delete the extension instead.

Code that was published stays online after you delete an extension or take back a version, so projects that use it keep working. Do not put anything secret in it.

## Hosting a sandboxed extension

A [sandboxed extension](/building-extensions/sandbox) can be hosted anywhere that serves static files over HTTPS. [GitHub Pages](https://pages.github.com/) is a common choice. Note that GitHub's `raw.githubusercontent.com` links do **not** work as extension URLs; use GitHub Pages (or another static host) instead.

Once it is at a public HTTPS URL, load it in the editor with **Add Extension**, **Load from link or file**, and the URL, or auto-load it with `?extension=<url>`.

## Hosting an unsandboxed extension

An [unsandboxed extension](/building-extensions/unsandboxed) only runs unsandboxed automatically from a trusted origin (see the trusted prefixes on the [unsandboxed page](/building-extensions/unsandboxed)). Since you do not control those gallery domains, the practical options are:

- **Host it yourself and let users opt in.** Serve it at any public HTTPS URL as above. When someone loads that URL, MistWarp loads it sandboxed unless they explicitly choose to trust it, so document that step for your users.
- **Publish it on MistWarp**, as described above. Published extensions run unsandboxed automatically.

## Next steps

[Wrapping up](/building-extensions/wrapping-up).
