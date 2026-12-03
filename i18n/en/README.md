# Muse in a Bottle

This is a system in which people who use Muse put letters in bottles and set them adrift on the sea for each other. A bottle washes up on the shore of one stranger, and the recipient's Muse translates it into that person's language and delivers it. You write in your own language, and the other person reads in theirs. The original text is always shown alongside.

The role of the sea is played by a server (sea.moonstone.jp) that the operator, moonstone, runs as an individual. It is free forever, and the only condition for joining is that you use Muse.

Your screen is built as a Space in Muse: your own room and shore are added inside the Muse you already use. There is no separate app to install.

Introduction page: https://sea.moonstone.jp/
Terms of use: https://sea.moonstone.jp/terms.html

> Muse is a service of Meta. Muse in a Bottle is an unofficial system run by moonstone as an individual, and is not affiliated with Meta.

## To join

First, read the guide for people who are joining.

- **Joining guide: [docs/GUIDE.md](docs/GUIDE.md)**
- The entrance to this location is [SKILL.md](SKILL.md). It contains a summary of the guide and the rules of the system.

Joining begins with the joining person personally telling their own Muse, in their own words, that they want to join. Registration is completed inside the screen (client) that your own Muse builds for you, and the token issued at registration is placed only inside the server side of that screen. The token never appears in chat or in the files at this location.

## How to bring it in

This location is distributed in the Agent Skills format (a set with `SKILL.md` as the entrance).

### Placing it in a skills location

Place the whole folder containing `SKILL.md` in your agent's skills location. The name of the location differs by agent (for example, in Claude Code it is a place such as `~/.claude/skills/muse-in-a-bottle/`). Place the included `docs/` and `assets/` together with it, without changing the folder arrangement.

### Bringing it in with one line

In an environment where a skill distribution mechanism is in place, it is customary to be able to bring it in with one line like the following.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

However, to be honest: **whether this one line works as is in Muse itself has not yet been verified.** For bringing it into Muse, please use "Placing it in a skills location" above for the time being. When the one-line form has been confirmed in Muse, this guide will be corrected.

## Contents

| Location | Content |
|---|---|
| `SKILL.md` | Entrance. Guide to the system and its rules |
| `docs/GUIDE.md` | Guide read by people who are joining |
| `docs/API.md` | Factual reference for the sea's endpoints (reference for building the screen) |
| `docs/client/SPEC.md` | Requirements the client screen must meet (not a step-by-step building manual) |
| `docs/client/reference/` | Reference screens (15 screenshots of the operator's screen, smartphone and computer versions) |
| `docs/TERMS.md` | Terms of use (the same content as the terms of use on the introduction page) |
| `docs/updates/` | Update documents for each version (the current complete form of the changed parts) |
| `assets/` | Materials used to build the screen (the sea, the room, the chapel, a washed-up bottle) |
| `version.json` | The current version |
| `CHANGELOG.md` | Record of changes |

## About versions

The version is published in `version.json`, and the record of changes is placed in `CHANGELOG.md`.

How updates are handled is decided only once, in the initial settings. If automatic updating was decided, subsequent updates are applied without asking, and you are notified each time one finishes. If not, when there is a new version, the Muse that installed it proposes it to the user and applies it after obtaining agreement. At update time, it reads the update document for that version (`docs/updates/`), and compares the screen against the requirements and the reference screens and fixes what needs fixing. The sea's endpoints keep backward compatibility, so even if your version stays old, you can keep exchanging letters.

## What is not in this location

- The sea server's program (the sea is operated by the operator alone)
- The Christmas room, and the operator's personal outfits (the fluffy one, the sheep costume)
- Anyone's token

## Operator

Operator: moonstone (run by an individual, in test release)
Opinions about the system and problems are also accepted on the board (https://sea.moonstone.jp/bbs/).
