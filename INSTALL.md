# 📦 Mark 2 — Installation & Setup Guide (Windows)

> Ye guide Roman Urdu + English me hai. Follow karo, step-by-step.

---

## ✅ Requirements

| Cheez | Detail |
|---|---|
| **OS** | Windows 10 / 11 |
| **Python** | 3.9 se 3.15 tak (3.11–3.13 recommended) — `python --version` se check karo |
| **Internet** | Pehli baar dependencies + Playwright browsers download honge |
| **Mic + Speakers** | Baat karne ke liye |

> Python install nahi hai? → [python.org](https://www.python.org/downloads/) se download karo aur install karte waqt **"Add Python to PATH"** tick zaroor karo.

---

## 🚀 Step 1 — Extract karo

1. `Mark-2-full.zip` download karo.
2. Desktop par **right-click → Extract All** karo.
3. Folder ka naam ho: `Desktop\Mark-2-full`

> ⚠️ Zip ko **Direct open mat karo** — pehle extract karo, warna `setup.py` nahi milega.

---

## ⚙️ Step 2 — Install dependencies

Cmd kholo aur ye chalo:

```cmd
cd %USERPROFILE%\Desktop\Mark-2-full
python setup.py
```

**Kya hota hai:**
- Sab Python packages install hote hain (`requirements.txt`)
- Playwright ke browsers (chromium + firefox) install hote hain
- End me `✅ Setup complete!` aana chahiye

> ❌ Agar `can't open file ... setup.py` aaye → matlab aap galat folder me ho. `cd` command zaroor chalao pehle.

---

## ▶️ Step 3 — Run karo

```cmd
python main.py
```

**Pehli baar:**
1. **Gemini API key** paste karne ka screen aayega — free key yahan se lo:
   👉 https://aistudio.google.com/apikey
   (Google account se sign-in → **Create API key** → copy → app me paste)
2. Key save hote hi Mark 2 online ho jayega.

---

## 🎙️ Step 4 — Baat kaise karein

| Action | Tareeqa |
|---|---|
| **Bolna shuru karo** | Seedha bolo (mic LIVE hona chahiye top bar me) |
| **Agar "soya" ho** | **"Hey Mark"** bolo ya **WAKE NOW** button dabao |
| **Mic mute/unmute** | **F4** daba kar |
| **Push-to-Talk** | ⚙ me **OFF** rakho (ON ho to sirf key dabaye rakhne par sunta hai) |
| **Sahi mic chunna** | ⚙ → **MICROPHONE** section |

**Check karo sab theek hai:**
- Top bar me `MIC · LIVE` (green) dikh raha hai? 
- Log panel me `SYS: Mark 2 online.` aaya hai?
- HUD state **LISTENING** dikha raha hai?

---

## 🐛 Troubleshooting (Aam Maslay)

### 1. `SyntaxError: invalid decimal literal`
**Fix ho chuka hai** is version me. Agar purana folder chal raha hai to:
- Purana `Mark-2-full` folder **delete** karo
- Naya zip **extract** karo, dobara `python main.py`

### 2. `Python 3.15 detected — needs at least...`
**Fix ho chuka hai** (`MAX_PY` bumped). Purana folder delete karke naya extract karo.

### 3. `can't open file 'C:\...\setup.py'`
Galat folder me ho. Pehle:
```cmd
cd %USERPROFILE%\Desktop\Mark-2-full
```

### 4. Assistant jawab nahi de raha
Ek ek kar ke check karo:
1. **API key** dali hai? (⚙ me `GEMINI API KEY` section)
2. Top bar `MIC · LIVE` hai ya `MIC · MUTED`? (F4 se unmute)
3. Log me `sleeping` likha hai? → **"Hey Mark"** bolo ya WAKE NOW dabao
4. `PUSH-TO-TALK: ON` hai? → OFF kar do
5. Sahi mic select hai? → ⚙ → MICROPHONE

### 5. Voice aati hai lekin jawab nahi
Log panel ki last lines copy-paste karo — jaise `ERR: ...` ya `SYS: ...`. Us se pata chalta hai masla kya hai.

### 6. `ModuleNotFoundError: No module named 'xyz'`
```cmd
pip install xyz
```
(alag OS ke liye kuch packages skip hote hain — ye normal hai)

---

## 📤 GitHub Par Upload (Push) Kaise Karein

Repo: **https://github.com/UzairGHat/Mark-2**

### Tareeqa (Cmd se):

```cmd
cd %USERPROFILE%\Desktop\Mark-2-full
git remote -v
git push -u origin main
```

**Authentication puche to:**
- **Username:** `UzairGHat`
- **Password:** (account password NAHI) — **Personal Access Token** dalna hai

### Token kaise banayein:
1. GitHub.com → apni profile → **Settings**
2. Bottom left → **Developer settings**
3. **Personal access tokens → Tokens (classic) → Generate new token (classic)**
4. **repo** tick karo → Generate → copy karo (sirf ek baar dikhta hai!)

### Agar `remote: Repository not found` aaye:
- URL me space NAHI, **hyphen** hota hai: `Mark-2` (Mark 2 nahi!)
- Ya repo GitHub par exist nahi karta → GitHub par naya repo banao naam **`Mark-2`** ke sath (README mat tick karo)

### Agar `rejected — non-fast-forward` ya purana content dikh raha ho:
```cmd
git push -u origin main --force
```
(Force se GitHub par purana content naye se replace ho jayega — sirf tabhi use karo jab aap chahte ho ke naya version hi upar aaye)

---

## 📁 Folder Structure (kya kya hai)

```
Mark-2-full/
├── main.py          # App start hoti hai yahan se
├── ui.py            # UI glue
├── setup.py         # Dependencies installer
├── requirements.txt # Package list
├── readme.md        # Project overview
├── INSTALL.md       # Ye guide
├── LICENSE          # CC BY-NC 4.0 (original: FatihMakes)
├── actions/         # Voice actions (open app, weather, code...)
├── core/            # Engine, tools, tasks
├── gui/             # Window, HUD, overlays
├── agents/          # Background agents
├── dashboard/       # Remote dashboard (phone se control)
├── memory/          # Config + memory
├── plugins/         # Plugins
├── providers/       # Local/other model providers
└── config/          # Default configs
```

---

## 🧹 Uninstall

Bas folder delete karo. Kuch bhi system me "install" nahi hota (sirf Python packages — unhe chahiye to):
```cmd
pip uninstall PyQt6 sounddevice google-genai playwright
```

---

**Enjoy Mark 2! 🎙️** Koi aur masla ho to error ka **exact text** copy-paste karna.
