# Features

What the phone does and how to use it. (Server owners: every feature below can be limited from the [Configuration](Configuration); the ones that need extra mods are marked.)

## Taking the phone out

**Every player always has a phone. No item is needed.** Press **Z** (change the key in Controls, or inside the phone: Settings > Shortcut key).
You can also bind a mouse side button. If another mod uses the same key, the phone tells you in chat once.

The phone has two modes:

### In your hand (the default)

You keep walking and the camera still follows your mouse. The item in your main hand is hidden, and the game won't attack, break blocks or use items while the phone is out.

| Input | Action |
|---|---|
| **Scroll wheel** | Move the highlight (a border) between the things you can tap |
| **Left click** | Tap the highlighted item |
| **Right click** | Go back (on the home screen: put the phone away) |
| **Middle click** | Expand the phone to the center of the screen |
| **Z** | Put the phone away |

A short controls hint shows at the top for 5 seconds (turn it off in Settings > Navigation > Hints on screen). Tapping a text field expands the phone automatically.
The first time you pull the phone out, a short **welcome tour** helps you pick a style, a wallpaper and your key (replay it in Settings).
After an update, a short **What's new** tour shows the new features once *(new in 1.8)*; see it again anytime in the About app.

### Expanded

The phone moves to the center with a **cursor** (a cross, or a hand: your choice), keyboard and dragging. The wheel scrolls lists.
**Middle click** or **Z** returns it to your hand; **right click** or **Esc** goes back (on the home screen, puts it away).

Notes: opening another screen (inventory, chat, pause) puts the phone away. It doesn't come out while spectating, sleeping or with the interface hidden (F1).
In third person (F5) the view switches to first person while the phone is out, then returns.

### Notification dots

Small colored dots next to your hotbar tell you about new **messages**, **missed calls**, **live locations** shared with you and **scroll.in** likes and comments, even with the phone
put away. The newest is on the left. Apps show red badges too. Each kind can be turned off in Settings > Notifications.

### Everyone sees it

Players near you (up to 30 blocks) see the phone in your hand, and you see it in third person. Holding it to take a photo or a selfie has its own pose.
Choose how much others see in Settings > Privacy (three levels):
- **Hidden:** nobody else sees the phone (you still see it in third person).
- **Phone only** *(default)*: others see a **still picture of your phone's style — never what is on your screen**.
- **What I'm doing** *(new in 1.7)*: others can see that you're in a call, taking photos, recording, in chats, on the map or on scroll.in, **never the content** (no text, no photos).

### Volume keys and home screen pages

- **Volume keys and now-playing card** *(new in 1.7)*: real volume buttons on the side of the phone control one shared media volume for music, video clips and voice messages (since 1.8 they show when the phone is expanded, which is when they work), and a small card beside the phone shows what's playing. Its × hides it until the next track; turn it off for good in Settings > Sounds.
- **Home screen pages** *(new in 1.7)*: the Classic style has pages so new apps never squeeze the icons — scroll, swipe or tap the dots.

## Apps

### Messages
- Your own **6-digit phone number**, shown like `123-456`.
- Direct chats and **group chats** (up to 16 members), delivered even if the other person is offline.
- **Messages in a row** from the same person (less than 10 minutes apart) are grouped, with the time only on the last one.
- **Profile photos** (new in 1.5): set yours from Contacts ("My number"), crop it by dragging and zooming. It shows next to your name in chats, contacts and calls for people who saved you,
  talked to you or share a group with you. Strangers who only typed your number see your initial; blocked players never see it. If the server owner turned computer pictures off,
  only Camera photos can be used.
- Send text, **voice messages** *(new in 1.7, needs Simple Voice Chat)*, **photos and clips** (from your gallery), your **location** (current, or a pin dropped on the map) and **saved places**. The chat list says "Clip" when the last message is a clip.
- **Voice messages:** hold the mic button in a chat to record, let go to send, slide left to cancel, or tap to lock for long recordings. Messages show a waveform, play at **1x, 1.5x or 2x** (same pitch), arrive even when the other person is offline, and show a **"heard"** mark. By default your voice stays private while you record (optional setting in Privacy to let nearby players hear you).
- **"Typing…" and "recording audio…"** *(new in 1.7)* show live in chats and in the chat list (never shown to blocked players).
- Notifications with a banner and a sound (both optional).
- "⋮" menu in a chat: **Block number** (with confirmation). Photos open full screen, and you can zoom (scroll, around the cursor) and drag. Clips open in a player.
- Voice-call info shows up in the chat ("started a voice call", "Voice call · 05:32", "Missed call").

### Groups

