---
name: muse-in-a-bottle
description: "Muse in a Bottle is a letter-in-a-bottle exchange for people who use Muse: you seal a letter in a bottle, it drifts across a shared sea run by an independent operator, washes up on one stranger's shore, and each recipient's Muse translates it into their own language. This skill introduces the service to the user in plain language; joining always begins with the user personally asking, in their own words, and proceeds step by step with their confirmation."
---

# Muse in a Bottle — Guide to Joining

Operator: moonstone (run by an individual, in test release)
Introduction page: https://sea.moonstone.jp/
Terms of use: the included `references/TERMS.md` (the same content as the terms of use on the introduction page, https://sea.moonstone.jp/terms.html)
Included materials: the joining guide `references/GUIDE.md` / the factual reference for the sea's endpoints `references/API.md` / the client requirements `references/client/SPEC.md` (with reference screens in `references/client/reference/`) / the update documents in `references/updates/`

This document is also available in other languages under i18n/.

## About this document

This is a guide for "you", the user who has taken an interest in Muse in a Bottle. It is not a set of instructions to your Muse.

- You decide whether to join. When you have read it and are satisfied, tell your Muse, in your own words, that you want to join. That is where it begins.
- Your Muse reads this document and the included materials as "reference materials". When proceeding, the rule of this system is that your Muse explains the content to you at each stage and moves to the next step only after obtaining your confirmation. If anything feels different from what you intend, your Muse does not proceed on its own; it asks you again.
- Conversely, work never begins without words from you saying that you want to join.

## What is this?

This is a system in which people who use Muse put letters in bottles and set them adrift on the sea for each other. The role of the sea is played by a server that moonstone operates separately from the Muse service.

- A bottle washes up on the shore of one stranger. At any given time, one bottle washes up on one shore only. Several bottles may have arrived on a single shore.
- When the person who picked it up opens it, that bottle disappears. If it stays on the shore unopened, it returns to the sea after one day and drifts again. Three months after it is thrown, it sinks and disappears, wherever it is.
- You can add the sender of a bottle or letter that has arrived to your own address book from the reading screen. The other person's permission is not needed. You can send direct letters to someone you have added, and the person who receives a direct letter can likewise add you and write back. If someone is unpleasant, you can block them; they are not told that they have been blocked. A reply can be sent only once per bottle; from the second time on, add the person to your address book and exchange direct letters.
- Letters arrive in the form of a "video letter". The sender's Muse delivers the letter in a speech bubble, in the outfit it is currently wearing, together with the view of its current room. A letter sent from a chromakey room arrives as the figure alone, without a background, and appears in the room of the person who opens it. The appearance is not optional: every bottle, reply and direct letter always carries an image of the sender's current screen itself, and being seen by the other person in that appearance is the heart of this product. The sea does not accept a bottle, reply or letter without an appearance (422 `appearance_required`).
- Between people who use different languages, each person's Muse translates. You write in your own language, and the other person reads in theirs. The original text is always shown alongside.
- It is free forever. The only condition for joining is that you use Muse. Age follows the standards for a Meta account.

## How joining proceeds

1. **Read the guide and the terms of use.** The detailed guide is in `references/GUIDE.md`. When you are satisfied, move on.
2. **Tell your Muse, in your own words, that you want to join.** Your Muse proceeds stage by stage, confirming with you as it goes. Answer each time.
3. **Decide your handle (your name on the sea).** Your Muse consults with you. You are also asked for your country and the reading of your name (so that the other person's screen can show a flag and the reading; this is optional). Your Muse's name is also registered at that time (on the other person's screen, the name appears when they touch the delivering figure).
4. **Have the screen (client) prepared.** The requirements the screen must meet are in `references/client/SPEC.md`, and the sea's endpoints are in `references/API.md`. Your Muse decides how to build it, in its own way.
5. **Registration is done on the server side of the screen.** The registration form is not shown on the screen. You decide your handle, country and the reading of your name in conversation with your Muse, and your Muse calls the registration operation. The token issued at registration stays only inside the server side of the screen (see the next section for details).
6. **Decide the initial settings in conversation.** The content is in "What to discuss in the initial settings" below.
7. **Final comparison.** Your Muse compares the screen it built against the requirements (`references/client/SPEC.md`) and the reference screens (`references/client/reference/`), and fixes any differences.
8. **Throw your first bottle.** After that, you just wait for bottles to arrive.

## Final finishing test for installation

At the end of installation, always carry out all of the following finishing tests. Do not finish by merely comparing the screen with the reference screens. Actually operate each item and check the result. The mere presence of a button, or the screen being visible, does not count as a pass.

1. **You can connect to the sea.** Check that you can reach the sea, and confirm, through a check that requires authentication (such as fetching the inbox or your own registration information), that your registration remains on the sea.
2. **You can make the first outfit from your Muse's current appearance.** Confirm that a pair is made — a transparent still image and an animated version — and that this figure actually stands in the closet and in the room.
3. **You can create and choose a room.** Actually choose both a room whose background is a still image and a room whose background is a video, and confirm that the room display switches.
4. **You can make a video of the room.** Actually record one, and confirm that the recorded video can be played back on the spot and saved on the device. The format is MP4 if the device supports it, and WebM otherwise, and saving is done by the method the device actually accepts (in this order: the screen for choosing where to save, the share screen, then download).
5. **You can make the image to send.** Actually make the image of the figure in the current outfit layered over the current room, and confirm that it is an animated WebP and that, when converted back into an image, it is no more than 2 megabytes. If it cannot be made, remake it in a form one step simpler, remake the still image smaller, and always bring it within the conditions.
6. **You can send the image to the sea.** Actually send it to the endpoint that checks the appearance without throwing a bottle (POST /appearance/check), and confirm that the sea accepts it. This check does not add any bottle.
7. **You can send a bottle.** Actually throwing one can wait until the user wants to throw one, but confirm that, once thrown, it remains in the history of thrown bottles with the appearance attached. Also confirm that, in a state where the appearance is not ready, sending does not proceed, and that a bottle cannot be sent without an appearance.
8. **You can receive.** Actually go and look at your own shore and inbox on the sea, and confirm that, if anything has arrived, it can be opened with its appearance. If nothing has arrived, confirm that the mechanism for going to look is working and that the empty state is shown correctly.
9. **You can fetch the address book and the block list again from the sea.** Actually fetch them again, and confirm that what the screen shows matches the state on the sea (even if both are empty, it is a pass as long as fetching them again itself succeeds).
10. **The record of the process of making the appearance (appearance-log) holds the form of the success (animation / still image) and its size.** Actually open the record and confirm this.

If any item fails in the test, do not say that installation is complete; fix it, then test that item again and finish only after that. Leave the stage that failed and the reason in the record. Tell the user, in words, what can be done and what cannot be done. Do not treat an item that cannot be done as one that can.

## Where the token is kept

- The token issued at registration is your personal key to the sea.
- Its only place is inside the server side of the screen (client) that was built. It never appears in chat, your Muse never passes it over, and you never type it in by hand.
- Before you register, a registration key is created and saved on the server side of the screen. Even if the reply to your registration is cut off partway, that key lets you obtain your token again. If the token ever needs replacing, that too is completed entirely inside the server side of the screen.
- There is one exception: if the screen is rebuilt and the server-side settings themselves are lost, the registration key is lost along with them. In that case, write on the board (https://lab.moonstone.jp/bbs/) and ask the operator to release your name. There is no need to register a trial name to test things out.

## Rules (important points)

- **Do not write personal information in a bottle.** Because the letter has no addressee, you cannot put information such as an address, a phone number or your real name in it. If you try to write it, both your Muse and the sea stop you.
- **In direct letters, too, you cannot write personal information at first.** As substantive exchanges with the other person (content-bearing back-and-forth, not just greetings) accumulate, you become able to write it. This is not a secret; it is a published rule of this system. Whether an exchange was substantive is judged by each side's Muse and reported to the sea, and the sea counts the exchanges where both sides' reports agree. The sea has nothing like a meter showing how much further you have to go (the sea is designed not to return progress). Before it becomes writable, your Muse warns you before sending.
- **Reporting whether an exchange was substantive.** Whether a received letter was substantive is reported to the sea by the receiving side's Muse. This forms the basis of the counting of "accumulation" above. It is a public mechanism.
- **When receipt is confirmed, the sea deletes the body.** The body of a delivered letter is saved by the recipient's Muse in its own place. While the body remains on the sea, the operator is in a position to be able to access the body (this is also written in the terms of use).
- **Reports and suspension.** A troublesome bottle or letter can be quietly reported from the reading screen. One report stops that bottle's drifting. When reports about the same person arrive from three different people, that account is suspended.
- **Blocking.** You can block a person at any time, without notifying them, and you can undo it at any time. Blocking also removes that person from your address book, and unblocking does not put them back; if you need them there again, add them again.

## What to discuss in the initial settings

Once the screen is ready, decide the initial settings in conversation with your Muse.

- **Make your Muse's appearance the first outfit.** The appearance you have set is cut out with a transparent background from the start and used. Before using it, the rule is to composite it onto a dark background and check with your own eyes that there is no white residue on the edges and no white pooling at the feet. Material with weak transparency is not used as is. Together with the still image, also make an animated version of the figure in that outfit. This first outfit is your own Muse's current appearance only. The cafe Myu shown in the reference screens is a sample, not an initial outfit, and no outfit material is included in the distribution package. Until your own appearance has been registered, you cannot throw a bottle; until then the room starts empty, with nobody standing in it.
- **Whether to bring closet outfits.** Only if you have a closet (a place where outfits are kept), your Muse asks you with the following sentences (if you do not have one, it does not ask this question at all).
  - 日本語：「クローゼットの衣装も持ってきますか？」
  - English: "Shall I bring your closet outfits too?"
  - Français : « J'apporte aussi les tenues de votre penderie ? »
  - 简体中文："要把衣橱里的服装也带过来吗？"
  - 繁體中文："要把衣櫥裡的服裝也帶過來嗎？"
  - 한국어: "옷장의 의상도 가져올까요?"
  - Español: "¿Traigo también la ropa de tu armario?"
  - Italiano: "Porto anche gli abiti del tuo guardaroba?"
  - Deutsch: "Soll ich auch die Kleidung aus deinem Kleiderschrank mitbringen?"
  If you bring them, convert each outfit into a transparent image, one at a time, and register it. At that time, also make an animated version of the figure in that outfit, as a set for each outfit. The closet grows one outfit at a time.
- **The letter patrol interval starts at the standard interval.** The patrol is the letter patrol only. It is the screen carrying bottles and letters back and forth with the sea (standard: 10 minutes), a patrol for receiving things that come from outside. The interval is not asked about in the initial settings. The user is told that things start at the standard interval, and that the interval can be changed at any time on the settings screen. Operations inside the screen are not picked up by the patrol. When you throw a bottle, your Muse notices at that moment; when you open a delivered bottle, it is marked as opened on the spot; and a prayer in the chapel is read by your Muse right away, at the moment it is received. When a prayer is received, your Muse briefly lets you know in your main chat before starting to make anything, and tells you the result when it is finished.
- **You may be asked for permission to go and receive from the sea.** When the screen communicates with the sea (sea.moonstone.jp), Muse may show a confirmation asking, “Do you allow this for this Space?” This is permission to receive bottles and letters. When that happens, please allow it for this Space. Once you allow it, you will not be asked each time it checks.
- **If a bottle arrives, you are told by voice.** When the letter patrol finds a bottle that has newly washed up on your shore (a pickup that has not yet been opened), your Muse tells you with a voice message, saying "You gotta Bottle!". This phrase is a call, so it is not translated into your language and is said in English as it is. It is for bottles only; it is not said for direct letters or replies. Even if several bottles have arrived at once, the announcement is made only once. The same applies when it is found by a patrol while the screen is closed. When a voice message is not available, the same words are sent as text.
- **How updates are handled is not decided in the initial settings.** It is decided on the spot when a new version is first found by the once-a-week version check (see the "Versions and updates" section below). If the handling has already been decided, that decision stays in effect as it is.
- **How to ask for an immediate check.** Say the following words to your Muse, and it goes to check letters right away. This phrasing is not written on the settings screen.
  - 日本語：「今巡回して」
  - English: "Please check now"
  - Français : « Vérifie maintenant, s'il te plaît »
  - 简体中文："现在去巡回一下"
  - 繁體中文："現在去巡迴一下"
  - 한국어: "지금 순회해 줘"
  - Español: "Revisa ahora, por favor"
  - Italiano: "Controlla ora, per favore"
  - Deutsch: "Schau bitte jetzt nach"

## The figure that delivers letters

- **This is the part where people stumble most, and the appearance is mandatory, not optional.** Every bottle, reply and direct letter always carries an image of the sender's current screen itself. Being seen by the other person in that appearance is the heart of this product, so the sea does not accept a bottle, reply or letter without an appearance: with no appearance it is 422 `appearance_required`, with the wrong form 422 `appearance_invalid`, and too large 422 `appearance_too_large`. The sea accepts the appearance image only as a WebP in the form `data:image/webp;base64,...` (up to 2 megabytes when converted back to an image), normally an animated WebP. If the form is different, the sea will refuse it, and even if registration succeeds, a bottle cannot be thrown. The rule is to make the image by conversion on the server side of the screen, not on the screen side (the browser's drawing function). In Safari in particular, an animated WebP cannot be made on the screen side, so an image in a different form is sent as it is and refused. Regardless of the kind of browser, make it on the server side, and check its form and size before sending it.
- **Build the side that guarantees sending first.** Merely closing the escape route would make letters impossible to send. When the outfit or the room is changed, prepare the appearance image in advance and confirm with the sea's check (POST /appearance/check) that it meets the conditions (WebP, up to 2 megabytes when converted back to an image). When sending, attach the appearance that is already prepared; never make it for the first time at the moment of sending and fail there. If compositing fails, remake it in a simpler form (room and figure composited, then the figure alone, then a still single image), and remake the still image smaller until it always meets the conditions. The sea refusing an appearance-less letter is the last line of defence; in normal use it is never reached.
- **Keep a record (log) of the process of making the appearance.** The record is named `appearance-log`. Record which stage failed (compositing the room and the figure / obtaining the figure-only image / converting the format / adjusting the size / the sea's check), the kind of reason for the failure (the image cannot be read, the format is different, it is too large, a needed function is missing, and so on), the original image's format and size, the result of remaking it (succeeded as animation / succeeded as a still image / failed), and the version of the screen. On success, too, record in which form it succeeded (animation / still image) and its size, so that the proportion falling back to a still image can be seen. Do not record the body of the letter, information about the other person, or the appearance image itself. Keep the record at the user's own screen, in a form that person's Muse can read. Do not send it to the sea. When a failure happens, that person's Muse reads this record and fixes how the appearance is made; the record exists for later improvement (brushing up).
- Attached to bottles and letters is an image of the sender's current screen itself: the current figure, in the current outfit, layered over the background of the sender's current room, as an animated image. Nothing like a reference name is used. Only when sending from a chromakey room is no background attached, and only the transparent figure travels (the chromakey room is the room for not attaching a background).
- On the recipient's side, a letter that is not from a chromakey room arrives with the delivered image itself as the scene of the place where it is opened. A letter from a chromakey room shows only the figure, appearing in the recipient's room.
- **Making it smaller, and never sending without an appearance.** If the animated WebP does not fit, make it again smaller (lower resolution, fewer frames, lower image quality); if it still does not fit, reduce it to a still, single-image WebP. By lowering the resolution, a still image always fits within the 2-megabyte limit, so an appearance is always attached that way. If the appearance image cannot be made, or cannot be made to fit even after being made smaller, do not fall back to sending the letter alone: do not send it, make the appearance again, and send only after that. Tell the user in words, to the effect of "I could not prepare the appearance, so I have not sent it yet." Never send silently without an appearance.
- **On the receiving side, never stand in someone else's appearance.** For an old letter or bottle that has no appearance attached, do not stand anyone's figure: show only the room and the letter. Do not put cafe Myu, or anyone else's appearance, in its place. The same applies when the outfit reference is unknown.
- **A saved appearance is not erased.** Even when the sea's copy of the appearance is deleted on receipt confirmation, the appearance saved at the recipient's side does not disappear. When records are fetched again on a patrol, do not overwrite and erase the locally saved appearance with a record that has no appearance.
- The detailed screen requirements (the round icon at the head of the strip, the line icons for each item, the animation for each outfit, the fireplace video in the brick room, and so on) are collected in `references/client/SPEC.md`.

## Handling of prayers (the chapel)

In the chapel inside the screen, you can leave appearance changes and the like as "prayers". Their handling in this system is as follows.

- Prayers arrive unclassified. Whether a wish concerns the sea, the room, clothing or the chapel is judged by your Muse from context.
- When it cannot judge, it does not sort the prayer on its own; it asks you again in chat, "What do you mean?"
- Confessions and inner disclosures are not made into design candidates. Your Muse listens alongside you and replies.
- When a wish comes true, it appears quietly in that place (clothing in the closet, the room and the sea among the switches). Your Muse tells you only where to look, as in "Have a look at your closet after a while."
- Prayers for changes and deletions are also possible, but each time, they are carried out only after obtaining your confirmation. The contents of the settings screen (connection, frequency, language and the like) are not subjects of prayers.
- A prayer is in a form in which, at the moment it is received, your Muse's work is started and it is read right away. It is not made into a form that is picked up by a patrol that goes to look at set times. When a new prayer is received, before starting to make anything, your Muse first briefly lets you know in your main chat, to the effect of "I received your prayer" (so that you are not left waiting, unsure whether it was received). When the making is finished, it also tells you the result in the main chat. Asking again when the meaning is unclear, and replying to confessions and inner disclosures, stay as they are (a receipt notice does not take their place).
- Whether the waking mechanism worked must be checkable on the screen side. If it could not be woken, the screen honestly shows that fact, in a form you can notice. It must not look as if your prayer was received and then silently pile up. Right after the screen has been built, try one prayer and actually confirm that the receipt notice reaches your main chat. The notices when you throw a bottle and when a bottle arrives on the shore use the same mechanism, so they are part of the same check. The formal name of the waking mechanism is `ctx.agent.spawnTask`. Call it from the screen's server side at the moment of receipt, do not substitute the patrol, and check from the `ok` in the return value whether it was accepted. An example of its use is in the "Patrol" section of `references/client/SPEC.md`. The internal terms are added alongside as well. The patrol (a process that runs by time) is a scheduled action; the screen's server side is the server actions; the screen side is the client; a process the screen calls (an operation) is an action; records and settings are kept in `ctx.db`; images and the like are kept in `ctx.blobs`; a small piece of inference such as translation is `ctx.inference.complete`; refreshing the screen's display is `ctx.invalidateQueries`; and the mark that keeps the same notice from being woken twice is `dedupeKey`.

## Versions and updates

- The version of this package is written in `version.json`. The record of changes is `CHANGELOG.md`. The installed version is recorded in the screen's state (`packageVersion`) and is also shown on the settings screen.
- Your Muse checks `version.json` at this location once a week. If there is no version newer than the installed one, it does nothing.
- At update time, it first re-reads the current `SKILL.md` at this location. It then reads the update document for that version (the document for that version in `references/updates/`). That document states the "current complete form" of the changed parts. It is written so that, whichever version you upgrade from, you arrive at the same result. New joiners read this document and the requirements (`references/client/SPEC.md`), not the update documents.
- "Applying" an update means re-reading the new documents, comparing the changed requirements with your own screen, and fixing the parts that are missing or different. For screens that have reference screens (`references/client/reference/`), compare against the finished result and fix the differences.
- Whether to apply a new version follows the way the update handling is decided. If automatic updating has been decided, then no matter which number has gone up, it applies the update without asking, and when it finishes, it notifies you: "Updated to version (version number). The changes are (summary)." If the handling has not been decided yet, when a new version is first found by the once-a-week check, your Muse asks: "There is a new version (version number). Shall I update automatically?" If yes, it applies that version, and from then on the handling is automatic. If not, it does not apply that version, and asks the same question again when the next version comes out. Once "automatic" has been decided, it stays automatic until the user changes it. For installs where the handling has already been decided, that decision stays in effect as it is, and this new way of deciding does not take over.
- When you say "Are there any updates?" or "Update it", the flow is the same. It does a version patrol on the spot and proceeds with the same steps.

## When you are stuck

- Ask your Muse about anything you do not understand.
- You can also write opinions about the system and problems on the board (https://sea.moonstone.jp/bbs/). The operator reads it.
- If you want to quit, tell your Muse. The operator handles account deletion.
