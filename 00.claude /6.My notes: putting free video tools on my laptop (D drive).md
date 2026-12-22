# My notes: putting free video tools on my laptop (D drive)

The 4 tools:
- **FFmpeg**: cuts, joins and changes video and audio files.
- **yt-dlp**: downloads videos from YouTube and other sites.
- **Whisper**: listens to audio and writes the words down (captions).
- **HyperFrames**: turns web pages into animated video.

We set up FFmpeg first, because the other 3 tools need it.

## 🎬 How the 4 tools work together (the big picture)

```
  YouTube / my files
         │
         ▼
   ┌───────────┐   video or audio    ┌───────────┐
   │  yt-dlp   │ ──────────────────► │  FFmpeg   │  cuts, converts, joins
   └───────────┘                     └─────┬─────┘
                                           │ audio (.mp3)
                                           ▼
                                     ┌───────────┐
                                     │  Whisper  │  speech → captions (.srt)
                                     └─────┬─────┘
                                           │ words + timings
                                           ▼
   ┌──────────────────────────────────────────────┐
   │ HyperFrames: web page (text, charts, motion) │
   │   hidden Chrome takes a photo of each frame  │
   └──────────────────────┬───────────────────────┘
                          │ frames
                          ▼
                    ┌───────────┐
                    │  FFmpeg   │  joins frames + voice + captions
                    └─────┬─────┘
                          ▼
                  🎞️  final video.mp4
```
**Story:** yt-dlp is the **shopper** (brings raw material), FFmpeg is the **chef's knife** (cuts and joins anything),
Whisper is the **typist** (writes down what's said), and HyperFrames is the **film studio** (makes the moving graphics).
FFmpeg shows up twice, because almost every video job needs cutting or joining.

## ⭐ My laptop's download rules (remember these!)

| What | Where it goes on my laptop | How it goes there |
|---|---|---|
| New tools (programs) | `D:\Tools\<tool name>` (like `D:\Tools\ffmpeg`) | I unzip or put them there myself, then add the folder to Path (inside New) |
| Hugging Face AI models (Whisper and any future model) | `D:\Tools\cache\huggingface` | By itself, through the `HF_HOME` setting |
| Python package downloads (pip) | `D:\Tools\cache\pip` | By itself, through the `PIP_CACHE_DIR` setting |
| Other tool caches (yt-dlp and others) | `D:\Tools\cache` | By itself, through the `XDG_CACHE_HOME` setting |
| Python packages for one tool | A venv on D, like `D:\Tools\whisper\venv` | I make the venv on D, then `activate` it before `pip install` |
| npm / npx downloads (HyperFrames itself) | `D:\Tools\cache\npm` | By itself, through `npm_config_cache` |
| HyperFrames' hidden Chrome, fonts, etc. | `D:\Tools\cache\hyperframes` | By itself, through `HYPERFRAMES_CACHE_DIR` |
| HyperFrames' frames cache | `D:\Tools\cache\hyperframes\frames` | By itself, through `HYPERFRAMES_EXTRACT_CACHE_DIR` |
| Render scratch files (TEMP) | `D:\Temp` | Only in the render window: `set TEMP=D:\Temp` or use `hf-render.bat` |
| My videos and projects | `D:\Videos\...` | I always `cd /d D:\Videos\...` before running a tool |
| Older dev tools I had already set up | `D:\DevTools\...` (Android SDK, Gradle, pub-cache), `D:\n8n` | Through their own settings. Never touch these |

```
D:\
├── Tools\                          ← all programs live here
│   ├── ffmpeg\bin\                 (in Path)  ffmpeg.exe, ffprobe.exe
│   ├── yt-dlp\                     (in Path)  yt-dlp.exe
│   ├── shortcuts\                  (in Path)  hf-render.bat, my own .bat files
│   ├── whisper\venv\               Whisper's private room (Python 3.13)
│   └── cache\                      ← every tool's "store room"
│       ├── pip\                    PIP_CACHE_DIR
│       ├── huggingface\hub\        HF_HOME   (Whisper models, any AI model)
│       ├── npm\                    npm_config_cache (HyperFrames via npx)
│       ├── hyperframes\            HYPERFRAMES_CACHE_DIR (hidden Chrome, fonts)
│       │   └── frames\             HYPERFRAMES_EXTRACT_CACHE_DIR
│       └── yt-dlp\ ...             XDG_CACHE_HOME
├── Temp\                           render scratch (set TEMP in that window)
└── Videos\                         ← my projects and outputs
    ├── test\
    └── my-first-video\renders\
```

**Before installing anything new, I ask:** "Where will this tool keep its big files?" Then I search its guide for words like "cache", "model directory" or "environment variable" to point it at D.

My Python versions (`py -0`): 3.13 (the default, marked `*`) and 3.11, both 64-bit.

## 6 questions to ask before getting ANY new tool
1. Am I getting it from the real, official website?
2. Is it free? Can anyone see its code? (That is what "open source" means.)
3. Is my laptop strong enough for it?
4. Does it need some other tool first?
5. Where should I keep it? Big things go on D, not C.
6. How do I check that it works? (Usually you type `toolname -version`.)

## Lesson 1: check my laptop

| What to check | How | Why it matters |
|---|---|---|
| Windows version | Press `Windows + R`, type `winver`, press Enter | Some tools only work on Windows 10 or 11 |
| 64-bit or 32-bit | Settings → System → About → "System type" | Tools come in 64-bit and 32-bit. Pick the one that matches |
| RAM (memory) | Same page → "Installed RAM" | Whisper needs memory to run |
| Free space on D | File Explorer → This PC → look at D | All our tools will go here |

Another way, using the black command window (cmd). Open Start, type `cmd`, press Enter, and type:

```
systeminfo | findstr /C:"OS Name" /C:"System Type" /C:"Total Physical Memory"
```

- `systeminfo` shows everything about the laptop.
- `|` passes that long list to the next command.
- `findstr` keeps only the lines with the words we asked for.

**My laptop (Dec 19, 2026):**
- Windows 11, 64-bit
- 8 GB RAM
- Graphics card: NVIDIA MX250 (2 GB)
- D drive: 345 GB free

**Result:** all 4 tools will work. Whisper's "small" size fits my 8 GB RAM best.

## Side lesson: free tools don't always come from GitHub
- **Code** is the text that programmers write. It usually sits on GitHub.
- A **program** (a `.exe` file) is what you get after that code is built. This is what we download.
- Some tools put the ready program on GitHub (yt-dlp does this).
- Some tools send you to trusted helpers from their website. FFmpeg sends Windows users to gyan.dev.
- **Rule:** always start at the tool's official website. Click the download link it gives you. Never use random "free download" sites.

## My golden rule: everything goes on D, never C
My C drive is full. So every tool, AND every file a tool downloads later, must go on D. This applies to every future app too.

**Why tools sneak onto C:** many tools quietly save extra files (models, caches, browsers) in `C:\Users\User\...`.
A **cache** is a folder where a tool keeps downloaded files so it doesn't download them again. Caches can get very big (Whisper models are 0.5 to 3 GB).

**How we stop it:** we set a few **environment variables**. These are named settings in Windows that tools read to know where to put things.
We set them once, in the same window where we edit Path (top box → **New**, not Edit).

| Variable name | Value | What it moves to D |
|---|---|---|
| `XDG_CACHE_HOME` | `D:\Tools\cache` | Whisper models and yt-dlp's cache |
| `PIP_CACHE_DIR` | `D:\Tools\cache\pip` | Python package downloads |
| `PUPPETEER_CACHE_DIR` | `D:\Tools\cache\puppeteer` | The hidden Chrome that HyperFrames uses |
| `npm_config_cache` | `D:\Tools\cache\npm` | Node.js package downloads |

We add each one in the lesson where we need it, so it's easy to follow.

**Very important when editing that window:**
- To add a folder to Path: click the **Path** row → **Edit** → **New**. This only adds one line. Nothing else changes.
- To add a new setting: click **New** (under the top box).
- **Never** edit or delete rows that already exist, like `ANDROID_HOME`, `GRADLE_USER_HOME` or `N8N_USER_FOLDER`. Other apps use them. If you open one by mistake, click **Cancel**.

**What I already have on my laptop (seen Dec 19):**
- I already keep dev tools on D: `D:\DevTools\Android\Sdk`, `D:\DevTools\gradle`, `D:\n8n`. Good habit.
- Python 3.11 and Python 3.13 are already installed, but on C. We won't move them, since moving breaks them. Whisper's own files will go in a separate folder on D (this is called a **virtual environment**: a private box of Python packages for one project).

## Side lesson: environment variables, simply
- An **environment variable** is just a **name + a value**. Example: name `ANDROID_HOME`, value `D:\DevTools\Android\Sdk`.
  Apps read it to know "mera saaman kahan rakhna hai" (where to keep my stuff).
- **Path** is a special variable. Its value is a **list of folders**.
  When I type a command like `ffmpeg`, Windows looks ONLY in the variable named exactly `Path`.
- Two different "New" buttons:
  - **Path → Edit → New (inside)** = adds one more folder to the Path list. Use this for tools like ffmpeg and yt-dlp.
  - **New (outside, under the top box)** = makes a separate, new variable. Windows does not search it for commands.
    Use it only when a tool's guide says "set a variable called XYZ" (like `XDG_CACHE_HOME`).
- App variables like `ANDROID_HOME`, `GRADLE_USER_HOME`, `PUB_CACHE`, `N8N_USER_FOLDER` are read by their own apps, so their files stay on D. **Kabhi mat chhedo** (never touch them).
- Path works for any drive. A D drive folder in Path works just like a C drive folder.
- **Rule:** always read the tool's own guide. It tells you which kind it needs: "add to Path" or "set a variable".

**Story: the phone contacts**
Your phone has a contact called "Mom" with 2 numbers saved. Mom gets a new number.
- Right way: open "Mom" → **Edit** → add a number. Now "Mom" has 3 numbers. When you tap "Call Mom", the phone tries all of them.
- Wrong way: tap **"New contact"** and save the number as "Mom 2". Now "Call Mom" never tries that number, because it's a different contact.

`Path` is the contact "Mom". Each folder is one number.
When you type `ffmpeg`, Windows "calls Path" and checks every folder on its list.
A new outside variable is "Mom 2". Windows never checks it when you type a command.

**How Windows finds a command (diagram):**
```
 I type:  ffmpeg -version
            │
            ▼
 Is it a built-in cmd word (cd, echo, set, mkdir)? ── yes ──► run it
            │ no
            ▼
 Look in the folder I'm standing in ──── found? ──► run it
            │ not found
            ▼
 Walk through Path, top to bottom:
   C:\Python313\Scripts\     ✗
   C:\Python313\             ✗
   C:\Windows\system32\      ✗
   ...
   D:\Tools\ffmpeg\bin\      ✓ ffmpeg.exe ──► run it (stop looking)
            │ none had it
            ▼
 "'ffmpeg' is not recognized as an internal or external command"
```
- Windows stops at the **first** match. If 2 folders have the same name, the one higher in Path wins.
- `where ffmpeg` shows every match, in the order Windows would find them.

**When do I click which New?**

| Situation | Which button | Examples |
|---|---|---|
| I want to type a tool's name in cmd and have it run | **Path → Edit → New (inside)** | `D:\Tools\ffmpeg\bin`, `D:\Tools\yt-dlp` |
| A tool's guide says "set a variable called XYZ" | **New (outside)** | `PIP_CACHE_DIR`, `HF_HOME`, `XDG_CACHE_HOME`, `ANDROID_HOME` |
| I'm not sure | Read the tool's guide first. It always says which one | |

Simple test: **"I want to run it"** → inside New (Path). **"I want to tell a tool where to keep its files"** → outside New.

## Lesson 2: FFmpeg

**Where to get it:** ffmpeg.org → Download → Windows logo → "Windows builds from gyan.dev".

**Which file:** under "release builds", get `ffmpeg-release-essentials.zip` (about 113 MB).
- "release" = the stable version, not the newest test version.
- "essentials" = has all the common formats. That is enough for us.

**How to read the gyan.dev download page**
- `.zip` and `.7z` hold the same files, packed in different ways. `.7z` is smaller (35 MB), but Windows can't open it without an extra app called 7-Zip. `.zip` is bigger (113 MB), but Windows opens it by itself. **So we pick `.zip`.**
- `.ver` is a tiny file that just tells you the version number.
- `.sha256` is a "fingerprint" of the download. It lets you check that the file arrived complete and nobody changed it.
- "mirror @ github" means the same files are also kept on GitHub.

**Extra (optional): check the fingerprint.** In cmd, in your Downloads folder, type:

```
certutil -hashfile ffmpeg-release-essentials.zip SHA256
```

Then open the `.sha256` link on the website. If the two long codes match, your file is good.

**Why not use the quick installer (`winget install ffmpeg`)?**
It is faster, but it puts the files on C. We want D.

**Steps**
1. Make a folder called `D:\Tools`. All our tools will live here.
2. Right-click the zip → Extract All → choose `D:\Tools`.
3. Rename the new folder to just `ffmpeg`.
   Check that this file exists: `D:\Tools\ffmpeg\bin\ffmpeg.exe`
4. Add it to PATH (see below):
   Start → type "environment" → open "Edit environment variables for your account" →
   click `Path` in the top box → Edit → New → type `D:\Tools\ffmpeg\bin` → OK → OK → OK.
5. Close every cmd window. Open a new one and type:

```
ffmpeg -version
```

If you see "ffmpeg version 9.1...", it works.

**What is PATH?**
PATH is a list of folders that Windows remembers.
When you type `ffmpeg`, Windows looks in those folders for `ffmpeg.exe`.
If the folder is not on the list, you see this error: "'ffmpeg' is not recognized...".
A cmd window that was already open still has the old list. That is why you open a new one.

**Handy command:** `where ffmpeg` shows where Windows found the file.

**Why this way, and why not the other ways? (FFmpeg)**

| Choice I made | Why | Why not the other way |
|---|---|---|
| Got it from ffmpeg.org → gyan.dev | ffmpeg.org is the official site, and it trusts gyan.dev | Random download sites can add viruses or old versions |
| `release` build | Stable, with a version number I can name | `git` build changes every day. Good for testers, not for learning |
| `essentials` | Has every common format, and it's enough for YouTube videos | `full` is bigger and comes as `.7z`, which needs an extra app |
| `.zip` | Windows opens it by itself | `.7z` needs 7-Zip installed first |
| Unzipped by hand into `D:\Tools` | I choose the drive (D) | `winget install` is quicker, but it puts files on C |
| Renamed the folder to `ffmpeg` | Short path. Later I can swap in a new version and keep the same Path | A long name with the version number in it would mean editing Path at every update |
| Added `...\ffmpeg\bin` to Path (inside New) | I want to **run** `ffmpeg` from any folder | Outside New would make a variable that Windows never searches for commands |
| Pointed Path at `bin` | `ffmpeg.exe` lives in the `bin` folder | `D:\Tools\ffmpeg` alone doesn't work, because the exe isn't directly in it |

**My result (Dec 19):** `ffmpeg -version` printed "ffmpeg version 9.1-essentials_build" and "exit code 0". FFmpeg works!
- **Exit code 0** means "finished with no error". Any other number means something went wrong.

**Mistake I almost made:** I opened `ANDROID_HOME` instead of `Path`. I clicked Cancel, so nothing changed.
**Easy way to remember:** Path is like one contact in your phone that has many numbers saved.
"Edit" opens that contact. "New" adds one more number. The old numbers stay as they are.

## Lesson 3: yt-dlp

**What it is:** a free tool you run in cmd to download videos or just the audio from YouTube and many other sites.
**Where to get it:** its official GitHub page: github.com/yt-dlp/yt-dlp
This time the ready program IS on GitHub, in the **Releases** section (the place where a project shares finished downloads).

**What to read on that page first:**
- "Installation" part: it says Windows users should get `yt-dlp.exe`.
- "Dependencies" part: tools it needs. It needs **FFmpeg** (already done!) to join video and sound together.
  It also needs a **JavaScript runtime** (a program that can run JavaScript code) for YouTube. I already have **Node.js**, so that's covered.

**Which file:** `yt-dlp.exe` (for 64-bit Windows, like mine).
- `yt-dlp_x86.exe` is for 32-bit Windows. `yt-dlp_arm64.exe` is for ARM laptops. Not for me.

**Steps**
1. Open github.com/yt-dlp/yt-dlp. On the right side, click **Releases**, then click `yt-dlp.exe` to download it.
2. Make the folder `D:\Tools\yt-dlp` and move `yt-dlp.exe` into it.
3. Path → Edit → New → `D:\Tools\yt-dlp` → OK, OK, OK.
4. Open a new cmd and type:

```
yt-dlp --version
```

If it shows a date like `2026.12.xx`, it works. yt-dlp names its versions by date.

**Why this way, and why not the other ways? (yt-dlp)**

| Choice I made | Why | Why not the other way |
|---|---|---|
| GitHub Releases | That's where the yt-dlp team itself puts the ready program | No other official site exists. Copies elsewhere may be old or fake |
| `yt-dlp.exe` | One single file, nothing to install, and it needs no Python | `pip install yt-dlp` works too, but it ties yt-dlp to one Python setup |
| Own folder `D:\Tools\yt-dlp` | Each tool gets its own folder, so it's easy to find, update or delete | Throwing every exe into one folder gets messy |
| Path → inside New | I want to **run** `yt-dlp` from anywhere | Outside New doesn't let you run it |
| Updating later | `yt-dlp -U` updates it by itself | YouTube changes often, so an old yt-dlp stops working. Update it every few weeks |

**My result (Dec 19):** `yt-dlp --version` printed `2026.12.12`. It works!

**Mistake I made:** I double-clicked `yt-dlp.exe` and it said "Do not double-click".
That is because yt-dlp is a **command-line tool**: a program with no window or buttons. You use it only by typing in cmd.
FFmpeg, yt-dlp and Whisper are all like this.

## Lesson 4: Whisper, start to end

### The big picture (story first)
Think of Whisper as a **typist** who listens to audio and types every word.
To hire this typist on my laptop, I did 5 things:
1. **Picked the right typist** → whisper-ctranslate2 (fast, light).
2. **Told it where to keep its things** → 3 settings that point to D.
3. **Picked which Python to use** → 3.13.
4. **Gave it a private room on D** → a venv.
5. **Moved it in and tested it** → `activate`, `pip install`, then a real test.

Below, each step explains what I did, why, and why not the other way.

---

### 1) Picking the right Whisper
**What:** `whisper-ctranslate2`. Inside, it uses **faster-whisper**: the same Whisper "brain" made by OpenAI, but running on a faster engine called **CTranslate2**.

| Why this one | Why not the original `openai-whisper` |
|---|---|
| About 4 times faster on a normal laptop CPU | Slow on CPU |
| Uses less RAM (good for my 8 GB) | Uses more RAM |
| Small install (about 150 MB) | Also installs PyTorch, which is 2 GB+ |
| Same commands as original Whisper, so online guides still help | — |

**Story:** both are the same typist. The original one types with two fingers. The ctranslate2 one types with all ten.

**CPU and int8**
- **CPU** = the laptop's main chip. **GPU** = the graphics card.
- My GPU (MX250) has only 2 GB of memory. Using it also needs a big extra setup (CUDA and cuDNN, NVIDIA's GPU software). Not worth it here.
- **int8** = stores the model's numbers in a smaller, lighter form. It runs much faster on a CPU, and the quality is almost the same.

**Model size:** `tiny` < `base` < `small` < `medium` < `large`. Bigger means more accurate but slower.
`small` is the sweet spot for 8 GB RAM. It downloads once (about 0.5 GB).

---

### 2) Telling Whisper where to keep its things (3 settings, outside New)
Whisper and pip quietly save big files. By default they go to `C:\Users\User\...`, but my C is full.
So I added 3 **environment variables** (named settings) with the **outside New** button:

| Name | Value | What it holds |
|---|---|---|
| `PIP_CACHE_DIR` | `D:\Tools\cache\pip` | Packages that pip downloads |
| `HF_HOME` | `D:\Tools\cache\huggingface` | AI models from Hugging Face (Whisper's model and any future one) |
| `XDG_CACHE_HOME` | `D:\Tools\cache` | Other tools' caches (yt-dlp and more) |

**Why the outside New and not Path?**
- Path (inside New) is only for **running** programs by typing their name.
- These 3 aren't programs. They are **addresses** that tools read to know where to store files.
- **Story:** Path is the phone contact "Mom" with many numbers. These 3 are new contacts like "pip's locker" or "Hugging Face's locker". Each tool calls only its own contact.

**Why close cmd after adding them?** A cmd window reads the settings once, when it opens. Old windows don't see new settings.

---

### 3) Picking which Python
```
py -0
```
- `py` = the Python launcher, a small helper that starts the Python version I ask for.
- `-0` = list every installed Python. Mine: **3.13** (the default, marked `*`) and **3.11**.

**3.11 or 3.13?**
- The rule: pick a version **the tool supports**, not just the newest.
- New Pythons sometimes break AI tools for a few months. That's why 3.11 is the usual "safe" pick.
- I checked PyPI (the official Python package site): Whisper's heavy part `ctranslate2` 4.9.4 has ready Windows files for 3.13. **So I chose 3.13.**
- How to check this myself: pypi.org/project/<name> → "Download files" → look for `cp313` (Python 3.13) + `win_amd64` (64-bit Windows).

---

### 4) A private room for Whisper on D (venv)
```
py -3.13 -m venv D:\Tools\whisper\venv
```
- `py -3.13` = use Python 3.13.
- `-m venv` = run Python's built-in "make a virtual environment" tool.
- `D:\Tools\whisper\venv` = where to build it. **On D.**

**What is a venv?** A **virtual environment** is a private folder that holds the packages for one tool or project.

**Story: the hostel**
Python (on C) is a hostel building. Without a venv, every package I install gets dumped in the common hall. That hall is on C, and everything gets mixed up.
A venv is **my own locked room**, and this room is built on D. Whisper's stuff stays in its room. It doesn't fill C, and it doesn't clash with other projects.

```
 C:\Python313\  (the hostel building: Python itself)
     │
     │  py -3.13 -m venv D:\Tools\whisper\venv
     ▼
 D:\Tools\whisper\venv\   (Whisper's private room, on D)
 ├── Scripts\
 │   ├── activate.bat            ← "enter the room"
 │   ├── python.exe              ← the room's own python
 │   ├── pip.exe                 ← installs INTO this room
 │   └── whisper-ctranslate2.exe ← the tool itself
 └── Lib\site-packages\          ← everything pip installed
     ├── faster_whisper\  ctranslate2\  onnxruntime\  av\  ...

 Before activate:   C:\Users\User>          pip → shared Python (C)
 After activate:    (venv) C:\Users\User>   pip → this room (D)
```

| Why a venv | Why not just `pip install` without one |
|---|---|
| All packages go on D | They'd go into Python's folder on C |
| Whisper's packages can't break other projects | Different tools may need different versions of the same package, and they would clash |
| To remove Whisper, just delete the folder | Cleaning up a shared Python is messy |

**Why leave Python itself on C?** It's already installed, and moving an installed Python breaks it. Only the small Python program stays on C. All the heavy stuff is on D.

---

### 5a) Entering the room: activate
```
D:\Tools\whisper\venv\Scripts\activate
```
- After this, the line starts with **`(venv)`**. That means "I'm inside Whisper's room".
- Now `python` and `pip` mean the room's own copies, so whatever I install goes into the room on D.
- `deactivate` = leave the room.

### 5b) Moving Whisper in: pip install
```
pip install whisper-ctranslate2
```
- **pip** = Python's package downloader. It gets packages from pypi.org.
- It also installs everything Whisper needs (faster-whisper, ctranslate2, onnxruntime, av and more). These are called **dependencies**.
- **"Using cached ..."** = pip found that file in my pip cache on D and didn't download it again. **This proves `PIP_CACHE_DIR` works.**
- **"Successfully installed ..."** = done. Mine: whisper-ctranslate2 0.5.9, faster-whisper 1.2.1, ctranslate2 4.9.4, onnxruntime 1.32.0.
- "[notice] A new release of pip is available" = only a reminder. Safe to ignore.

---

### 5c) The real test

**Step 1: stand in a work folder on D**
```
mkdir D:\Videos\test
cd /d D:\Videos\test
```
- `mkdir` = make a folder. `cd` = go into a folder.
- `/d` = also switch the drive (C → D). Without it, `cd` won't move me to another drive.
- **Why:** tools save their output in the folder I'm standing in. cmd starts in `C:\Users\User`, so without this, files land on C.

**Step 2: get audio with yt-dlp** ✅ worked, gave me `test.mp3`
```
yt-dlp --js-runtimes node -x --audio-format mp3 -o "test.%(ext)s" "YOUTUBE-LINK"
```
| Part | Meaning |
|---|---|
| `--js-runtimes node` | YouTube hides its video links behind small JavaScript puzzles. yt-dlp needs a JavaScript program to solve them. By default it only looks for one called Deno. I have **Node.js**, so I tell it to use node |
| `-x` | e**x**tract audio only, with no video |
| `--audio-format mp3` | Save as mp3. **FFmpeg** does this conversion behind the scenes |
| `-o "test.%(ext)s"` | **O**utput name: `test` + the right file ending → `test.mp3` |
| `"YOUTUBE-LINK"` | The video. Keep it in quotes, because links have symbols like `&` that cmd would misread |

**Step 3: make captions with Whisper** (make sure `(venv)` is showing)
```
whisper-ctranslate2 test.mp3 --model small --device cpu --compute_type int8 --output_format srt
```
| Part | Meaning |
|---|---|
| `test.mp3` | The audio to listen to |
| `--model small` | Model size that suits 8 GB RAM |
| `--device cpu` | Use the main chip, not the graphics card |
| `--compute_type int8` | The light, fast mode for CPUs |
| `--output_format srt` | Make `test.srt`, a caption file with timings that YouTube and video editors understand |
| (optional) `--language en` or `--language hi` | Skip auto-detect and tell it the language |

The first run is slow, because it downloads the model once (about 0.5 GB). After that, it starts quickly.

**Step 4: check where the model went**
`D:\Tools\cache\huggingface\hub\models--Systran--faster-whisper-small` should be there. **This proves `HF_HOME` works.**

---

### ⚠️ Lesson learned: my first Whisper run put the model on C!
**What happened:** the model went to `C:\Users\User\.cache\huggingface\hub` instead of D.
**Why:** I used the **same old cmd window** that was open before I added the 3 settings.
A cmd window reads the settings **only once, when it opens**. My old window never knew about `HF_HOME`, so Hugging Face used its default place on C.
pip in that same window also used its default cache on C (`C:\Users\User\AppData\Local\pip\cache`).

**Story:** it's like changing your home address but still reading yesterday's newspaper. The old paper still shows the old address.

**🔑 Rule: after adding or changing ANY environment variable, close every cmd window and open a new one.**

**How to check that a window has the new settings:**
```
echo %HF_HOME%
echo %PIP_CACHE_DIR%
```
- `echo` = print. `%NAME%` = "the value of this variable".
- Good: it prints `D:\Tools\cache\huggingface`.
- Bad: it prints `%HF_HOME%` as plain text. That means this window doesn't know the variable, so open a new window or check the spelling.
- `pip cache dir` (inside the venv) also shows where pip's cache is.

**How I fixed it (in a NEW cmd window):**
1. Check with the 2 `echo` lines above.
2. Move the model instead of downloading it again. In File Explorer, cut the `hub` folder from `C:\Users\User\.cache\huggingface\`
   and paste it into `D:\Tools\cache\huggingface\`. Then delete the empty `C:\Users\User\.cache\huggingface` folder.
3. Delete pip's old cache on C: `C:\Users\User\AppData\Local\pip\cache`. It's only spare copies of downloads, so deleting it is safe.
4. Run Whisper again from the new window (activate first). Check that no `C:\Users\...` path shows up in the messages.

**The warnings on screen, explained:**
- "cache-system uses symlinks ... your machine does not support them" = Hugging Face likes to use **symlinks** (shortcuts between files) to save space. Normal Windows doesn't allow them without "Developer Mode". It still works, it just uses a bit more space.
  To hide this warning: outside New → `HF_HUB_DISABLE_SYMLINKS_WARNING` = `1`.
- "You are sending unauthenticated requests ... set a HF_TOKEN" = I'm downloading without logging in to Hugging Face. That's fine for free public models. A token only makes downloads faster.
- "Detected language 'Hindi' with probability 0.99" = Whisper is 99% sure the audio is Hindi. Next time I can add `--language hi` to skip this check.

### Better Hindi / Hinglish captions (my second run)
**What went wrong in run 1 (Hinglish Marvel video):**
- 0:00–0:30 showed "दि दि दि..." again and again. The video starts with music, and Whisper "imagines" words when there's no speech. This is called a **hallucination**.
- Many Hindi words came out wrong, because the `small` model is weak at Hindi.
- Some letters looked broken. That's partly **cmd's font**, which draws Hindi badly. Open the `.srt` file in **Notepad** to see the real text.

**Better command:**
```
whisper-ctranslate2 test.mp3 --model large-v3-turbo --device cpu --compute_type int8 --language hi --vad_filter True --output_format srt
```
| New part | Meaning | Why |
|---|---|---|
| `--model large-v3-turbo` | A newer, much smarter model. It's a trimmed version of the biggest Whisper | Much better at Hindi than `small`, and faster than `medium` |
| `--language hi` | Tell it the audio is Hindi | Skips guessing, and stops it from switching scripts randomly |
| `--vad_filter True` | **VAD** = Voice Activity Detection. It skips parts with no talking (music, silence) | Stops the "दि दि दि" hallucination |

**Honest cost on my laptop (i5-10210U, 8 GB RAM, CPU only):**
- `large-v3-turbo` downloads once (about 1.6 GB, goes to D) and uses about 2 GB RAM while running.
- Speed is roughly **1 to 3 minutes of waiting per 1 minute of audio**. So a 10-minute video ≈ 10–30 minutes. That's an estimate, so I'll time my own run.
- `small` is about 3 times faster but makes more mistakes. Use `small` for quick checks and `large-v3-turbo` for final captions.
- `medium` is slower than turbo AND not better, so I skip it.
- Close Chrome and other heavy apps while it runs.

**Hinglish note:** with `--language hi`, English words often come out in Hindi letters. If I want everything in English, use `--task translate` (it translates the speech into English captions).

**My result for run 2 (Dec 19):** ✅ The model went to `D:\Tools\cache\huggingface\hub\models--mobiuslabsgmbh--faster-whisper-large-v3-turbo` (on D!).
Hindi was detected at 1.0 (100% sure), the Hinglish came out clean, and there were no "दि दि" hallucinations.
I stopped it with **Ctrl + C** (that stops any command in cmd). Note: the `.srt` file is only written when the run **finishes**, so stopping early means no file.

**How to check a model went to D:** open `D:\Tools\cache\huggingface\hub`. Each model is a folder named `models--<maker>--<model name>`.
Also, the warning messages show the path they use. If they say `D:\Tools\...` and not `C:\Users\...`, all is good.

---

### Using Whisper later without "activate"
**Way 1 (simple):** type the full path to the program:
```
D:\Tools\whisper\venv\Scripts\whisper-ctranslate2.exe test.mp3 --model small --output_format srt
```
**Way 2 (shortcut, optional):** make a folder `D:\Tools\shortcuts` with a file `whisper.bat` that holds this one line:
```
@"D:\Tools\whisper\venv\Scripts\whisper-ctranslate2.exe" %*
```
Add `D:\Tools\shortcuts` to Path (inside New, because I want to **run** it). Now `whisper test.mp3 ...` works from any folder.
- `@` = don't print the command itself.
- `%*` = pass along everything I typed after the word `whisper`.

**Why not put `D:\Tools\whisper\venv\Scripts` in Path directly?** That folder has its own `python.exe` and `pip.exe`.
They would hide my normal Python and pip, and every `pip install` anywhere would go into Whisper's room by mistake.
**Story:** it's like giving Whisper's room key to the whole hostel. Everyone's stuff would end up in that one room.

---

### Whisper summary in 5 lines
1. Tool: whisper-ctranslate2 (fast Whisper), on CPU, int8, model `small`.
2. Big files go to D through `PIP_CACHE_DIR`, `HF_HOME`, `XDG_CACHE_HOME` (outside New).
3. Python 3.13, checked on PyPI first.
4. Private room: `D:\Tools\whisper\venv` → `activate` → `pip install whisper-ctranslate2`.
5. Always `cd /d` to a D folder before running tools.


## Lesson 5: HyperFrames (turns web pages into animated video)

### The big picture (story first)
HyperFrames is like a **film studio that films a web page**.
I (or Claude) write a web page with moving text, charts and pictures, using HTML, CSS and JavaScript.
HyperFrames opens it in a hidden Chrome browser, takes a photo of every frame, and gives the photos to **FFmpeg**, which joins them into an MP4.
So it needs 3 helpers:
1. **Node.js**: the engine that runs JavaScript programs on my laptop (outside the browser). HyperFrames is written in JavaScript.
2. **A hidden Chrome**: the "camera". HyperFrames downloads its own copy the first time.
3. **FFmpeg**: the "editor" that joins the frames. ✅ Already done in Lesson 2.

**Where it comes from:** github.com/heygen-com/hyperframes (made by HeyGen, free and open source under the Apache 2.0 licence).
**What the README says I need:** "Node.js 22.19+ and FFmpeg". `22.19+` means version 22.19 or newer.

**npm and npx (new words):**
- **npm** = Node's package downloader, like pip for Python. It comes with Node.js.
- **npx** = "download (if needed) and run" a Node tool in one go. `npx hyperframes ...` runs HyperFrames without installing it globally.

### Step 1: check Node and npm
```
node -v
npm -v
```
- `-v` = show the version.
- `node -v` must show **v22.19.0 or higher** (for example v22.20.0 or v24.x). If it's lower, I update Node first.
- `npm -v` just has to print a number.

### Step 2: keep HyperFrames' big downloads on D (outside New)
By default, these go to C:
- npm's download cache → `C:\Users\User\AppData\Local\npm-cache`
- HyperFrames' hidden Chrome, fonts and other files → `C:\Users\User\.cache\hyperframes`

I checked HyperFrames' own code: it reads a setting called `HYPERFRAMES_CACHE_DIR`. (It does NOT use `XDG_CACHE_HOME`, so I need this separate one.)

Add with **outside New** (they tell tools **where to keep files**, so they're not for Path):

| Variable name | Value | What it holds |
|---|---|---|
| `npm_config_cache` | `D:\Tools\cache\npm` | Everything npm and npx download |
| `HYPERFRAMES_CACHE_DIR` | `D:\Tools\cache\hyperframes` | The hidden Chrome (about 150–300 MB), fonts and HyperFrames' other files |

**Why `npm_config_cache` works:** npm reads any setting named `npm_config_<something>` as its own setting. So this one means "npm's `cache` setting = this folder".
**Why not `npm config set cache ...`?** That also works (it saves the setting in a small file called `.npmrc`). I used a variable to keep everything in one place: the environment variables window.

**Then (lesson learned!): close every cmd and open a new one.** Check:
```
echo %npm_config_cache%
echo %HYPERFRAMES_CACHE_DIR%
npm config get cache
```
All 3 should show D paths.

**My result (Dec 19):** Node **v22.19.0** (exactly the minimum, so OK), npm **10.9.3**, and `HYPERFRAMES_CACHE_DIR` shows `D:\Tools\cache\hyperframes`. ✅

### Step 3: run HyperFrames with npx (no global install)
**Why npx and not `npm install -g hyperframes`?**

| npx (my choice) | `npm install -g` (global install) |
|---|---|
| Downloads into npm's cache, which is now on D | Puts files in `C:\Users\User\AppData\Roaming\npm`, on C |
| `npx hyperframes@latest` always gets the newest version | I'd have to remember to update it myself |
| Each video project can use its own version | One version for everything |

**Story:** npx is like ordering food delivery. It shows up when you call for it, and you don't keep a full kitchen at home.

**a) Go to my video folder and check the version**
```
cd /d D:\Videos
npx hyperframes@latest --version
```
- The first time, npx asks "Need to install the following packages... Ok to proceed? (y)". Type `y` and press Enter.
- `@latest` = get the newest version. Mine on Dec 19, 2026 should be about 0.10.5x.

**b) Health check**
```
npx hyperframes doctor
```
- **doctor** checks that everything HyperFrames needs is ready (Node, FFmpeg, Chrome). It's like a check-up before work.
- If it says Chrome is missing, run `npx hyperframes browser ensure`. That downloads the hidden Chrome into `D:\Tools\cache\hyperframes`.

**c) Make a sample project**
```
npx hyperframes init my-first-video --example warm-grain --skip-skills
```
- `init` = create a new video project folder (here, `D:\Videos\my-first-video`).
- `--example warm-grain` = start from a ready-made sample design called "warm-grain", so there's something to see.
- `--skip-skills` = don't install AI skills for Claude Code yet. We'll do that later, when I set up Claude Code.
- **Surprise:** after `init`, a web page opened by itself. That's the **studio preview**: HyperFrames' editor in my browser, where I can watch the sample play. (I checked the code: `init` always opens it at the end.)
  While the preview runs, that cmd window stays busy (it's acting as a small local web server). Press **Ctrl + C** to stop it, then carry on with the next commands.
  To skip the auto-preview next time: add `--non-interactive` to the init command.

**d) Render it into an MP4**
```
cd my-first-video
npx hyperframes render
```
- **render** = actually make the video: open the page in hidden Chrome → photograph every frame → FFmpeg joins them.
- The video is saved in `D:\Videos\my-first-video\renders\` with a name like `my-first-video_2026-12-19_....mp4`.
- My laptop has a weak GPU, so a short sample may take 1–3 minutes. That's normal.

**e) Look at it live (optional)**
```
npx hyperframes preview
```
- Opens the video in my normal browser, where I can play it and see changes live. Press **Ctrl + C** in cmd to stop it.

### What `doctor` told me (Dec 19), and how I fixed it
- Version 0.10.52 ✅, Node ✅, FFmpeg + FFprobe found at `D:\Tools\ffmpeg\bin` ✅, 351 GB free on D ✅
- `CLI binary ... D:\Tools\cache\npm\_npx\...` ✅ This proves npx downloads now go to D.
- `Chrome: Not downloaded yet` → it downloads on the first render, into `D:\Tools\cache\hyperframes` (because of `HYPERFRAMES_CACHE_DIR`).
- ✗ **Memory: 1.3 GB available** → too many apps were open. Close Chrome tabs and other apps before rendering.
- ⚠️ **Frames cache: `C:\Users\User\AppData\Local\Temp\...`** → this breaks my D-only rule!
- `!` whisper-cpp, Kokoro, MusicGen, Docker = **optional extras**. I don't need them now. (I already have my own Whisper.)
- The telemetry message = HyperFrames sends anonymous usage stats. To turn it off: `npx hyperframes telemetry disable` (optional).

**What is the "frames cache" and the TEMP folder?**
While rendering, HyperFrames saves thousands of picture files (frames), then FFmpeg joins them.
A 10-minute video can need **many GB** of these temporary pictures.
By default they go to Windows' **TEMP folder** (a scratch-paper folder for every app), and mine is on C.

I checked HyperFrames' code:
- `HYPERFRAMES_EXTRACT_CACHE_DIR` moves the **frames cache**.
- But the render's own **work folder** (`hf-render-...`) always uses Windows' TEMP folder. No HyperFrames setting changes it.
So I needed both fixes:

| Fix | How | Why |
|---|---|---|
| `HYPERFRAMES_EXTRACT_CACHE_DIR` = `D:\Tools\cache\hyperframes\frames` | **outside New** (a new setting) | Moves the frames cache to D |
| TEMP and TMP → `D:\Temp` | `set` in the render window, or `hf-render.bat` (see below) | Moves the render's scratch work to D, for that window only |

**What I actually chose: change TEMP only inside the render window (not forever).**
I didn't want to change Windows' TEMP for every app forever. So instead, in the cmd window where I render, I type:
```
set TEMP=D:\Temp
set TMP=D:\Temp
```
- `set NAME=value` changes a variable **only in this one cmd window**, until I close it. Nothing else on the laptop changes.
- Every program started from that window (HyperFrames, Chrome, FFmpeg) uses `D:\Temp` for scratch work.
- I made the folder `D:\Temp` first.

**Even easier: a launcher file `hf-render.bat`** (in my notes folder)
```
@echo off
set "TEMP=D:\Temp"
set "TMP=D:\Temp"
if not exist "D:\Temp" mkdir "D:\Temp"
npx hyperframes render %*
```
- A `.bat` file = a list of cmd commands saved in a file. Running it runs them all in order.
- `@echo off` = don't print each command as it runs.
- `if not exist ... mkdir ...` = make `D:\Temp` if it's missing.
- `%*` = pass along anything I type after `hf-render` (like `-o myvideo.mp4`).
- Put it in `D:\Tools\shortcuts` and add that folder to Path (inside New). Then, inside any video project folder, just type `hf-render`.

| Way | What changes | Good for |
|---|---|---|
| `set TEMP=...` in the window / `hf-render.bat` (**my choice**) | Only that one window | Keeping Windows normal, with renders on D |
| Edit the TEMP/TMP rows in environment variables | Every app, forever | People whose C is always full (option for later) |

**Story:** instead of moving everyone's rough-work notebook to the big desk, I only take my own notebook there when I'm making a video.

**Check (in a new cmd):**
```
echo %TEMP%
npx hyperframes doctor
```
After `set TEMP=D:\Temp`, `%TEMP%` should print `D:\Temp` (only in that window). Doctor's "Frames cache" line should show `D:\Tools\cache\hyperframes\frames`.

### My result (Dec 19): first HyperFrames video! 🎉
```
100% Render complete
D:\Videos\my-first-video\renders\my-first-video_2026-12-19_21-49-33.mp4
4.6 MB · 10.0s video · rendered in 1m 2.9s
```
- `Browser: cache` = it used the hidden Chrome saved in my HyperFrames cache on D.
- "Lint: 0 errors, 1 warning" = HyperFrames checked the project for mistakes before rendering. **Lint** = an automatic mistake-checker for code. Warnings don't stop the render.
- "[Browser:WARN] GSAP target #a-roll not found" = the sample design looks for a video part called `#a-roll` that isn't in this sample. **GSAP** is the animation library it uses. Harmless here.
- The time breakdown says most of the time went to "capture" (taking a photo of every frame) at 49.5 s.

**Honest speed on my laptop:** about **6 seconds of waiting per 1 second of video**.
So a 1-minute clip ≈ 6 minutes, and 10 minutes of pure graphics ≈ 1 hour. Tips:
- Render in parts (one scene at a time), so each piece is quick and easy to redo.
- Close Chrome and other apps while rendering (doctor showed only 1.3 GB of free memory).
- Test with a lower resolution first, then do the final render at full quality.

**Story: the film studio**
HyperFrames is a film studio. The web page is the stage, GSAP moves the actors (text, charts), the hidden Chrome is the camera that clicks one photo per frame, and FFmpeg is the editor who glues the photos into a film.

```
 index.html + CSS + GSAP animation      (the stage + actors)
            │
            ▼
 hidden Chrome opens it, jumps to frame 1, 2, 3 ... 300   (10 s × 30 fps)
            │  📸 one photo per frame  → D:\Temp (scratch)
            ▼
 FFmpeg glues the photos (+ audio) together
            │
            ▼
 renders\my-first-video_<date>.mp4
```

**What is Studio (the page that opened at `localhost:3002`)?**
- **localhost** = my own laptop acting as a tiny website. `3002` is the "door number" (port) it uses.
- Studio is HyperFrames' editor in the browser. I can play the video, scrub through it, and see changes live as I edit the files.
- It only works while that cmd window is running. **Ctrl + C** stops it.
- Start it again any time from inside a project folder: `npx hyperframes preview`.
- The "HyperFrames desktop app / Framey" link at the end of the render is HeyGen's optional app (it has a free plan with limits). I don't need it, because I'll use Claude for that part.

---

# ✅ All 4 tools are done!

| Tool | Version (Dec 19, 2026) | Where it lives | Check command |
|---|---|---|---|
| FFmpeg | 9.1 essentials | `D:\Tools\ffmpeg\bin` (in Path) | `ffmpeg -version` |
| yt-dlp | 2026.12.12 | `D:\Tools\yt-dlp` (in Path) | `yt-dlp --version` |
| Whisper (whisper-ctranslate2) | 0.5.9 | `D:\Tools\whisper\venv` (Python 3.13 venv) | `whisper-ctranslate2 --help` (after activate) |
| HyperFrames | 0.10.52 | Runs with npx, cached in `D:\Tools\cache\npm` | `npx hyperframes doctor` |
| Node.js (helper) | v22.19.0 | Already installed | `node -v` |

## 📋 Daily-use cheat sheet

**Always first:** open a NEW cmd, then go to a folder on D:
```
cd /d D:\Videos\my-project
```

**Download a YouTube video (best quality, mp4):**
```
yt-dlp --js-runtimes node -f "bv*+ba/b" --merge-output-format mp4 -o "%(title)s.%(ext)s" "LINK"
```
- `-f "bv*+ba/b"` = best video + best audio (or the best single file).
- `--merge-output-format mp4` = FFmpeg joins them into one mp4.
- `-o "%(title)s.%(ext)s"` = name the file after the video's title.

**Download only the audio (mp3):**
```
yt-dlp --js-runtimes node -x --audio-format mp3 -o "%(title)s.%(ext)s" "LINK"
```

**Update yt-dlp (do this when YouTube downloads start failing):**
```
yt-dlp -U
```

**Make captions with Whisper (Hindi/Hinglish):**
```
D:\Tools\whisper\venv\Scripts\activate
whisper-ctranslate2 audio.mp3 --model large-v3-turbo --device cpu --compute_type int8 --language hi --vad_filter True --output_format srt
```
- Quick test instead: `--model small`.
- English captions from Hindi speech: add `--task translate`.
- English audio: `--language en`.

**Useful FFmpeg one-liners:**
```
ffmpeg -i input.mov -c:v libx264 -crf 23 -c:a aac output.mp4
ffmpeg -i video.mp4 -ss 00:01:00 -to 00:01:30 -c copy clip.mp4
ffmpeg -i video.mp4 -vf subtitles=video.srt with-captions.mp4
ffmpeg -i video.mp4 -vn -c:a mp3 audio.mp3
```
1. Convert any video to a normal mp4. `-crf 23` = quality (lower number = better quality, bigger file).
2. Cut from 1:00 to 1:30 without re-encoding (`-c copy` = copy as-is, so it's very fast).
3. Burn captions into the video.
4. Pull out only the audio. `-vn` = no video.

**HyperFrames:**
```
npx hyperframes init my-video --non-interactive --skip-skills
cd my-video
npx hyperframes preview
hf-render
```
- `preview` = watch it live in the browser (Ctrl + C to stop).
- `hf-render` = my launcher (sets TEMP to D, then renders). Without it:
  `set TEMP=D:\Temp` → `set TMP=D:\Temp` → `npx hyperframes render`
- Health check any time: `npx hyperframes doctor`

**Setting up `hf-render.bat` (one time):**
1. Make the folder `D:\Tools\shortcuts`.
2. Put `hf-render.bat` (from my notes folder) in it.
3. Path → Edit → New → `D:\Tools\shortcuts` → OK, OK, OK.
4. New cmd → go into a project folder → type `hf-render`.

**My result (Dec 19):** I made `hf-render.bat` myself in Notepad, put it in `D:\Tools\shortcuts`, and added that folder to Path.
Then `hf-render` inside `D:\Videos\my-first-video` rendered the video (10 s video in 1m 4s). ✅

**Notepad trick: how to save a `.bat` (or any non-.txt) file**
1. Open Notepad and paste the lines.
2. File → Save As → set **"Save as type" to "All files (\*.\*)"**.
3. Type the full name with its ending: `hf-render.bat`.
- **Why:** if "Save as type" stays on "Text Documents", Notepad secretly saves `hf-render.bat.txt`, and Windows treats it as a text file, not a program.
- **Tip:** turn on File Explorer → View → Show → **File name extensions**, so you always see the real ending (.txt, .bat, .md).

**The `D:\Tools\shortcuts` folder:** my own folder for small launcher files (`.bat`). It's in Path, so anything I put there can be typed as a command from anywhere.
Later I can add more launchers here, like `whisper.bat` (see Lesson 4).

## 🧹 Keeping D tidy later
- Old AI models: delete folders in `D:\Tools\cache\huggingface\hub` that you don't use. They download again if needed.
- npm cache: `npm cache clean --force`.
- pip cache (inside the venv): `pip cache purge`.
- Old renders and scratch files: empty `D:\Temp` and old `renders` folders now and then.

## 🧠 What I learned (the big lessons)
1. Always start from the **official site** or official GitHub, and read "Installation" and "Requirements" first.
2. Check my laptop can run it (`doctor`-style checks, versions, RAM).
3. **Path** (inside New) = to **run** a tool. **Named variables** (outside New) = to tell a tool **where to keep files**.
4. Tools hide big files in caches on C. Find each tool's cache setting and point it at D.
5. After changing variables, **open a new cmd**.
6. Always `cd /d` to a D folder before running a tool, because output lands where I'm standing.
7. Pick versions a tool **supports** (check PyPI files like `cp313 win_amd64`), not just the newest.
8. Use a **venv** for Python tools, so each tool gets its own room.
9. Read warnings. Most are harmless, but some (like a C path showing up) tell you something is wrong.

---

# ⚡ Make your own shortcut commands (.bat files)

### What is a shortcut command?
A `.bat` file (a **batch file**) is a plain text file with cmd commands in it, one per line.
When I type its name, cmd runs all the lines in order, as if I had typed them myself.
If it's in a folder that's on Path (my `D:\Tools\shortcuts`), I can run it from **any** folder.

**Story: the speed-dial button**
Calling Mom means unlocking the phone, opening contacts, searching "Mom" and tapping call. That's 4 steps, every day.
Speed-dial makes it **one** button. A `.bat` shortcut is speed-dial for cmd:
one short word instead of a long command I'd have to remember and type perfectly.

```
 I type:   cap test.mp3
             │
             ▼
 Windows walks through Path ──► finds D:\Tools\shortcuts\cap.bat
             │
             ▼
 cmd reads cap.bat line by line and runs:
   "D:\Tools\whisper\venv\Scripts\whisper-ctranslate2.exe" --model large-v3-turbo ... test.mp3
             │
             ▼
 test.srt appears in the folder I'm standing in
```

### When should I make one?
✅ **Make a shortcut when:**
- I type the **same long command** (or the same 2+ lines) again and again.
- The command has many flags I keep forgetting (like my Whisper Hindi settings).
- I need a **setup step first** every time (like `set TEMP=D:\Temp` before rendering).
- A mistake would be annoying (like forgetting `cd /d` and saving files on C).

❌ **Don't make one when:**
- I'll only run it once or twice. Just type it.
- The flags change a lot every time, so a shortcut wouldn't save anything.
- The name would **clash** with a real command. Never name one `ffmpeg.bat`, `python.bat`, `pip.bat`, `cd.bat` or `node.bat`.
  Check first: `where cap`. If it prints "Could not find files", the name is free.
- It would hold **passwords or API keys**. A `.bat` file is plain text, so anyone can read it.

### How to make one (every time)
1. Open **Notepad** and type the lines.
2. File → Save As → **Save as type: All files (\*.\*)**.
3. Go to `D:\Tools\shortcuts` and name it `<shortname>.bat` (short, lowercase, no spaces).
4. Open a **new** cmd and test it.
5. To change it later: right-click the file → **Edit** (or "Edit in Notepad").

`D:\Tools\shortcuts` is already on Path, so there's no need to touch environment variables again.

### The special symbols, explained

| Symbol | Meaning | Example |
|---|---|---|
| `@echo off` | Don't print each command as it runs. Keeps the screen clean | Always the first line |
| `rem` | A comment, a note to myself. cmd ignores it | `rem makes Hindi captions` |
| `%*` | **Everything** I typed after the shortcut name | `cap test.mp3 --language en` → `%*` = `test.mp3 --language en` |
| `%1`, `%2` | Only the 1st word, or only the 2nd word | `cap test.mp3` → `%1` = `test.mp3` |
| `%~1` | The 1st word with any quotes removed | Handy for file names with spaces |
| `%~n1` | The 1st word's **name only**, without the ending | `%1` = `talk.mov` → `%~n1` = `talk` |
| `%%` | One real `%` sign. Inside a .bat, `%` is special, so I write it **twice** | yt-dlp's `%(title)s` becomes `%%(title)s` |
| `set "X=..."` | Set a variable for this window only | `set "TEMP=D:\Temp"` |
| `if "%~1"=="" (...)` | "If I typed nothing after the name, do this" | Show a help line |
| `exit /b 1` | Stop the shortcut here (`1` = "ended with a problem") | After the help line |
| `call` | Run another .bat or .cmd and **come back** afterwards | `call npx ...` when more lines follow |

**Watch out for `%%`:** in cmd I type `%(title)s`, but inside a `.bat` I must write `%%(title)s`.
That's the #1 shortcut mistake.

### My shortcuts (ready to copy)

**1) `hf-render.bat`: render HyperFrames with scratch files on D** ✅ already made
```bat
@echo off
rem Render a HyperFrames video with temp files on D (not C).
set "TEMP=D:\Temp"
set "TMP=D:\Temp"
if not exist "D:\Temp" mkdir "D:\Temp"
npx hyperframes render %*
```
Line by line:
- `@echo off` → keep the screen clean.
- `set "TEMP=D:\Temp"` and `set "TMP=D:\Temp"` → in this window only, scratch files go to D.
- `if not exist ... mkdir ...` → make `D:\Temp` if it's missing, so nothing fails.
- `npx hyperframes render %*` → render, passing along anything extra. For example, `hf-render -o test.mp4` saves as `test.mp4`.

Use: `cd /d D:\Videos\my-first-video` → `hf-render`

**2) `cap.bat`: Hindi/Hinglish captions in one word**
```bat
@echo off
rem Make captions (.srt) with my best Whisper settings.
rem Usage:  cap audio.mp3            (Hindi)
rem         cap audio.mp3 --language en   (English)
if "%~1"=="" (echo Usage: cap audio.mp3 [extra options] & exit /b 1)
"D:\Tools\whisper\venv\Scripts\whisper-ctranslate2.exe" --model large-v3-turbo --device cpu --compute_type int8 --language hi --vad_filter True --output_format srt %*
```
- It runs the Whisper program straight from its room by its full path, so **no `activate` is needed**.
- My usual settings come first. `%*` comes last, so anything I add **wins**.
  For example, `cap talk.mp3 --language en` replaces `hi` with `en`, and `cap talk.mp3 --model small` gives a quick test.
- The `if` line shows a help message if I forget the file name.

**3) `ytaudio.bat`: grab just the audio from a link**
```bat
@echo off
rem Download only the audio as mp3, named after the video title.
if "%~1"=="" (echo Usage: ytaudio "YOUTUBE-LINK" & exit /b 1)
yt-dlp --js-runtimes node -x --audio-format mp3 -o "%%(title)s.%%(ext)s" %*
```
- Notice the `%%`: in cmd it would be `%(title)s`.
- Use: `cd /d D:\Videos\test` → `ytaudio "https://youtu.be/..."`

**4) `ytvideo.bat`: download the best-quality mp4**
```bat
@echo off
rem Download the best video + audio and join them into one mp4.
if "%~1"=="" (echo Usage: ytvideo "YOUTUBE-LINK" & exit /b 1)
yt-dlp --js-runtimes node -f "bv*+ba/b" --merge-output-format mp4 -o "%%(title)s.%%(ext)s" %*
```

