# shadow-studio

Turn audio and video into listen-and-repeat practice: transcripts with word-by-word highlighting, chapter cutting, file merging, and splitting audiobooks into chapters.

The app (`Transcript-generator.py`) opens a window with four tabs. It works on **macOS** and **Windows**.

| Tab | What it does | What you get |
|---|---|---|
| **Transcribe**, *Transcript only* | Writes down what is said. No video is made, so it is much faster. Works for audio and video. | `<name>.txt` and `<name>.srt` |
| **Transcribe**, *Transcript video* | Audio: makes a video with a scrolling transcript, with the current word highlighted for listening and repeating. Video: writes colored subtitles. | Audio → `<name>_transcript.mp4`. Video → `<name>.srt` and `<name>_color.srt` |
| **Cut chapters** | Cuts the chapters you choose and joins them in your order, such as `4,14,7`. | `<name>_chapters_4_14_7.mp4` (or `.mp3`) |
| **Merge files** | Joins several files (chunks) into one, in the order you set. | `<first file>_merged.mp4` (or `.mp3`) |
| **Split audiobook** | Splits an audiobook (`.m4b`) into chapters, using the chapter list stored in the file, then transcribes each chapter. | A `<name>_chapters` folder with an `.mp3`, `.srt` and `.txt` for each chapter |

Where the steps differ, you will see a **macOS** and a **Windows** version. The Windows commands are for **PowerShell**.

---

## Where Files Go

| File | Where |
|---|---|
| `Transcript-generator.py` | Anywhere. You `cd` into this folder to run it. |
| Your audio or video files | Anywhere. You pick them in the window. |
| `chapters.txt` | **Next to your media file.** The **Cut chapters** tab loads it from there and saves it there for you. |
| Split audiobook files | **In a new subfolder next to your audiobook**, named after it and ending with `_chapters`. For example, `My Book.m4b` → `My Book_chapters\`. See Tab 4. |
| New files (other tabs) | **Next to your original file.** For a merge, next to the **first** file in the list. Existing files are never overwritten: a number is added instead, for example `talk_merged (2).mp3`. |

---

## What You Need First (one time only)

### 1. Python 3

- **macOS:** `brew install python-tk` (Python with window support)
- **Windows:** `winget install --id Python.Python.3.12 -e`
  If you use the python.org installer, tick **"Add python.exe to PATH"**. Window support (tkinter) is included. Close and reopen PowerShell, then check with `py --version`.

### 2. ffmpeg (includes ffprobe)

- **macOS:** `brew install ffmpeg`
- **Windows:** `winget install --id Gyan.FFmpeg -e`, then close and reopen PowerShell.

Check with `ffmpeg -version` and `ffprobe -version`.

### 3. A special folder for Whisper (virtual environment)

**macOS**
```bash
python3 -m venv ~/whisper-env
source ~/whisper-env/bin/activate
python -m pip install -U openai-whisper pillow
deactivate
```

**Windows**
```powershell
py -m venv $HOME\whisper-env
& $HOME\whisper-env\Scripts\Activate.ps1
python -m pip install -U pip
python -m pip install -U openai-whisper pillow
deactivate
```

> **Windows:** if PowerShell says *"running scripts is disabled on this system"*, run this once and try again:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

---

## How to Start

1. Open **Terminal** (macOS) or **PowerShell** (Windows).
2. Turn on the Whisper folder:
   - macOS: `source ~/whisper-env/bin/activate`
   - Windows: `& $HOME\whisper-env\Scripts\Activate.ps1`

   You should see `(whisper-env)` at the start of the line.
3. Go to the script folder, for example:
   - macOS: `cd ~/Documents/Code/python/whisper`
   - Windows: `cd $HOME\Documents\Code\python\whisper`
4. Start it:
   ```
   python Transcript-generator.py
   ```
   A window opens. Keep the terminal open while you use it.

The **log** at the bottom of the window shows each step with the time. When a job finishes, you see `All finished.` If something is wrong, a message box tells you what to fix. The window stays open, so you can fix it and try again.

---

## Tab 1: Transcribe

1. Click **File...** for one file, or **Folder...** for every audio and video file in a folder.
2. Under **Make**, choose what you want:
   - **Transcript only (.txt + .srt):** text files only, for audio and video. No video is made, so it is much faster.
     - `<name>.txt`: plain text, one sentence per line. Good for reading, editing, or copying.
     - `<name>.srt`: the same text with timestamps. Open it in VLC with the original file.

     Font size, words per line, scroll time and colors are not used here, so they are greyed out.
   - **Transcript video / colored subtitles:** the original behavior.
     - Audio → `<name>_transcript.mp4` with the scrolling, highlighted transcript.
     - Video → `<name>.srt` and `<name>_color.srt`.
3. Choose the settings (optional):
   - **Model:** `tiny` and `base` are fast, `small` is a good balance, and `medium` and `large` are more accurate but slower.
   - **Language:** `en` for English.
   - **Font size**, **Words per line**, **Scroll time**: how the transcript video looks. The space between lines is set to 1.5 × the font size.
   - **Current word / Spoken words / Not spoken yet:** click to pick a color. The current-word color is also used in `_color.srt`.
4. Click **Start transcribing**.

The first run downloads the Whisper model, which can take a few minutes.

> **Tip:** To set the default choice, change `OUTPUT_MODE` at the top of the script: `"text"` for transcript only, `"video"` for the transcript video.

---

## Tab 2: Cut chapters

1. Click **Browse...** and pick **one** media file.
   If a `chapters.txt` is next to it, it is loaded into the box. If not, a sample is shown.
2. Edit the chapter list in the box. Use one line per chapter, `number, start, end`:
   ```
   # number, start, end
   4,  00:24:30, 00:34:54
   7,  00:54:34, 01:01:19.500
   14, 01:50:52, 01:57:52
   ```
   - Times can be `hh:mm:ss`, `mm:ss`, or seconds such as `750`.
   - **Milliseconds:** put a **dot** before them: `01:01:20.250`. Do not use a colon (`01:01:20:000`) or a comma (`01:01:20,000`).
   - Lines starting with `#` are ignored.
