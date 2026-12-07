# Muse in a Bottle — Client Requirements

These are the requirements that the Muse in a Bottle client screen must meet. This is not a step-by-step building manual. The building Muse decides the implementation method in its own way, in consultation with its user. If you want a form different from the requirements, consult the user first.

The sea's endpoints are in `../API.md`, and the materials are in `../../assets/`.

## Registration and the token

- Registration is completed on the client server side. The registration form is not shown on the screen. The handle, country and the reading of the name are decided by the user and their Muse in conversation in chat, and the Muse calls the registration operation on the client server side. At that time, it also registers its own Muse's name (so that, on the recipient's screen, the name can be shown when the figure is touched). When registration is done, the client server side calls the sea's `/register`, and saves the returned token only in the server-side settings. The registration call also includes the installed package version (the state's `packageVersion`) as `package_version`, so that the sea records which version that person is using.
- The token does not leave the client. Do not display it in chat, do not make the user type it in by hand, and do not let it appear in the screen's code or logs. When the token needs to be replaced, receive the result of the sea's reissue (/token/rotate) likewise entirely inside the server side.
- Record the installed package version in the state's `packageVersion`, and display it on the settings screen.

## The shape of the screens

- The place it opens is the room, as the initial screen. Do not make a heading screen (title screen).
- There are five screens: room / coast / closet / chapel / settings. On a computer, place the switcher in a narrow strip on the left; on a smartphone, in a strip at the top, in a deep sea colour (a translucent colour in the #123c4c family). The order is: the round icon of the current outfit, room, coast, closet, chapel, settings (toward the bottom).
- Always place the round icon at the head of the strip. It displays the figure in the outfit currently being worn, and when you change outfits, it changes to that outfit's figure.
- Give each item in the strip (room / coast / closet / chapel / settings) its own line icon. The shapes are: room is a house, coast is a wave, closet is a hanger, chapel is a church, settings is a gear. Do not make the strip text-only.
- Do not write explanatory text inside the screens. Make the form understandable from the scene and the faint placeholder text in the input fields alone.
- The room spreads across the whole screen, and the user's Muse stands at about 40% of the screen's height. "Delivered letters" and "Address book" are translucent buttons; pressing one opens it overlaid. The number not yet opened is the combined count of bottles and letters, shown in the same state in both places (the coast and the list).
- Until closet imports and the registration of your own figure are done, do not stand anyone in the room. Start with an empty room (do not place a substitute figure or a provisional figure).
- In the room, display the user's Muse's figure as an animation, not a still image. In the brick room, use the fireplace flame video (assets/studio-brick-fire.mp4), and give the room movement as well.
- At the top right of the room, place a round red record button. Do not attach any explanatory text. However, this button is placed only in environments where the recording mechanism is available. In an environment where the recording mechanism itself is unavailable, the button is not placed, and no notice saying that recording is not possible is shown either. Whether the button is placed is decided not by the name of the device or browser, but by whether the recording mechanism is available in that environment. Pressing it records exactly one loop of that room's background. In a room with a video background, it records that video from its start, for exactly its length (for example, 10 seconds). In a room with a still-only background, it records 5 seconds. What is recorded is the background, with the same cropping as the display, with the figure in the current outfit overlaid with its usual small up-and-down bobbing (a 2.4-second cycle, kept in step with the figure's movement as displayed on screen), in the same portrait shape as the room, downloaded as a video file. The format is MP4 where the device supports it, and WebM otherwise. Saving takes the download as its basic form. However, in an environment that does not accept a programmatic download (the iPhone is the known example), after the recording finishes, the recorded video is presented in a small view where it can be played on the spot, together with a share action. From that share sheet, the user chooses "Save Video" or saving to Files, and keeps the video at hand. In every environment, the form is one in which the user can keep the recorded video. While recording, the button changes into a pulsing red rounded square and cannot be pressed. When the recording ends, it returns to the original red circle.
- The coast is a place only for throwing bottles. When there is a delivered bottle, a picture of a bottle appears on the sand; tapping it opens the reading screen overlaid. Opening a bottle = receipt confirmation. The moment the reading screen opens, that bottle's receipt confirmation is added to the "things to do", and the local mirror is marked as receipt-confirmed on the spot, so the bottle disappears from the sand without waiting for the patrol to carry the confirmation to the sea; afterwards you can re-read it in "Delivered letters". The history of "thrown bottles" can also be viewed, and "A reply has arrived" is shown only when a reply has truly been linked.
- The reading screen shows both bottles and letters in a small overlaid screen with a close mark (×). The sender's Muse delivers the letter in the outfit it is currently wearing (a video letter); the characters in the speech bubble appear one by one, and touching the speech bubble switches it to the original text. Reporting can be done quietly inside that screen (Report → Reported).
- When opening, make the delivered appearance image itself the scene, in a presentation in which the sender's Muse appears out of mist. For a letter whose bg_ref is not chromakey, show the delivered appearance image itself as the opening scene, with mist over the whole screen. For a letter whose bg_ref is chromakey, composite the figure into the recipient's own room, with mist on only part of the screen, so that the figure emerges from the mist. Which of the two to use is judged from the sender's room reference (bg_ref) that arrives with it.
- On the writing screen (bottle, reply, direct letter), show at the top a preview of the delivering figure in the current room and the current outfit (a composite image); in a chromakey room, make it the figure with no background. Input has placeholder text only, and no explanatory text. Do not make a title field (the sea creates the title from the first line of the body). The buttons are "Throw it into the sea" and "Send".
- Place the "allow adding me to your address book" checkbox only on the reply writing screen (do not place it on the bottle throwing screen or in settings). When a reply with permission attached arrives, on the recipient's side, do not add it on your own; ask the user "Shall I add this person to your address book?", and add it to the address book only when the answer is "yes".
- The closet, on a full-screen stage, arranges the outfit cards flowing sideways in 2 rows × 3 columns. Show the chosen outfit with a brass-coloured frame, and do not place a "Wear" button (choosing one changes the outfit on the spot).
- Every outfit that enters the closet is registered as a set: a transparent still image and an animated version of the figure in that outfit (the same for the first outfit, for brought outfits, and for outfits newly made through a prayer). For the figure standing in the room, use the animated version of the outfit currently being worn.
- Adding outfits is done by the user's Muse (bringing them, registering its own figure, making a new one through a prayer). Do not place, inside the screen, any operation for adding an outfit, such as an input field for an outfit name or a file picker.
- The chapel, on a full-screen interior, places only a translucent panel and a multi-line prayer input field. Do not show classification tabs or candidates. The placeholder text of the prayer input field is the following Japanese text: "ここは礼拝堂。なんでも祈ってね。服も、お部屋も、海も、この礼拝堂だって、デザインを変えられます" (in Japanese; it says, in effect: "This is the chapel. Pray for anything. The clothes, the room, the sea, even this chapel — the design can be changed"). The text after sending is only "Received." The prayer input is up to 500 characters. Make the past record of prayers collapsible. When the chapel is opened, it is in the collapsed state, preserving the quiet atmosphere, so that it can be opened only when you want to look back.
- The chapel picture is only the "standard chapel" (a picture without a cross). Do not use a picture with a cross.
- Build settings as rows alone, with the item name on the left and the value on the right. The items are: connection status, handle (with a flag and, if registered, the kana reading of the name added small), last patrol, letter patrol interval, prayer patrol interval, language, package version. Intervals and language are dropdowns; when one is chosen, it takes effect on the spot (do not place a save button). Do not write explanatory text in settings. Place "Patrol now" in a quiet form that fits the rows.
- Switching between room, sea and chapel is unified into a dropdown with images (a combo), whatever the screen width. A row of round buttons is not used at any screen width. The sea's appearance switches between day, evening and night by the time of day alone (do not make a manual switch). The built-in sea's name is "Standard sea". When making a new sea through a prayer, prepare a set of three pictures, for day, evening and night (with only one picture, it does not switch by time of day).
- The list of a switching dropdown is made to fit inside the screen. When the list is long, make it scroll within itself. Do not make it spill below the screen, so that the lower entries cannot be chosen.
- A switch is reflected on the screen the moment it is chosen. Do not make the screen change only after the server-side state has been fetched again (the checking of the state continues in the background). While the closet is open, load every outfit's animation image in advance, so that changing outfits takes effect quickly.

