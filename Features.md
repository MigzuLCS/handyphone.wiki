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

A short controls hint shows at the top for 5 seconds (you can turn it off in Settings). Tapping a text field expands the phone automatically.

### Expanded

The phone moves to the center with a **cursor** (a cross, or a hand: your choice), keyboard and dragging. The wheel scrolls lists.
**Middle click** or **Z** returns it to your hand; **right click** or **Esc** goes back (on the home screen, puts it away).

Notes: opening another screen (inventory, chat, pause) puts the phone away. It doesn't come out while spectating, sleeping or with the interface hidden (F1).
In third person (F5) the view switches to first person while the phone is out, then returns.

### Everyone sees it

Players near you (up to 30 blocks) see the phone in your hand, and you see it in third person. Holding it to take a photo or a selfie has its own pose.
Others see only a **still picture of your phone's style: never what is on your screen**. Turn it off in Settings > Privacy > "Show to others".

## Apps

### Messages
- Your own **6-digit phone number**, shown like `123-456`.
- Direct chats and **group chats** (up to 16 members; leave from the "⋮" menu), delivered even if the other person is offline.
- Send text, **photos** (from your gallery), your **location** (current, or a pin dropped on the map) and **saved places**.
- Notifications with a banner and a sound (both optional).
- "⋮" menu in a chat: **Block number** (with confirmation). Photos open full screen, and you can zoom (scroll) and drag.
- Voice-call info shows up in the chat ("started a voice call", "Voice call · 05:32", "Missed call").

### Contacts
- Save people by number; copy **your own number** with one button.
- Blocked numbers list with "Unblock".

### Phone *(calls need Simple Voice Chat)*
- Dial pad and contacts. Call any number, or a whole group from the group chat.
- The phone **rings even when it's put away**. The call screen shows ringing, connected, muted and ended states; "back" shrinks it to a green bar.
- Group calls: a list of who is on the call; you can join a running call later.
- **Recents** tab: made, received and missed calls, with call-back.
- Calls work from anywhere, and across dimensions unless the owner turned that off. Voices have their own volume slider in Simple Voice Chat ("Phone calls").
- If the server has no Simple Voice Chat, the app says "Calls unavailable".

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
- **Photos on this computer:** a copy of every photo you take is kept in `handyphone/photos` on your computer (up to 500 MB, one folder per server; turn it off or open the folder in Settings > Privacy).
  On a server **without HandyPhone**, the camera still works and the Gallery becomes "On this computer" (no sending).

Photos are converted to JPEG, at most 640 px.

### Map *(real terrain needs squaremap on the server)*
- Drag to pan, wheel to zoom. Shows **your position, direction you look at, coordinates, biome and dimension**. Without squaremap, a plain grid is shown and the app says so.
- **Share your live location** with contacts or a group for 15 min, 1 h or 8 h. It is never saved, and stops when you leave the game.
- **Saved places** with colors; edit them, forward one to a chat. Tap **"Go here"** and an arrow and distance show in the game HUD, plus a **beam of light** in the world (only within render distance).

### scroll.in *(the server's public photo feed)*
Share the best photos you took with **everyone on the server**.
- **Feed:** the newest posts first. Each post shows the photo, the author's **Minecraft name** (never the phone number), the caption, likes and comments.
- **Post:** tap **+ Post**, choose a photo from your gallery, write a caption (up to 256 characters) and post. By default only photos **taken with the Camera** can be posted
  (the server owner can also allow pictures from the computer). Each photo can be posted once. A post **never says where the photo was taken**.
- **Like** (tap the heart again to undo) and **comment** (up to 150 characters). You get a notice when someone likes or comments on your photo.
- **Profiles:** tap a name to see all of that player's posts. Your own profile is the round picture next to **+ Post**.
- **"⋮" menu** on every post: **Delete post** on yours (the photo stays in your gallery), **Report** on others'. A reported post disappears from your feed right away and goes to the
  server admins. You can delete your own comments, and any comment on your own posts.
- Deleting the photo from your gallery also removes its post.
- If you blocked someone (or they blocked you), you don't see each other's posts or comments.
- The server owner can turn scroll.in off; then the icon doesn't show. Limits: up to 10 posts a day by default; comments have a rate limit.

### Settings
Style, accent color, navigation, highlight and cursor, sounds, notifications, privacy and the shortcut key. Every option is listed in [Configuration](Configuration#player-settings-app-inside-the-phone).

### About
Version, author and links. **Supporters** (people who support the project on Ko-fi) is a page inside About.

## Looks and sounds

Four styles, each with its own sounds: **Classic** (2009), **Aero** (2012), **Minimalist** (2016, the default) and **Modern**. You can mix them (looks of one, sounds of another).

## Languages

English, Português, Español, Français, Deutsch and Русский; the phone follows your game language. Translations other than English and Portuguese were made with AI help and may have mistakes. Corrections are welcome (open an issue on GitHub).