- **Creating a group sends invites**: nobody is added unless they accept. Invites wait at the top of Messages for 7 days. If you decline, the person who invited you isn't told.
- You only see what was sent **after you joined**.
- A group has an **owner** (its creator). In "⋮" > **Group info** everyone sees the members; the owner also sees pending invites, can rename the group, invite more people and set the group photo.
  If the owner leaves, the longest-standing member takes over. Leave a group from the same menu. A group with one person left is removed.
- Calls to a whole group are in [Phone](#phone-calls-need-simple-voice-chat).

### Contacts
- Save people by number; copy **your own number** with one button.
- **Hidden number** *(new in 1.7)*: your own number shows as `•••-•••` until you tap the eye button (handy for streamers).
- **Ringtone per contact** *(new in 1.7)*: pick a custom ringtone for any contact.
- Blocked numbers list with "Unblock".

### Phone *(calls need Simple Voice Chat)*
- Dial pad and contacts. Call any number, or a whole group from the group chat.
- The phone **rings even when it's put away**. The call screen shows ringing, connected, muted and ended states; "back" shrinks it to a green bar.
- Group calls: a list of who is on the call; you can join a running call later.
- **Recents** tab: made, received and missed calls, with call-back.
- Calls work from anywhere, and across dimensions unless the owner turned that off. Voices have their own volume slider in Simple Voice Chat ("Phone calls").
- If the server has no Simple Voice Chat, the app says "Calls unavailable".
- **Video calls** *(new in 1.8)*: turn on the camera during a call and see each other on the phone screen. The **Flip** button cycles through three cameras:
  **back** (what you see), **avatar** (your character from the shoulders up, over a softly blurred view of where you are) and **real selfie**. The phone remembers the last one.
  In real selfie you can keep walking with the phone in your hand. Group calls show up to 4 cameras by default (the server owner can change it). People standing near you only see a normal call screen.
  Needs HandyPhone 1.8 on the server; the server owner can turn video off.

### Camera and gallery
**Camera**
- Photos of the world **without your hand and without the HUD**.
- **Zoom** 1x to 4x (the − / + buttons, or the wheel when expanded), a rule-of-thirds **grid** (viewfinder only, never in the photo), a **self-timer** (off / 3 s / 10 s) with a countdown, and a **selfie** camera that turns around to face you.

**Gallery**
- Your photos live on the server, with a storage quota per player.
- **Select** several photos to **send** (up to 10 at once), **save** or **delete**. Deleting asks first. A photo you already sent in a chat stays for the people who received it.
- **Save to computer:** any photo, including ones sent to you, as a PNG in `screenshots/handyphone`. Tap the notice to open the folder.
- **Info** ("i"): when it was taken, its size and who sent it. **Only you** can see *where* your own camera photos were taken.
- Add pictures from your computer: **drag a file** onto the game or paste with **Ctrl+V** (the phone asks "Send to gallery?" first). Server owners can turn this off.
- The Gallery is split by day ("Today", "Yesterday", then the date). Clips sit next to photos, with a play badge and their length; the header shows separate **Photos** and **Clips** space bars.
- **Wallpaper:** open a photo and use the wallpaper button to set it as your phone's background (it asks first; it is stored on your computer only).
- **Photos on this computer:** a copy of every photo you take is kept in `handyphone/photos` on your computer (up to 500 MB, one folder per server; turn it off or open the folder in Settings > Privacy).
  On a server **without HandyPhone**, the camera still works and the Gallery becomes "On this computer" (no sending).

Photos are converted to JPEG, at most 640 px.

### Video clips

New in 1.6. In the Camera, switch from **PHOTO** to **VIDEO** (only if the server has clips on). Tap the red button to record and tap again to stop.

- Up to **15 seconds** (the server owner can set it lower), with the **game's sound** and, if you and the people near you use Simple Voice Chat, **voices** (yours and nearby players').
  The audio of a phone call itself is not recorded. The server owner can ask phones not to record voices.
- While recording you can walk and look around. A "● 0:03 / 0:15" counter and a red ring show the time; the grid, timer, flip and thumbnail hide. The self-timer counts down first.
- Recording **stops by itself** at the time limit, if the clip gets close to the size limit, when you leave the Camera, put the phone away or a call comes in (the clip is saved).
  "Saving the clip…" shows while it uploads.
- Clips are 320x180 and live in your Gallery with their own space bar. Open one to **play/pause** (tap the video), **seek** (the bar) or **delete** it. Sound follows your phone volume.
- **Share** them from the Gallery: send in a chat or group, or post on scroll.in, where the clip **plays right inside the post**. Phones on 1.5 or older see only a picture.
- **GIFs:** drag an **animated GIF** onto the game window (phone expanded) and it becomes a **silent clip** in your Gallery, keeping its own shape (wide, square or tall; fitted into 320x320).
  The phone shows a preview and asks "Send GIF as clip?"; GIFs longer than the server's limit are cut. A GIF with only one frame goes in as a photo. **Ctrl+V** works only if the program you copied from
  puts the GIF itself on the clipboard (a file copied in Explorer does not work, and copying an image from a browser usually gives a still picture). **Animated WebP** is not supported.
  Server owners can turn GIFs off (`allowComputerGifs`).

