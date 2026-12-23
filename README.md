<p align="center"><img src="docs/icon.svg" width="104" alt="Markdown Viewer icon: the same page as text on the left and finished on the right"></p>

<h1 align="center">Markdown Viewer</h1>

<p align="center">Read and edit <code>.md</code> files on Windows, with a live preview beside the text.</p>

<p align="center"><a href="https://github.com/yaqzans/markdown-viewer/releases/latest/download/MarkdownViewer.exe"><b>Download for Windows (14 MB)</b></a><br>
One file, nothing to install. Windows 10 and 11.<br>
<a href="https://yaqzans.github.io/markdown-viewer/">See the website and try it in your browser</a></p>

<p align="center"><a href="https://yaqzans.github.io/markdown-viewer/"><img src="docs/demo.webp" width="860" alt="Demo: typing Markdown while the finished page builds up beside it, clicking a word to find it, hiding the editor, light mode"></a></p>

## What it is for

A `.md` file opened in Notepad is full of `#`, `**` and `|` symbols. This app shows it as the finished page, and lets
you edit it at the same time.

Have a PDF or a Word file instead? [Markdown Converter](https://github.com/yaqzans/markdown-converter-app) turns
those into Markdown.

## Install

1. [Download MarkdownViewer.exe](https://github.com/yaqzans/markdown-viewer/releases/latest/download/MarkdownViewer.exe) and double-click it.
2. The first time, Windows may say it protected your PC, because the app is not signed with a paid certificate. Click
   **More info**, then **Run anyway**.

## What it does

- **Live preview** that looks like GitHub: tables, task lists and coloured code blocks.
- **Scrolls together.** Both sides stay on the same paragraph, whichever one you scroll.
- **Click a word** in the preview to find it in the text.
- **Export PDF** saves the finished page, always on white.
- **Hide editor** when you only want to read. Dark mode is on by default and can be switched off.
- **Opens your way:** Open, drag a file in, or **Open with** in Explorer. Each file gets its own window.
- **Saves with care:** unsaved changes show in the title, and it asks before throwing them away.
- **Works offline.** No account, no tracking, and your files stay on your computer.

| Shortcut | |
|---|---|
| Ctrl+O | Open |
| Ctrl+S | Save |
| Ctrl+Shift+S | Save as |
| Ctrl+R or F5 | Reload the file from disk, keeping your place |

<p align="center">
<img src="docs/shots/click.png" width="430" alt="Click a word in the page and it lights up in the text">
<img src="docs/shots/preview-light.png" width="430" alt="The editor hidden, the page filling the window in light mode">
</p>

## Build from source

```
py -3.11 -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\pyinstaller --noconfirm --onefile --windowed --name MarkdownViewer --icon icon.ico --add-data "index.html;." --add-data "vendor;vendor" app.py
```

The exe lands in `dist\`. `app.py` is the window and the file handling, `index.html` is everything you see. The page
also works on its own in a browser.

`docs/` is the website. `docs/demo/` is a copy of `index.html` and `vendor/`, so copy them over again when they change.

## Licence

[MIT](LICENSE). The libraries in `vendor/` keep their own licences: marked 12.0.2, DOMPurify 3.1.6, highlight.js 11.9.0
and CodeMirror 5.65.16.
