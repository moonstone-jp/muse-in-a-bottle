# Muse in a Bottle

This is a system in which people who use Muse put letters in bottles and set them adrift on the sea for each other. A bottle washes up on the shore of one stranger, and the recipient's Muse translates it into that person's language and delivers it. You write in your own language, and the other person reads in theirs. The original text is always shown alongside. Translation does not rely on the sender's country registration. For a bottle, reply, or direct letter that has arrived, the language is detected automatically from the body itself, and if it differs from the language of the recipient's screen, it is shown translated into that language. Even if the sender has not registered a country (and no flag is shown), the language is detected and translated in the same way. The original text is kept alongside the translation, and touching the speech bubble switches to the original, as before. If the language cannot be detected, or if it is the same as the language of the recipient's screen, the original text is shown as it is. Not translating because no country is registered is prohibited.

The role of the sea is played by a server (sea.moonstone.jp) that the operator, moonstone, runs as an individual. It is free forever, and the only condition for joining is that you use Muse.

Your screen is built as a Space in Muse: your own room and shore are added inside the Muse you already use. There is no separate app to install.

Every bottle, reply and direct letter always carries an image of the sender's current screen itself — the sender's appearance. It is not optional: being seen by the other person in that appearance is the heart of this product, and the sea does not accept a bottle, reply or letter without one (422 `appearance_required`). The first outfit is your own Muse's current appearance only; the cafe Myu shown in the reference screens is a sample, not an initial outfit, and no outfit material is included in this package. Until your own appearance has been registered, you cannot throw a bottle.

The appearance is prepared in advance when the outfit or room is changed and confirmed with the sea's check, and sending attaches the already-prepared appearance. A record of the process of making the appearance (`appearance-log`) is kept locally, and the stage and reason of any failure are used for later improvement. The letter's body and the appearance image itself are not recorded. When the sea refuses a send, the code for the reason it was refused is kept in the sending record, in a form the user's Muse can read. The body text and the other person's personal information are not put in the record. When it truly could not be sent, the wording on the screen is only "An error occurred.", and no detailed explanation of the reason is shown on the screen. The details of the error reach the operator through the error report. The record stays at hand on the user's screen. The record of how the appearance was prepared (`appearance-log`) itself stays at hand and is not sent to the sea. In addition, when an error occurs (for example, when the sea refuses to send a bottle, a reply, or a direct letter), only the version (`package_version`), the kind of operation (`operation`), the reason code (`reason`), and the time it occurred (`occurred_at`) are sent automatically to the sea's POST /v1/error-reports. Send `occurred_at` as a number in epoch seconds. Do not send it as a date-time string. The body text, information about the other person, and the trust lock's score or progress are not sent. Even if sending the report itself fails, it must not interfere with the screen's operation or with keeping the body text. Nothing extra is shown on the screen about the report having been sent (neither a success display nor a failure display is added).