**5) `tomp4.bat`: turn any video (mov, mkv, webm) into a normal mp4**
```bat
@echo off
rem Convert a video into a normal mp4 that plays everywhere.
rem Usage: tomp4 myclip.mov   ->  myclip_fixed.mp4
if "%~1"=="" (echo Usage: tomp4 videofile & exit /b 1)
ffmpeg -i "%~1" -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 192k "%~n1_fixed.mp4"
```
- `"%~1"` = the file I gave (quotes keep spaces safe).
- `"%~n1_fixed.mp4"` = same name + `_fixed.mp4`, so the original file is never overwritten.
- `-preset medium` = a balance of speed and file size. `-b:a 192k` = good audio quality.

**6) `vids.bat`: jump to my videos folder (and never land on C by mistake)**
```bat
@echo off
rem Go to D:\Videos, or to a project inside it.
rem Usage: vids            ->  D:\Videos
rem        vids my-first-video  ->  D:\Videos\my-first-video
cd /d "D:\Videos\%~1"
```
- This works because a `.bat` runs **inside my current cmd window**, so its `cd` really moves me.

### Test checklist for a new shortcut
1. `where <name>` → it shows `D:\Tools\shortcuts\<name>.bat`, and it's the **first** line.
2. Run it with no file → it shows the "Usage" help line.
3. Run it on a small test file → check the output appears in the folder I'm standing in.
4. If it says "not recognized": open a **new** cmd, and check the file is really `.bat` (not `.bat.txt`).

