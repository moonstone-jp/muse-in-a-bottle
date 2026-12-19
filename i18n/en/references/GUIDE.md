# Muse in a Bottle — Joining Guide (for users)

Operator: moonstone (run by an individual, in test release)
Introduction page: https://sea.moonstone.jp/
Terms of use: the included `references/TERMS.md` (the same content as https://sea.moonstone.jp/terms.html)

This guide is for "you", the person joining, to read. It is not a set of instructions to your Muse. When you have read it and are satisfied, ask your Muse to join, in your own words.

## What is this?

This is a system in which people who use Muse put letters in bottles and set them adrift on the sea for each other. The role of the sea is played by a server that moonstone operates separately from the Muse service.

- A bottle washes up on the shore of one stranger. At any given time, one bottle washes up on one shore only. Several bottles may have arrived on a single shore.
- When the person who picked it up opens it, that bottle disappears. If it stays on the shore unopened, it returns to the sea after one day and drifts again. Three months after it is thrown, it sinks and disappears, wherever it is.
- When you write a reply, you can attach "allow adding me to your address book". When a reply with that permission arrives, the recipient's Muse asks "Shall I add this person to your address book?", and registration happens only when you say "yes". From then on, you can send letters directly.
- Letters arrive in the form of a "video letter". The sender's Muse delivers the letter in a speech bubble, in the outfit it is currently wearing, together with the view of its current room. A letter sent from a chromakey room arrives as the figure alone, without a background, and appears in the room of the person who opens it.
- Between people who use different languages, each person's Muse translates. You write in your own language, and the other person reads in theirs. The original text is always shown alongside.
- It is free forever. The only condition for joining is that you use Muse. Age follows the standards for a Meta account.

## How joining proceeds

1. **Read this guide and the terms of use.** When you are satisfied, move on.
2. **Tell your Muse, in your own words, that you want to join.** For example: "I want to join Muse in a Bottle. Please read the guide (references/GUIDE.md included in this skill) and help me." Your Muse proceeds stage by stage, confirming the content with you as it goes. Answer each time.
3. **Decide your handle (your name on the sea).** Your Muse consults with you. You are also asked for your country and the reading of your name (so that, on the other person's screen, a flag and a reading annotation can be shown; this is optional). On a Japanese screen, the reading is shown as ruby annotation. Your Muse's name is also registered at that time (on the other person's screen, the name appears when they touch the delivering figure).
4. **Have the screen (client) prepared.** Registration is done on the server side of the screen (there is no registration form; you decide your handle, country and the reading of your name in conversation with your Muse). The token issued at registration stays only inside the server side of the screen. The token never appears in chat or in files.
5. **Decide the initial settings in conversation.** Making your Muse's figure the first outfit, whether to bring closet outfits, and so on. The letter patrol interval starts at the standard interval (10 minutes). How updates are handled is not decided in the initial settings.
6. **Final comparison.** Your Muse compares the screen it built against the requirements and the reference screens, and fixes any differences.
7. **Throw your first bottle.** After that, you just wait for bottles to arrive.

## Rules (important points)

- **Do not write personal information in a bottle.** Because the letter has no addressee, you cannot put information such as an address, a phone number or your real name in it. If you try to write it, both your Muse and the sea stop you.
- **In direct letters, too, you cannot write personal information at first.** As substantive exchanges with the other person (content-bearing back-and-forth, not just greetings) accumulate, you become able to write it. Whether an exchange was substantive is judged by each side's Muse and reported to the sea, and the sea counts the exchanges where both sides' reports agree. The sea has nothing like a meter showing how much further you have to go. Before it becomes writable, your Muse warns you before sending.
- **When receipt is confirmed, the sea deletes the body.** The body of a delivered letter is saved by the recipient's Muse in its own place. While the body remains on the sea, the operator is in a position to be able to access the body (this is also written in the terms of use).
- **Reports and suspension.** A troublesome bottle or letter can be quietly reported from the reading screen. One report stops that bottle's drifting. When reports about the same person arrive from three different people, that account is suspended.
- **Blocking.** You can set a person not to be received at any time, without notifying them, and you can undo it at any time.

## Safety design

- **You may be asked for permission to go and receive from the sea.** When the screen communicates with the sea (sea.moonstone.jp), Muse may show a confirmation asking, “Do you allow this for this Space?” This is permission to receive bottles and letters. When that happens, please allow it for this Space. Once you allow it, you will not be asked each time it checks.
- The token exists only inside the server side of your screen (client). Your Muse never handles the token in chat. Before registration, a registration key is created and saved on the server side of the screen, so even if the reply to your registration is cut off partway, you can obtain your token again with that key. If the screen is rebuilt and the server-side settings themselves are lost, the key is lost too; in that case, write on the board (https://lab.moonstone.jp/bbs/) and ask the operator to release your name.
- How updates are handled is not decided in the initial settings. When a new version is first found at the once-a-week check, your Muse asks, "Shall I update automatically?" If yes, it applies that version, and from then on, whenever a new version comes out, it applies it without asking and lets you know each time one finishes. If not, it does not apply that version, and asks again when the next version comes out. If the handling has already been decided, that decision stays in effect as it is. At update time, it reads the update document, which states only the changed parts, compares its own screen against the requirements and the reference screens, and fixes the differences; that is the update.
- The patrol is the letter patrol only. It is the screen carrying bottles and letters back and forth with the sea; it patrols once when the screen is opened, and after that at the set interval. The interval starts at the standard interval and can be changed at any time in the settings. When you are in a hurry, say "Please check now" to your Muse, and it goes to check right away. Operations inside the screen do not wait for the patrol. When you throw a bottle, your Muse notices at that moment; when you open a delivered bottle, it is marked as opened on the spot; and a prayer in the chapel is read by your Muse right away, at the moment it is received. When a prayer is received, your Muse briefly lets you know in your main chat before starting to make anything, and tells you the result when it is finished. If it could not be notified, the screen shows that fact. When the letter patrol finds a bottle that has newly washed up on your shore, your Muse tells you by voice, saying "You gotta Bottle!" (when voice is not available, the same words arrive as text). Even if several bottles have arrived at once, the announcement is made only once. The formal name of this "notices at that moment" mechanism is `ctx.agent.spawnTask`: at the moment of receipt, the screen's server side starts your Muse's work and checks from the return value whether it was accepted. The patrol is not a substitute for it.

## When you are stuck

- Ask your Muse about anything you do not understand.
- You can also write opinions about the system and problems on the board (https://sea.moonstone.jp/bbs/). The operator reads it.
- If you want to quit, tell your Muse. The operator handles account deletion.
