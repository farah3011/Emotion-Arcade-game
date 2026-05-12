# 🎭 Emotion Arcade — Classroom Edition

A browser-based emotion recognition game converted from Python (OpenCV + FER) to a fully self-contained web app. No installation needed — just open the page and play!

## 🎮 How to Play

1. Allow camera access when prompted
2. Choose **EASY** (happy, sad, neutral) or **HARD** (+ angry, surprise)
3. Enter your name
4. Make the face shown on screen before the round timer runs out
5. Score points for each correct expression — first to survive 45 seconds wins!

## 🚀 Deploy to GitHub Pages (free hosting)

### Step 1 — Upload to GitHub
```bash
git init
git add .
git commit -m "Emotion Arcade web app"
git remote add origin https://github.com/YOUR_USERNAME/emotion-arcade.git
git push -u origin main
```

### Step 2 — Enable GitHub Pages
1. Go to your repo on GitHub
2. **Settings → Pages**
3. Source: **Deploy from a branch** → `main` → `/ (root)`
4. Click **Save**
5. Your game is live at: `https://YOUR_USERNAME.github.io/emotion-arcade/`

> ⚠️ GitHub Pages requires **HTTPS** — the camera API will not work over plain HTTP. GitHub Pages serves HTTPS automatically, so you're good.

## 🌐 Other Free Hosting Options

| Platform | Command / Steps |
|----------|----------------|
| **Netlify** | Drag-and-drop the folder at [netlify.com/drop](https://app.netlify.com/drop) |
| **Vercel** | `npx vercel` in this folder |
| **Cloudflare Pages** | Connect repo at [pages.cloudflare.com](https://pages.cloudflare.com) |

## 🔧 Run Locally

Because the camera API requires a secure context, you can't just double-click `index.html`. Use a local server:

```bash
# Python 3
python -m http.server 8080
# Then open: http://localhost:8080

# Node.js
npx serve .
# Then open the printed URL
```

## 🧠 Tech Stack

| Original (Python)         | Web Version                          |
|---------------------------|--------------------------------------|
| OpenCV (`cv2`)            | HTML5 Canvas + `getUserMedia`        |
| FER library               | [face-api.js](https://github.com/vladmandic/face-api) |
| `cv2.waitKeyEx`           | `document.addEventListener('keydown')` |
| OpenCV window             | Browser tab                          |

## 📁 File Structure

```
emotion-arcade/
└── index.html   ← entire app in one file, no build step needed
```

## ⚙️ Controls

| Key | Action |
|-----|--------|
| `E` | Easy mode |
| `H` | Hard mode |
| `Enter` | Start game / confirm name |
| `Backspace` | Delete last character |
| `R` | Play again (result screen) |
| `M` | Back to menu (result screen) |
| `Q` | Quit to menu |
| `ESC` | Back to previous screen |

## 📋 Requirements

- Modern browser (Chrome, Firefox, Edge, Safari 15+)
- Webcam
- HTTPS or localhost (required for camera access)