```
 D:\Tools\shortcuts\
 ├── hf-render.bat   → render video, scratch on D
 ├── cap.bat         → captions (Hindi by default)
 ├── ytaudio.bat     → audio from a link
 ├── ytvideo.bat     → best mp4 from a link
 ├── tomp4.bat       → convert any video to mp4
 └── vids.bat        → jump to D:\Videos\<project>
```

---

# 🗺️ Next: my video workspace plan (for Claude Code)

**Idea:** one reusable workspace folder on D that I open in VS Code with Claude Code. Every video project reuses the same setup.

```
D:\Videos\workspace\
├── reference\        style samples, ThinkSchool frames, scripts I like
├── footage\          the 13 s presenter clip, voice samples, B-roll
├── output\           final renders and captions
├── architecture\     plans: scene plans, the pipeline, decisions
├── .claude\
│   └── skills\
│       └── <skill-name>\SKILL.md     one folder per skill
├── CLAUDE.md         instructions that Claude Code reads automatically
├── AGENTS.md         the same instructions for other AI tools (like Antigravity)
└── .gitignore        tells git to skip big media files
```

**What each special file is:**
- **CLAUDE.md** = a note Claude Code reads every time it starts in this folder. It should list my tools (FFmpeg, yt-dlp, Whisper venv, HyperFrames with npx, hf-render), where they live, and my rules (everything on D, `cd /d`, TEMP on D for renders, the Whisper command for Hindi).
- **AGENTS.md** = the same kind of note, in the format other AI coding tools read. Keep both saying the same thing.
- **`.claude\skills\<name>\SKILL.md`** = a skill: a recipe file that teaches Claude Code how to do one job (for example "vox-explainer style" or "bang-motion"). If a skill comes as a `.zip`, unzip it so the `SKILL.md` sits directly inside its own folder.
- **.gitignore** = a list of files that **git** (the tool that tracks code changes) should ignore. Videos and audio are huge, so ignore them:
```
footage/
output/
renders/
*.mp4
*.mov
*.wav
*.mp3
node_modules/
```

**Rules for working with 2 AI helpers (Claude Code + Antigravity in VS Code):**
- Never let both edit the **same files at the same time**. They'd overwrite each other's work.
- Simple split: one works on one task or folder, and the other on something else. Or use one at a time.
- Commit (save a snapshot with git) before letting an AI make big changes, so I can go back.

**Rule for skills from GitHub:** read a skill's `SKILL.md` (and any scripts in it) **before** using it.
- Check that it's free (no paid API keys needed, like the Atlas Cloud one I skipped).
- Check what it downloads or runs, and where it saves files (it must be D).
- Check the licence allows me to use it.
