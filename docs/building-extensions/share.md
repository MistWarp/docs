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

You can send five extensions or updates a day. **Hide** takes an extension off the list without breaking projects that use it.

## Hosting a sandboxed extension

A [sandboxed extension](/building-extensions/sandbox) can be hosted anywhere that serves static files over HTTPS. [GitHub Pages](https://pages.github.com/) is a common choice. Note that GitHub's `raw.githubusercontent.com` links do **not** work as extension URLs; use GitHub Pages (or another static host) instead.

Once it is at a public HTTPS URL, load it in the editor with **Add Extension**, **Load from link or file**, and the URL, or auto-load it with `?extension=<url>`.

## Hosting an unsandboxed extension

An [unsandboxed extension](/building-extensions/unsandboxed) only runs unsandboxed automatically from a trusted origin (see the trusted prefixes on the [unsandboxed page](/building-extensions/unsandboxed)). Since you do not control those gallery domains, the practical options are:

- **Host it yourself and let users opt in.** Serve it at any public HTTPS URL as above. When someone loads that URL, MistWarp loads it sandboxed unless they explicitly choose to trust it, so document that step for your users.
- **Publish it on MistWarp**, as described above. Published extensions run unsandboxed automatically.

## Next steps

[Wrapping up](/building-extensions/wrapping-up).