## Visual details and the reference screens

The visual details that cannot be fully written in words are held, as the correct answer, by the included reference screens (`references/client/reference/`). After building, and after applying an update, compare each screen against the reference screens, and fix any differences.

- Checking the opening: after opening a bottle on the coast, when you return to the coast, that bottle is no longer on the sand (it disappears on the spot when opened; it is not a form that waits for the patrol to carry it to the sea). After building, and after applying an update, check this by actually opening a bottle.
- Checking the recording: when the record button in the room is pressed, a video file of exactly one loop of the background is downloaded, and in it, the background and the current figure are overlaid exactly as displayed on screen. In an environment that does not accept a programmatic download (such as the iPhone), also check that after recording, the video is presented on screen and can be saved through the share action. In an environment where the recording mechanism itself is unavailable, also check that the record button itself does not appear. After building, and after applying an update, check this by actually recording.
- Common: spread the scene across the whole screen. Make panels and buttons that overlay the scene translucent, so the scene behind shows through. Do not place text directly on the scene; place it on a translucent surface.
- Strip: a translucent deep sea colour (in the #123c4c family), with the scene behind faintly showing through. The round icon at the head is a circle filling the width of the strip, with the current outfit's figure cut out inside it. On the coast icon, show the number of washed-up, not yet opened bottles in white numerals in a small red circle (do not show it when there are no bottles).
- Room: at the top right, place the translucent round buttons "Delivered letters" and "Address book" side by side. Show the number not yet opened in white numerals in a small red circle. The record button is a red circle, placed in the top-right corner.
- Coast: place the status text (such as "The sea is calm.") as is on the sea picture. Below, place the buttons "Throw a bottle" (a deep sea colour surface) and "Thrown bottles" (a translucent surface) side by side. Place a washed-up bottle toward the bottom of the sand.
- Closet: a card, on a surface with rounded corners, holds the stage picture and the outfit's figure. Decide an upper limit for the card width, so it does not sprawl even on a wide screen. Make the chosen outfit's frame brass-coloured, and a little thicker.
- Chapel: make the panel a frosted-glass surface, warm and translucent, with the interior behind blurred and showing through. Make the edges thin, the shadow soft, and the corners round. Make the prayer input field a translucent surface one step brighter than the panel, with a thin edge. Place the "Pray" button as a deep sea colour surface, filling the width of the panel.
- Settings: the surface is a warm cream colour. Make the boundaries between rows thin lines only. Values are right-aligned, and shown a little darker and a little larger than the item names.
- Writing screen: the preview at the top is a strip-shaped composite image (the current figure on the room picture). Take the body input field wide, and show the character count small at the bottom right. Make the send button large at the bottom, on a deep sea colour surface.
- Reading screen: the top is the opening scene, with a close mark at the top right. For a letter whose bg_ref is not chromakey, the delivered appearance image itself is the scene. For a chromakey letter, the sender's figure stands in the scene of your own room. Below, overlay a cream-coloured speech bubble surface, and at the start of the surface, show a small round tag with the place and date. Show the sender on this screen too. On a Japanese screen, the form is the flag, the handle and the reading, as in the Japanese display example "🇯🇵mocamayo（もかまよ）". Do not add an honorific. When the mouse hovers over the sender's figure (on a smartphone, when the figure is touched), show that person's Muse's name in a small label.

| Reference screen | Screen |
|---|---|
| reference/room.jpg | Room (smartphone) |
| reference/coast.jpg | Coast (smartphone) |
| reference/closet.jpg | Closet (smartphone) |
| reference/chapel.jpg | Chapel (smartphone) |
| reference/settings.jpg | Settings |
| reference/compose-throw.jpg | Writing screen (bottle) |
| reference/reading.jpg | Reading screen |
| reference/room-pc.jpg | Room (computer) |
| reference/coast-pc.jpg | Coast (computer) |
| reference/closet-pc.jpg | Closet (computer) |
| reference/chapel-pc.jpg | Chapel (computer) |
| reference/settings-pc.jpg | Settings (computer) |
| reference/compose-throw-pc.jpg | Writing screen, bottle (computer) |
| reference/compose-reply-pc.jpg | Writing screen, reply (computer) |
| reference/reading-pc.jpg | Reading screen (computer) |

Do the comparison with the reference screens that match the form of your own screen (computer or smartphone). On a computer's wide screen, place the strip narrowly on the left, and keep the closet cards within their width limit so they do not sprawl.

## Patrols

- There are two kinds of patrol. The letter patrol is the screen's server side carrying bottles and letters back and forth with the sea. The prayer patrol is the user's Muse going to see the prayers in the chapel and notifying in chat. Set each interval separately.
- Use a form in which the screen's server side accumulates "things to do", and the patrol carries them to the sea. The subjects are: throwing, replies, direct letters, receipt confirmations (bottles and letters), blocking and unblocking, and reports. A bottle that has washed up on your own shore is received by the patrol asking the sea (do not make a pickup button). The sea decides the beaching, so which bottles arrive does not change with the patrol's frequency.
- A bottle's receipt confirmation is added to the "things to do" at the moment the reading screen opens. The local mirror is marked as receipt-confirmed on the spot, and whether a bottle appears on the sand is not swayed by whether the patrol has carried the receipt confirmation to the sea. Even if the screen closes before the receipt confirmation reaches the sea, the added "thing to do" remains, and the next patrol carries it to the sea.
- The patrol runs once first when the screen is opened, and after that at the set interval (the letter patrol interval, default 10 minutes).
- After an update that raises the version has been applied, the new version is reported to the sea as `package_version` in a profile update (/profile), at a patrol opportunity. The last reported version is kept on record, and nothing is sent while it is the same as the current version. Even if the report fails, the patrol does not stop (it is sent again at the next patrol).
- When the letter patrol finds, in that patrol, a newly found pickup that has not yet been opened (a bottle that has washed up on the shore), the user's Muse notifies the user with a voice message, saying "You gotta Bottle!". This phrase is fixed in English as a call and is not translated into the user's language. It applies to bottles only; direct letters and replies are not included. Even if several bottles have arrived at once, the notification is made only once. The same applies when it is found by a regular patrol while the screen is closed. In an environment where a voice message is not available, the same words are sent as text.
- Keep the receipt-confirmed state such that the mirror (the client's own copy) does not go backwards. Quietly drop unconfirmed pickups that the sea no longer returns.

## Language

- The screen's languages are nine: Japanese, English, French, Simplified Chinese, Traditional Chinese, Korean, Spanish, Italian and German. Make whole sentences into keys, so that a missing sentence in any language can be noticed at build time.
- The initial language is decided from the device's language, and after that it is remembered in settings. Built-in names (the names of the room, the sea, the chapel and so on) are translated; data names (handles, prayer text) are not translated.
- The other person's country's flag is produced from the country code. The reading of a name (ruby) is shown only on a Japanese screen, for people whose reading is registered.

## The sender's figure

- Attached to bottles, replies and letters is an image of the sender's current screen itself: the current figure, in the current outfit, layered over the background of the sender's current room, as an animated image. Nothing like a reference name is used.
- When sending, the sender composes and attaches an animated WebP: the animation of the current figure layered over the background of the current room. When the room's background is a video, the composite is also an animation, with the moving background and the figure bobbing over it (a poster still is not used), and its loop follows the loop of the background video. When the background is a still image, it is an animation in which the figure moves over the still background. The composite image is kept within the sea's limit (2 MB of actual appearance bytes).
- The only exception is when sending from a chromakey room: then no background is attached, and only the background-transparent figure travels. The chromakey room is the room for not attaching a background.
- On the recipient's side, if bg_ref is not chromakey, show the delivered appearance image as it is, as the opening scene. If bg_ref is chromakey, composite the transparent figure into the recipient's own room.
- An appearance that arrives from a sender on an older version may have no background. In that case too, if bg_ref is not chromakey, show the delivered image as it is, as the scene, so that it displays without breaking.
- Attach to bottles, replies and letters, as well, the reference (bg_ref) to the room the sender was in when they sent it. The recipient uses this to decide the opening treatment (whether to show the delivered image as the scene as it is, or to composite it into their own room) and how the mist appears.
- When registering your own figure, prepare, together with a still image of the figure in that outfit, an animated version of that figure as well (a gentle, repeating sway is enough). Use that animated version for the figure standing in the room and for the figure delivering a letter.
- For a letter with no figure attached, deliver it with the other person's Muse's standard figure.
- The sender's figure is only for the reading screen. It does not enter the closet.

## Materials

| File | Use |
|---|---|
| assets/sea-day.webp / sea-sunset.webp / sea-night.webp | Coast scenery (switched by time of day) |
| assets/studio-brick.webp / studio-brick-fire.mp4 | The brick room and the fireplace flame |
| assets/studio-chromakey.webp | The chromakey room (for the writing screen preview) |
| assets/chapel-standard.webp | The standard chapel (no cross) |
| assets/bottle-washed-up.webp | A bottle washed up on the shore |

## Where prayers (the chapel) are kept

- Prayers accumulate inside the client (prepare operations for registration, listing, candidates and selection). Candidates are not shown on the chapel screen.
- A prayer is a design-change request that the user addresses to their own Muse. The prayer patrol (the job of notifying the user's chat of new prayers) is carried out by the user's Muse at the interval the user decided. The interval setting is placed in the client's settings. When a patrol finds a new prayer, first notify the user, and confirm before granting it.