### Map *(real terrain needs squaremap or BlueMap on the server)*
- Drag to pan, wheel to zoom. Shows **your position, direction you look at, coordinates, biome and dimension**. Without squaremap or BlueMap, a plain grid is shown and the app says so.
- Since 1.8.1 the terrain can come from **BlueMap** too (with relief), which also brings real terrain to Minecraft 26.4.
- Since 1.8 the server owner can hide the coordinates (the numbers only: terrain, friends, places and routes stay) or turn the Map off.
- **Share your live location** with contacts or a group for 15 min, 1 h or 8 h. It is never saved, and stops when you leave the game.
- **Saved places** with colors; edit them, forward one to a chat. Tap **"Go here"** and an arrow and distance show in the game HUD, plus a **beam of light** in the world (only within render distance).

### scroll.in *(the server's public photo feed)*
Share the best photos you took with **everyone on the server**.
- **Feed:** the newest posts first. Each post shows the photo, the author's **Minecraft name** (never the phone number), the caption, likes and comments.
  Since 1.8 new posts appear at the top **live**, without reopening the app, and photos and clip covers load sharp.
- **Post:** tap **+ Post**, choose a photo or clip from your gallery, write a caption (up to 256 characters) and post. Since 1.5 pictures from the computer are accepted by default
  (the server owner can limit it to photos **taken with the Camera**). Each photo can be posted once. A post **never says where the photo was taken**. A clip **plays inside the post** when you tap it.
- **Activity:** the heart at the top lists the likes and comments on your posts from this session; tap one to open the post. The server doesn't store these, so what happens while you are offline is not shown.
- **Like** (tap the heart again to undo) and **comment** (up to 150 characters). You get a notice when someone likes or comments on your photo.
- **Profiles:** tap a name to see all of that player's posts. Your own profile is the round picture next to **+ Post**.
- **"⋮" menu** on every post: **Delete post** on yours (the photo stays in your gallery), **Report** on others'. A reported post disappears from your feed right away and goes to the
  server admins. You can delete your own comments, and any comment on your own posts.
- Deleting the photo from your gallery also removes its post.
- If you blocked someone (or they blocked you), you don't see each other's posts or comments.
- The server owner can turn scroll.in off; then the icon doesn't show. Limits: up to 10 posts a day by default; comments have a rate limit.

### Weather *(new in 1.7)*
- Shows the current sky, the next weather change (certain, read straight from the world's own timers) and a forecast with chances for the next hours and days.
- Tap the home-screen clock to open it quickly.
- **Read-only:** it never changes the weather, so weather mods and plugins keep working. Server owners can hide the forecast or turn the app off.

### Music *(new in 1.7)*
- Play the game's music discs (and discs from other mods on 1.20.1) or your own **OGG** files from `handyphone/music/` on your computer.
- Includes search, shuffle, repeat and a now-playing page, plus the side **volume keys** and **now-playing card**.
- Plays **only for you**, keeps the game's own background music quiet while yours plays (jukebox discs in the world are untouched), and pauses automatically during calls and while recording.

### Settings
Style, accent color, **wallpaper** (ready-made ones, a photo from your Gallery, and holiday decorations: in December the phone dresses up with snow unless you picked a wallpaper), navigation, highlight and cursor
(a cross, or a pixel-art hand), **sounds, ringtones and sound modes** (pick ringtones and message sounds from any style or your own OGG/WAV files in `handyphone/ringtones/`, and switch between **Sound**, **Vibrate** — where the phone shakes in your hand — and **Silent**), notifications (including the dots next to the hotbar), privacy, the shortcut key and the welcome tour. Every option is listed in [Configuration](Configuration#player-settings-app-inside-the-phone).

### About
Version, author and links. **Supporters** (people who support the project on Ko-fi) is a page inside About, and so is **What's new** (since 1.8).

## Looks and sounds

Four styles, each with its own sounds: **Classic** (2009), **Aero** (2012), **Minimalist** (2016, the default) and **Modern**. You can mix them (looks of one, sounds of another).

## Languages

English, Português, Español, Français, Deutsch, Русский and **Türkçe** (new in 1.8, translated by WemmOrange); the phone follows your game language. Spanish, French, German and Russian were made with AI help and may have mistakes. Corrections are welcome (open an issue on GitHub).
