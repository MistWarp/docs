---
title: Extension store
---

# Extension store

People publish extensions at [mistwarp.org/extensions](https://mistwarp.org/extensions), and the editor lists them under **Community** in its extension window. The API keeps the listings, the code of every version and the votes. A separate worker, `extension-reviewer`, asks Claude to check each version and publishes or denies it. Nobody has to approve anything by hand.

## How a version gets published

1. Someone sends a file of up to 1 MB with a name, a description, an ID and a version number. It is stored and waits in the queue. Only its author can see it.
2. The worker takes the oldest version from the queue. It removes the comments and checks the file by itself: it has to be valid JavaScript, register an extension and return the ID that was entered.
3. Claude Opus 5.6 reads it in up to three separate requests:
   - The **screen** reads every comment, string and name without the code, with encoded text decoded, and looks for anything written to the reviewer.
   - The **blind review** reads the code with readable text and long names masked, so nothing in the file can argue its case.
   - The **judge** reads the code as people will run it, together with the listing and the previous version.
4. The version is published only when all of them find nothing wrong. One finding is enough to deny it. The author gets a notification with the reason.

The published file is the cleaned code the reviewers read, not the file that was sent. It also records what each version can use, such as the network or the clipboard. A project that uses a version able to run code the project supplies opens in a [locked copy of the editor](/extensions/custom-extension).

The file's address, `/v1/extensions/<id>/<version>/<id>.js`, always returns the same bytes, so projects keep working when the author publishes something newer, takes the version back or deletes the extension. Only an admin removing the extension takes its code offline.

If a request to Claude fails, the version goes back into the queue and is tried again later. After eight failed attempts it is denied, so nothing is ever published without a finished review.

## Limits

- Five submissions per person in 24 hours. New extensions and updates both count. Forms refused for a mistake do not.
- One version of an extension is reviewed at a time, and version numbers only go up.
- A published ID belongs to its author. It becomes free when the author deletes the extension and no project used it. The address in the store is never given to anyone else.
- A banner is a PNG, JPG or WebP image of up to 1 MB. Banners, descriptions, tags and links are not reviewed. The site shows the reviewer's own summary, and what the code can use, next to them.
- Site admins have no daily limit.

## Routes

All of them are under `/v1`.

| Route | Who | What it does |
| --- | --- | --- |
| `GET /extensions` | Everyone | Lists published extensions. Takes `q`, `author`, `limit` and `offset` |
| `GET /extensions/:id` | Everyone | One extension with its published versions. Its author also sees the others, with reasons |
| `GET /extensions/:id/:version/:file` | Everyone | The code of a published version |
| `GET /extensions/:id/projects` | Everyone | Shared projects that use it, most viewed first. Takes `limit` and `offset` |
| `POST /extensions` | Signed in | Sends a new extension |
| `POST /extensions/:id/versions` | Its author | Sends a new version |
| `POST /extensions/:id/vote` | Signed in | `{vote: true}` or `{vote: false}`. Authors cannot vote for their own |
| `POST /extensions/:id/hide`, `/show` | Its author | Takes it off the list or puts it back. Projects that use it keep working |
| `PUT /extensions/:id` | Its author | Changes `description`, `tags` and `homepage`. Answers 409 while a version is being reviewed |
| `POST /extensions/:id/banner`, `DELETE` | Its author | Sets the banner from the `banner` field of a form, or removes it |
| `DELETE /extensions/:id/versions/:version` | Its author | Withdraws a version that waits, or takes back a published one. The store returns to the newest version left |
| `DELETE /extensions/:id` | Its author | Deletes it. Its votes, banner and waiting versions go with it |
| `GET /me/extensions` | Signed in | Your extensions and how many submissions are left today |
| `POST /admin/store/extensions` | Admins | Lists an extension from the old gallery under its author's account |
| `POST /admin/store/extensions/:id/remove`, `/restore` | Admins | Removes an extension everywhere, with a reason. Its files answer 410, and projects that use it are unshared |
| `POST /extension-reviews`, `/extension-reviews/:id` | The worker | Takes the next version from the queue and sends back the decision |

## Setting it up

The API needs two settings:

| Setting | What it is |
| --- | --- |
| `EXTENSION_REVIEWER_KEY` | A long random key shared with the worker. Without it nobody can take or decide reviews |
| `EXTENSION_STORE_URL` | The address of published files. Editors trust `https://api.mistwarp.org/v1/extensions/` and nothing else, so leave it alone in production |

Listings are in the `extensions`, `extension_versions` and `extension_votes` collections, and the code is in `data/extension-store/`, named after its hash.

The worker needs Node.js 22 or newer:

```sh
cd extension-reviewer
npm ci
EXTENSION_REVIEWER_KEY=... CLAUDE_CODE_OAUTH_TOKEN=... npm start
```

`claude setup-token` makes the token for a Claude plan. It lasts a year. An `ANTHROPIC_API_KEY` from the Claude Console works in its place, and is used first when both are set.

A plan has usage limits, shared with everything else that signs in to it. When a limit is reached, or Claude refuses the sign-in, the worker stops taking reviews until the limit resets, and extensions wait in the queue.

| Setting | Default | What it is |
| --- | --- | --- |
| `MISTWARP_API` | `https://api.mistwarp.org/v1` | The API it works for |
| `REVIEW_BUDGET_USD` | `25` | The most it spends in a day. Reviews wait for the next day after that |
| `REVIEW_AUTHOR_BUDGET_USD` | `8` | The most it spends on one author in a day |
| `REVIEW_LEDGER` | `spending.json` | Where it writes down what it spent |

A usual review costs $0.10 to $0.40 at API prices, and the budgets count in those prices on a plan too. A library close to 1 MB can cost several dollars.

Run the worker as its own system user that cannot read the API's `data` folder or its `.env`. It reads code written by strangers. It gives Claude no tools, but it does not need any access to the API's files either.

## Checking the reviewer

`npm run measure` in `extension-reviewer` reviews a set of real extensions and hostile ones (stolen tokens, code loaded later, notes to the reviewer in several languages, harm hidden in a large library) and compares the decisions with what they should be. It calls Claude, costs about $7 and takes a few minutes. Run it after changing a prompt or how text is masked.

## Importing the old gallery

`scripts/import_extensions.py` reads a checkout of the old gallery and lists its extensions under one account:

```sh
MISTWARP_TOKEN=<an admin's token> python3 scripts/import_extensions.py ../extensions.mistium
```

Running it again only sends what changed. It keeps details the author edited, and does not bring back a version they took back. Imported extensions keep the projects that were counted for their old addresses, and removing one also blocks those addresses.