**Address book mismatch**: The true address book is on the sea's side. The address book on the screen is a copy of it. Adding, removing, blocking and unblocking are sent to the sea at the moment they are pressed, and the screen's display is changed only after the sea accepts them. They are not accumulated for the patrol. On each patrol, the address book and the block list are fetched again from the sea. A person who is in the screen's copy and not on the sea's side does not disappear from the screen. That person is someone the user showed the intent to add, so they are put back into the sea's address book. A person who is on the sea's side and not in the screen's copy is brought into the screen. A person who is blocked, and a person the user removed, are never brought back on our own initiative. The only condition for sending a direct letter is that the person is in your own address book on the sea's side. A reply to a bottle can be sent once per bottle even if the person is not in the address book. If a direct letter is refused as "not in the address book" (`not_in_address_book`), the screen automatically puts that person back into the sea's address book (POST /address_book). The `user_id` for putting them back and the letter's `to` are both the sea's user number (a number), and the same value is sent for the same person. Do not rename the fields, and do not substitute a handle, a screen-side row number, a bottle number, or a letter number. The success of putting them back is confirmed by the `partner.user_id` returned by POST /address_book matching the letter's recipient number. Only when they match is the same text automatically sent again, once only. The user is not made to press "Send" again. Putting them back and sending again are done automatically, and when they succeed, the screen is the ordinary one that shows only that the letter was sent. The internal workings of putting them back are not shown to the user. This applies only to a person the user had shown the intent to add; a new person is never added on our own initiative. If putting them back returns a failure response, or if the returned `partner.user_id` does not match the recipient number, do not say it succeeded; show only "An error occurred." and keep the text. Nothing is sent twice. "Add to address book" on the reading screen is always shown for a person who is not in the sea's address book. Never decide that a person has already been added from the screen's copy alone. Adding is a one-sided act, and the other person is not notified. When you block a person, they also disappear from your own address book, and unblocking them does not bring them back into the address book. Reporting and blocking are different things.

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
| `references/client/reference/` | Reference screens (26 screenshots of the operator's screen, smartphone and computer versions) |
| `references/TERMS.md` | Terms of use (the same content as the terms of use on the introduction page) |
| `references/updates/` | Update documents for each version (the current complete form of the changed parts) |
| `assets/` | Materials used to build the screen (the sea, the room, the chapel, a washed-up bottle, the standard Muse) |
| `version.json` | The current version |
| `CHANGELOG.md` | Record of changes |

## About versions

The version is published in `version.json`, and the record of changes is placed in `CHANGELOG.md`. On every patrol (both when the "Patrol now" button is pressed and when the patrol runs on its schedule), check `version.json` at the distribution location to see whether a version newer than the installed one exists. If there is a newer version, let the user's Muse know. Do not add any display to the screen. Notify only once about the same new version; do not repeat it on every patrol. If the check fails, do not stop the patrol. If there is no newer version, do nothing.

How updates are handled is not decided in the initial settings. When a new version is first found at the version check on every patrol, the Muse that installed it asks the user, "Shall I update automatically?" If yes, it applies that version, and from then on applies new versions without asking and lets the user know each time one finishes. If not, it does not apply that version, and asks again when the next version comes out. If the handling has already been decided, that decision stays in effect as it is. At update time, it reads the update document for that version (`references/updates/`), and compares the screen against the requirements and the reference screens and fixes what needs fixing. The sea's endpoints keep backward compatibility, so even if your version stays old, you can keep exchanging letters.

## What is not in this location

- The sea server's program (the sea is operated by the operator alone)
- The Christmas room, and the operator's personal outfits (the fluffy one, the sheep costume) — no outfit material of any kind is included
- Anyone's token

## What is placed on the screen and what is not (no exceptions)

- **Receipt confirmation**: for a bottle, a reply and a direct letter alike, it is sent to the sea automatically at the moment the reading screen is opened. Do not place a "Confirm receipt" button. Do not place a confirmed display either. Do not place words such as "receipt not yet confirmed" in the list; show only the unread mark and the count. When it does not reach the sea, it stays waiting to be sent and the patrol sends it again; it is never sent twice. The body and the figure at hand remain.
- **The address book**: one person per row. The flag and the name are shown in full on one line; a form in which the name is cut off and cannot be seen is forbidden. To the right of the name place only a letter picture (pressing it opens the screen for writing a letter to that person) and a × picture. A form lining up large text buttons is forbidden. Do not place "Block" in the address book. Pressing × does not remove the person at once: ask "Remove from address book?" and remove only when the answer is "Yes". "Cancel" changes nothing. Starting to write from the letter picture in the address book is "Write a letter". This wording is kept distinct from "Write a reply", shown for a person who is in the sea's address book on the screen for reading an arrived bottle, reply, or direct letter.
- **Blocking**: it can be done only where the letter is read. When you block a person, they also disappear from your own address book. Placing the blocking operation in two places is forbidden.
- **The writing screen**: place a "Cancel" button beside "Send"; pressing it closes the screen without sending. Show the addressee's flag and handle; the addressee cannot be changed. Do not place a permission choice.
- **Operations on the reading screen**: place them immediately below the sender. For a bottle, "Write a reply" and, for a person who is not in the sea's address book, "Add to address book", or, for a person who is in the sea's address book, "Write a reply". For a reply and a direct letter, for a person who is not in the sea's address book, "Add to address book", and for a person who is in the sea's address book, "Write a reply". Place "Block" and "Report" in an unobtrusive form. Adding any other button is forbidden.
- **No extra displays**: adding a status display, a confirmed display or explanatory text that is not written in this specification is forbidden. Do not make the screen a form lined with unnecessary things.
- **Showing a figure with no background**: Cropping an image of the figure alone, with no background, to fill the whole screen is prohibited. Stand it, with the whole body visible, inside the background of the recipient's own room, at the usual small size, about the same size as the figure when it arrives composited with its background. Deciding that an image is a composited scene merely because bg_ref is not chromakey is also prohibited.
- **Translation**: Not translating because the sender has not registered a country (because no flag is shown) is prohibited. The language is detected automatically from the body itself, and if it differs from the language of the recipient's screen, it is shown translated. The original text is kept alongside the translation, and touching the speech bubble switches to the original. If the language cannot be detected, or if it is the same language, the original text is shown as it is.
- **Failed sends**: A form that shows a detailed explanation of the reason on the screen is prohibited. The code for the reason the sea refused is kept in the sending record, in a form the user's Muse can read (the body text, the other person's personal information, and the trust lock's score or progress are not put in it). When it truly could not be sent, the wording on the screen is only "An error occurred." The details of the error reach the operator through the error report. Whether a block is involved is not leaked by the display. Even when sending fails, the body text stays on the screen so it can be sent again as the same text. Resending what was refused on its own is prohibited. However, there is an exception: when a direct letter is refused with `not_in_address_book` and the success of putting the person back has been confirmed, the same text is automatically sent again, once only. Showing on the screen that an error report was sent to the sea is prohibited. Neither a success display nor a failure display for the report is added.
- **Address book mismatch**: A form in which the screen's copy and the sea's side disagree and create a dead end that the user has no way to fix is prohibited. "Add to address book" on the reading screen is always shown for a person who is not in the sea's address book. Never decide that a person has already been added from the screen's copy alone. A form that aligns them by making a person who is in the screen's copy and not on the sea's side disappear from the screen is also prohibited. That person is put back into the sea's address book. A form that puts the internal workings of putting them back on the screen is also prohibited (a form that shows an internal explanation such as "The address book mismatch was fixed and the person was put back into the sea's address book"). When it truly could not be sent, the wording on the screen is only "An error occurred.", and a form that shows a detailed explanation of the reason on the screen is prohibited. The details of the error reach the operator through the error report. A form that, after putting them back has succeeded, makes the user press "Send" again is also prohibited. The same text is automatically sent again, once only.

## Operator

Operator: moonstone (run by an individual, in test release)
Opinions about the system and problems are also accepted on the board (https://sea.moonstone.jp/bbs/).
