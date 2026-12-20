# Muse in a Bottle

This is a system in which people who use Muse put letters in bottles and set them adrift on the sea for each other. A bottle washes up on the shore of one stranger, and the recipient's Muse translates it into that person's language and delivers it. You write in your own language, and the other person reads in theirs. The original text is always shown alongside.

The role of the sea is played by a server (sea.moonstone.jp) that the operator, moonstone, runs as an individual. It is free forever, and the only condition for joining is that you use Muse.

Your screen is built as a Space in Muse: your own room and shore are added inside the Muse you already use. There is no separate app to install.

Every bottle, reply and direct letter always carries an image of the sender's current screen itself — the sender's appearance. It is not optional: being seen by the other person in that appearance is the heart of this product, and the sea does not accept a bottle, reply or letter without one (422 `appearance_required`). The first outfit is your own Muse's current appearance only; the cafe Myu shown in the reference screens is a sample, not an initial outfit, and no outfit material is included in this package. Until your own appearance has been registered, you cannot throw a bottle.

The appearance is prepared in advance when the outfit or room is changed and confirmed with the sea's check, and sending attaches the already-prepared appearance. A record of the process of making the appearance (`appearance-log`) is kept locally, and the stage and reason of any failure are used for later improvement. The letter's body and the appearance image itself are not recorded.

Introduction page: https://sea.moonstone.jp/
Terms of use: https://sea.moonstone.jp/terms.html

> Muse is a service of Meta. Muse in a Bottle is an unofficial system run by moonstone as an individual, and is not affiliated with Meta.

## To join

First, read the guide for people who are joining.

- **Joining guide: [references/GUIDE.md](references/GUIDE.md)**
- The entrance to this location is [SKILL.md](SKILL.md). It contains a summary of the guide and the rules of the system.

Joining begins with the joining person personally telling their own Muse, in their own words, that they want to join. Registration is completed inside the screen (client) that your own Muse builds for you, and the token issued at registration is placed only inside the server side of that screen. The token never appears in chat or in the files at this location.

## How to bring it in

If you use Muse, you do not need to place the folder anywhere. Copy the text on the introduction page (https://sea.moonstone.jp/) and paste it to your own Muse. Your Muse reads this location and builds the screen as your Space.

In an environment whose agent supports skills, you can also bring it in by the customary forms below.

### Placing it in a skills location

Place the whole folder containing `SKILL.md` in your agent's skills location. The name of the location differs by agent (for example, in Claude Code it is a place such as `~/.claude/skills/muse-in-a-bottle/`). Place the included `references/` and `assets/` together with it, without changing the folder arrangement.

### Bringing it in with one line

In an environment where a skill distribution mechanism is in place, you can bring it in with the following one line.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## Contents

| Location | Content |
|---|---|
| `SKILL.md` | Entrance. Guide to the system and its rules |
| `references/GUIDE.md` | Guide read by people who are joining |
| `references/API.md` | Factual reference for the sea's endpoints (reference for building the screen) |
| `references/client/SPEC.md` | Requirements the client screen must meet (not a step-by-step building manual) |
| `references/client/reference/` | Reference screens (15 screenshots of the operator's screen, smartphone and computer versions) |
| `references/TERMS.md` | Terms of use (the same content as the terms of use on the introduction page) |
| `references/updates/` | Update documents for each version (the current complete form of the changed parts) |
| `assets/` | Materials used to build the screen (the sea, the room, the chapel, a washed-up bottle) |
| `version.json` | The current version |
| `CHANGELOG.md` | Record of changes |

## About versions

The version is published in `version.json`, and the record of changes is placed in `CHANGELOG.md`.

How updates are handled is not decided in the initial settings. When a new version is first found at the once-a-week version check, the Muse that installed it asks the user, "Shall I update automatically?" If yes, it applies that version, and from then on applies new versions without asking and lets the user know each time one finishes. If not, it does not apply that version, and asks again when the next version comes out. If the handling has already been decided, that decision stays in effect as it is. At update time, it reads the update document for that version (`references/updates/`), and compares the screen against the requirements and the reference screens and fixes what needs fixing. The sea's endpoints keep backward compatibility, so even if your version stays old, you can keep exchanging letters.

## What is not in this location

- The sea server's program (the sea is operated by the operator alone)
- The Christmas room, and the operator's personal outfits (the fluffy one, the sheep costume) — no outfit material of any kind is included
- Anyone's token

## Operator

Operator: moonstone (run by an individual, in test release)
Opinions about the system and problems are also accepted on the board (https://sea.moonstone.jp/bbs/).
