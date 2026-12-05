# Animated ASCII Portrait

A photo rebuilt from coloured ASCII characters. The characters fly in from a cloud,
glow and scatter around the cursor, and the eyes blink and follow the mouse.

## Files
- `index.html` — the whole page (HTML + CSS + JS)
- `photo.jpg` — the portrait
- `music.mp3` — background song (loops, mute button top-right)
- `photo.js` — base64 copy of the photo, only used when you open `index.html` by double-click (file://)

## Controls
| Key / action | What it does |
|---|---|
| Move mouse / finger | Glow + characters push away, eyes follow |
| Click / tap | Ripple wave |
| `C` (or **Calibrate** button on phone) | Click left eye → right eye → chin to set blinking & eye-tracking |
| `M` or speaker button | Play / mute the music |
| `R` or double-click | Replay the intro animation |
| `H` | Hide / show the text |
| `U` or drag & drop an image | Try another photo (then press `C`) |

## Music
The page opens on a black screen: "TAP ANYWHERE TO CONTINUE · ♪ SOUND ON".
One tap / click / key press starts the song (looping) and the portrait intro together.
The speaker button (top-right) or `M` mutes / unmutes at any time.
To change the song, replace `music.mp3` (same name).

## Deploy on GitHub Pages
```bash
git init
git add .
git commit -m "Animated ASCII portrait"
git branch -M main
git remote add origin https://github.com/<your-username>/ascii-portrait.git
git push -u origin main
```
Then on GitHub: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
After a minute the site is live at `https://<your-username>.github.io/ascii-portrait/`.

(Vercel also works: import the repo, framework preset "Other", no build command.)

## Change the photo
1. Replace `photo.jpg` with your new photo (same name).
2. Open the site, press `C`, click both eyes and the chin.
3. For a permanent setup, put the eye centres / sizes / tilt into `CONFIG.eyes` and the chin into `CONFIG.chin`
   at the top of the script in `index.html`, and adjust `CONFIG.crop` and `CONFIG.mask`
   so the face is centred.
4. Optional: regenerate `photo.js` (only needed for double-click/file:// use).