3. In **Chapters to keep, in order**, type something like `4,14,7`.
4. Click **Save chapters and cut**. The list is saved as `chapters.txt` next to your media file, and the cut starts.

Mistakes in the list, such as a bad time, a missing comma, or an end time before the start, are shown with the line number **before** anything is cut.

---

## Tab 3: Merge files

Use this to join chunks into one file, for example parts you cut earlier or a recording split into pieces.

1. Click **Add files...** and select the files. You can add more in several steps.
2. Set the order. Files are joined **from top to bottom**.
   - Select a file and click **Up** / **Down**. You can select several with Ctrl or Shift.
   - **Sort by name** puts `part 2` before `part 10`.
   - **Remove** / **Clear** take files off the list. Your files are not deleted.
3. Click **Merge**.

How it joins:
- **Same format** (for example, chunks from the same recording or camera): fast join with no quality loss. It usually takes only seconds.
- **Different formats** (different size, frame rate or codec): everything is converted to match the **first** file's picture size, then joined. This is slower. Pictures with a different shape get black bars instead of being stretched.

Rules:
- Merge **only audio** or **only video**. Do not mix them.
- For a converted video merge, every video needs sound.

---

## Tab 4: Split audiobook

Use this for audiobooks (`.m4b`), so you can read along with each chapter in your own player, karaoke style.

An `.m4b` file usually has a **chapter list** inside (chapter titles with start and end times). This tab uses that list to split the book, so the chapters match the book exactly. Nothing is guessed from silence or from the transcript. `.m4a` and `.mp3` files with a chapter list work too.

1. Click **Browse...** and pick the audiobook.
   The table shows the chapters found in the file: number, title, start and length.
2. Select the chapters to make. You can select several with Ctrl or Shift. **If nothing is selected, all chapters are made.**
3. Choose the settings (optional):
   - **Transcribe each chapter (.srt + .txt):** untick it to get only the `.mp3` files.
   - **Model** and **Language:** the same as in Tab 1.
   - **Redo finished chapters:** when unticked, chapters that are already done are skipped.
4. Click **Split into chapters**. Click **Open folder** to see the results.

### Where the files are saved

The files are saved **in the same folder as your audiobook**, in a **new subfolder** with the audiobook's name plus `_chapters`. Each chapter gets **3 files** with the same name:

```
Audiobooks\
├── My Book.m4b                      <- your audiobook (not changed)
├── chapters.txt                     <- the chapter list, saved for Tab 2
└── My Book_chapters\                <- new subfolder
    ├── 01_Opening_Credits.mp3
    ├── 01_Opening_Credits.srt
    ├── 01_Opening_Credits.txt
    ├── 02_Chapter_1_The_Road.mp3
    ├── 02_Chapter_1_The_Road.srt
    ├── 02_Chapter_1_The_Road.txt
    └── ...
```

| File | What it is |
|---|---|
| `.mp3` | The chapter audio: mono, 64 kbps (clear for speech, small files). The chapter title, book name and track number (for example `2/24`) are saved in the file's tags. |
| `.srt` | Subtitles with the current word underlined (`<u>word</u>`), for reading along. Times start at `0:00`, so they match the chapter `.mp3`. |
| `.txt` | Plain text, one sentence per line. |

