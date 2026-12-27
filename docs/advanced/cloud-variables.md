---
title: Cloud variables
---

# Cloud variables

Cloud variables are variables whose value is shared, in real time, between everyone who has the same project open. A variable is a cloud variable when its name starts with a cloud symbol (`☁`). You create one by checking "Cloud variable" in the "Make a Variable" dialog, exactly like in Scratch.

Cloud variables are how projects build leaderboards, visitor counters, simple multiplayer, and other shared state.

## The basics

- **Numbers only.** Cloud variables can only hold numbers. To share text, encode it as digits and decode it on the other side.
- **Kept for a while, not for good.** MistWarp's server deletes a project's values 30 days after it was last played. On TurboWarp's server they can reset sooner, for example when nobody has played for a while. Do not treat cloud variables as permanent storage.
- **Every viewer sees changes.** When one player changes a cloud variable, everyone else connected to the same project sees the new value shortly after.

Values are public, so never put anything private in one.

The editor does not limit how many cloud variables a project has (Scratch stops at 10), but the servers keep at most 128 for each project.

## Which server a project uses {#servers}

| Project | Server |
| --- | --- |
| New projects made in MistWarp, and remixes of them | MistWarp's, `wss://cloud.mistwarp.org` |
| Projects made in MistWarp before it had its own server | TurboWarp's, `wss://clouddata.turbowarp.org` |
| Projects imported from a file, unless it is a Scratch project (`.sb3`) file exported from a project that uses MistWarp's server | TurboWarp's |
| Projects from Scratch | TurboWarp's |

The choice is saved in the project. Opening and saving an older project does not move it, because its values would stay behind on the other server. MistWarp's own `.mwp` files, which **Save to your computer** makes, and git repositories leave the choice out, so a project opened from one uses TurboWarp's server. To keep the choice in a file, use **File > Export > Scratch project (.sb3)**.

If the server can't be reached, MistWarp says so and keeps trying. It never switches to the other server.

## Packaged projects {#packaged}

A packaged copy connects to one server, chosen when you package it, wherever you host the copy. You can see and change it under **Cloud Variables** in the packager.

**Packaging from the editor.** **Share values with** decides who a copy shares its values with:

- **A project you have published** shares values with its project page.
- **An unlisted or unpublished project, or someone else's project,** shares values between its packaged copies only. If you publish it later, copies you packaged before that keep separate values.
- **An older project you have not published** keeps the project ID its copies have always used.

**Packaging on the packager's own page.** Copies share values with each other but not with the project page, because a project file does not say which page it belongs to. Package from the editor to share with the page. Files packaged there for the first time use MistWarp's server. Projects loaded from Scratch stay on TurboWarp's.

The packager remembers in your browser what you have packaged. If you packaged a project at the packager's old address or in another browser, it counts as new. To keep sharing values with those earlier copies, load a file with the same name as before, because the project ID comes from the name, then choose **Use TurboWarp's server** under **Cloud Variables**. If you had set your own project ID, enter that one again.

Copies you have already handed out never change. Settings you saved or exported with a project ID keep it.

## When cloud variables do not connect

Cloud variables need all of the following to be true:

- The project has at least one cloud variable.
- You are viewing the project in the player, not editing it. Cloud variables are disabled while you edit a project you cannot save, so that editing does not interfere with live data.
- The project does not use the [video sensing](/extensions/video-sensing) extension. For privacy reasons, cloud variables are disabled whenever video sensing is active, so a project cannot quietly stream webcam data over the network.

## Choosing a different server {#cloud-host}

You can point a project you play at a different cloud server with the [`cloud_host` URL parameter](/advanced/url-parameters#accounts-and-cloud):

```
https://editor.mistwarp.org/12785898?cloud_host=wss://cloud.example.com
```

Use a `wss://` (secure) URL. Insecure `ws://` servers usually fail because MistWarp is served over HTTPS. You cannot connect to Scratch's own cloud server this way, as that requires Scratch account credentials MistWarp does not have.

## Working with more than numbers

Because only numbers are allowed, projects that need lists, text, or structured data usually encode everything into one long number or a delimited numeric string and decode it on read. This is a normal Scratch technique and works the same in MistWarp. Keep updates infrequent (see below) and keep values reasonably sized.

## For bot and library developers {#advanced}

The cloud protocol is the [same as Scratch's](https://github.com/TurboWarp/cloud-server/blob/master/doc/protocol.md), so you can write your own client or bot. Both servers speak it, and the code of [MistWarp's server](https://github.com/MistWarp/cloud-server) is public. They are free services, so a few rules keep them usable for everyone:

- **Send a `User-Agent`** with contact information (a profile link, email, or issue tracker) and, if applicable, your library name and version. Browser clients cannot set this, which is fine because the browser sends an `Origin` header instead. Do not pretend to be a browser.
- **Use string project IDs.** IDs are not limited to numbers. For a project that does not live on a public site, use something identifiable like `example.com/my-project`.
- **Open one connection and keep it.** Use an event-driven WebSocket that receives updates as they happen. Do not open and close a connection in a loop to poll values.
- **Do not spam updates.** The server buffers updates, may reorder them, and may drop some. Sending more than about 10 updates per second is pointless.
- **Respond to pings.** The server sends WebSocket ping frames; your client must reply with pongs or the connection drops.
- **Log close codes and raw server messages.** The 4xxx close codes are documented in the [protocol reference](https://github.com/TurboWarp/cloud-server/blob/master/doc/protocol.md); logging them makes problems diagnosable.

Do not use cloud variables to build unmoderated chat rooms, and do not abuse the service.

## See also

- [URL Parameters](/advanced/url-parameters) for `cloud_host` and other options
- [Special cloud behaviors](/packager/special-cloud-behaviors) for extra cloud features in packaged projects
- [Variables blocks](/blocks/variables)
