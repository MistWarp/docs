---
title: What the sandbox is
---

# What the sandbox is

Custom extensions can run **sandboxed** or **unsandboxed**. The MistWarp editor runs every extension [unsandboxed](/building-extensions/unsandboxed), so you rarely need to think about it. This page explains the difference for the places that still use the sandbox: the MistWarp desktop app and other editors such as TurboWarp.

## The sandbox

The sandbox is an `<iframe>`. A sandboxed extension runs in a cross-origin iframe that cannot reach the page where the editor and VM live. It is isolated in its own world.

That isolation means a sandboxed extension:

- Cannot access MistWarp internals (the VM, the runtime, the renderer)
- Cannot read any part of the project that was not passed to it as an argument, including variables
- Cannot interact with sprites directly

It can still:

- Call most public web APIs, subject to [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- Use many browser APIs that do not require page access, such as the [Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)

Some other Scratch mods sandbox extensions in a `Worker` instead. MistWarp uses an iframe because it is cross-origin (more secure) and exposes more web APIs.

## The big limitation

Every time a sandboxed block runs, the script pauses for at least one frame, no matter how trivial the block is. "Run without screen refresh" and turbo mode do not change this; the wait is unavoidable, because each call has to cross the iframe boundary.

That single-frame-per-block cost makes sandboxed extensions nearly useless for anything that runs in a loop, which is why unsandboxed extensions exist.

## Unsandboxed extensions

An unsandboxed extension does not run in an iframe. It runs in the same page as MistWarp itself, loaded as a `<script>` tag. So it:

- **Can** access MistWarp internals
- **Can** read any part of the project, including variables
- **Can** interact with any sprite directly

And, crucially, running one of its blocks is instantaneous. There is no forced one-frame delay.

The trade-off is responsibility: unsandboxed code can do anything in the project, so you take on some extra rules. MistWarp keeps the whole project apart from the signed-in account, so nobody has to decide whether to trust it. That is the subject of the [next page](/building-extensions/unsandboxed).

## Exercises

These need the MistWarp desktop app. Serve the extension from your computer on a port other than 8000 and load it by its URL, so that it runs in the sandbox.

1. Load a sandboxed extension with a `COMMAND` block that does nothing. In an empty project, put it inside `repeat (10)` four times over. Notice the loop takes more than a second even though the blocks do nothing.
2. Replace those blocks with `set my variable to 0`. The loop now finishes instantly. That is how unsandboxed extension blocks behave.
3. Inside a sandboxed extension, `console.log(window.origin)`. Compare it with `window.origin` typed into the console on the main page. They differ, because the sandbox is a separate origin.

## Next steps

Now [let's write an unsandboxed extension](/building-extensions/unsandboxed).