File names start with the chapter number (`01_`, `02_` ...), so they stay in the right order. Characters that are not allowed in file names, such as `:` or `?`, are removed.

### Good to know

- **Stop and continue:** finished `.mp3` and `.srt` files are skipped. If you close the app or a chapter fails, run it again and it continues where it stopped.
- **chapters.txt:** the chapter list from the file is also saved as `chapters.txt` next to the audiobook, so you can use it in **Tab 2: Cut chapters**. An existing `chapters.txt` is never overwritten.
- **No chapter list in the file?** The tab uses the `chapters.txt` next to the audiobook instead (see Tab 2 for the format). If there is neither, a message tells you to create one.
- **One audiobook per folder** is best, because `chapters.txt` belongs to one book.
- **Whisper takes time:** each chapter is transcribed separately. Try one chapter first and check its `.srt` in your player before you run the whole book.
- **DRM:** protected files, such as Audible downloads, cannot be read.

---

## Terminal Version (no window)

The terminal version is still there:

```
python Transcript-generator.py --cli
python Transcript-generator.py --cli "C:\path\to\file.mp4"
```

After you give a file or folder, it asks what to do:
- Press **Enter** to make the transcript video (audio) or colored subtitles (video).
- Type **t** for transcript only (`.txt` + `.srt`).
- Type chapters, such as `4,14,7`, to cut. `chapters.txt` must be next to the media file.
- Type **m** to merge all the files in the folder, sorted by name.
- Type **s** to split an audiobook into chapters (all chapters, `.mp3` + `.srt` + `.txt`). The files go to the `<name>_chapters` subfolder.

---

## Changing Default Settings

The window starts with the values at the top of `Transcript-generator.py`. Change them there to set new defaults, for example:

```python
MODEL = "small"
OUTPUT_MODE = "video"              # or "text" for transcript only
FONT_SIZE = 48
LINE_HEIGHT = 72                   # about 1.5 x FONT_SIZE
WORDS_PER_LINE = 7
SCROLL_TIME = 0.4
SPOKEN_COLOR = (215, 225, 240)     # (red, green, blue), 0-255
CURRENT_COLOR = (51, 170, 255)     # sky blue
UNSPOKEN_COLOR = (70, 80, 100)
FONT_PATH = r"C:\Windows\Fonts\segoeui.ttf"   # optional: another font

# Split audiobook tab
SPLIT_BITRATE = "64k"              # .mp3 quality for each chapter
SPLIT_FOLDER_SUFFIX = "_chapters"  # My Book.m4b -> My Book_chapters
```

---

## Troubleshooting

| Message | What to do |
|---|---|
| `No module named whisper` / `No module named 'PIL'` | Turn on the Whisper folder (step 2), then `python -m pip install -U openai-whisper pillow`. |
| `No module named 'tkinter'` / `_tkinter` | macOS: `brew install python-tk`. Windows: reinstall Python from python.org with **tcl/tk** ticked. Or use `--cli`. |
| `ffmpeg not found` | macOS: `brew install ffmpeg`. Windows: `winget install --id Gyan.FFmpeg -e`, then reopen PowerShell. |
| `running scripts is disabled` (Windows) | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once. |
| `No words found` | The file has no clear speech, or the **Language** setting is wrong. |
| `Bad time ... Use a dot before milliseconds` | Write `01:01:20.250`, not `01:01:20:250`. |
| `Line N needs exactly 3 parts` | That chapter line needs `number, start, end`, with two commas. |
| `These chapters are not in the list` | A number you typed is not in the chapter list. |
| `Do not mix audio and video files` | Merge only audio files or only video files. |
| `... has no sound` | A video without sound cannot be merged with converting. Remove it from the list. |
| `Font not found` | Change `FONT_PATH` at the top of the script. |
| `... has no chapter list inside` | The audiobook has no chapters stored in it. Create `chapters.txt` next to it (see Tab 2), then try again. |
| `... chapters.txt in this folder belongs to ...` | The `chapters.txt` was made for another book. Put each audiobook in its own folder. |
| `Cannot read ... without DRM?` | The file is protected or damaged. Protected audiobooks cannot be split. |
| `Cannot replace ... Close it in your player` | The chapter `.mp3` is open in a player. Close it and try again. |
| `... chapter(s) failed` | Run the split again. Finished chapters are skipped and the failed ones are retried. |
| The window does not open | Read the terminal. The error is shown there. |
