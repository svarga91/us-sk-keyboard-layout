# US keyboard with Slovak characters

A Windows keyboard layout for people who prefer the English (US) layout but also write in Slovak. Letters, digits and almost all symbols stay where they are on a US keyboard. Slovak characters are added with two accent keys and AltGr (the right Alt key).

In Windows the layout is called **US with extended SK**.

## Layout

### Normal

![Keys without any modifier](layout-normal.png)

### Shift

![Keys with Shift held](layout-shift.png)

### AltGr

![Keys with AltGr held](layout-altgr.png)

The gray key next to Backspace is the accent key.

## What is different from the US layout

Only one key changes what it types without AltGr: the `=` / `+` key next to Backspace. It is now the accent key.

| Character | US layout | This layout |
|---|---|---|
| `=` | `=` key | AltGr + the same key |
| `+` | Shift + `=` key | AltGr + P |

The right Alt key works as AltGr, so use the left Alt key for shortcuts such as Alt+Tab.

## Typing Slovak characters

### Accent keys

Press the accent key, release it, then press a letter. Nothing appears until you press the letter.

| First press | Then | Result |
|---|---|---|
| `=` key (acute `´`) | a e i o u y l r | á é í ó ú ý ĺ ŕ |
| `=` key (acute `´`) | s c z t d n | š č ž ť ď ň |
| Shift + `=` key (caron `ˇ`) | s c z t d n l r e | š č ž ť ď ň ľ ř ě |

- Capital letters work too: accent key, then Shift + S gives `Š`.
- `´` followed by s, c, z, t, d or n gives the letter with a caron, so you rarely need Shift. The exception is `ľ`, because `´` then l gives `ĺ`.
- To type the accent itself, press the accent key and then Space.

### AltGr keys

Hold AltGr and press the key. Keys are named by their US label.

| AltGr + | Result |
|---|---|
| `[` | ú |
| `]` | ä |
| `;` | ô |
| `'` | § |
| `\` | ň |
| E | € |
| V | @ |
| P | + |
| `=` | = |

`@` also stays on Shift + 2.

## Installation

This repository contains the layout source, `US_SK.klc`. You build the installer from it once, and can then use that installer on other computers.

### 1. Build the installer

1. Install [Microsoft Keyboard Layout Creator 1.4](https://www.microsoft.com/en-us/download/details.aspx?id=102134) (MSKLC). If Windows asks for .NET Framework 3.5, accept.
2. Download `US_SK.klc` from this repository.
3. In MSKLC, choose **File → Load Source File…** and open `US_SK.klc`.
4. Optional: try the layout with **Project → Test Keyboard Layout…**
5. Choose **Project → Build DLL and Setup Package**. Warnings that a character is defined on more than one key are expected.

### 2. Install the layout

1. Open the `us_sk` folder that MSKLC created and run `setup.exe`. To install on another computer, copy the whole folder.
2. Restart the computer.
3. Press **Win + Space** and choose **US with extended SK**.

If it is not in the list, open **Settings → Time & language → Language & region**. Add Slovak if you do not have it, then choose **Slovak → ⋯ → Language options → Add a keyboard**.

## Uninstalling

1. Switch to another keyboard layout. Add one first if this is your only one.
2. Open **Settings → Apps → Installed apps** and uninstall **US with extended SK**.
3. Restart the computer.

## Customizing

1. Open `US_SK.klc` in MSKLC.
2. Use the **Shift** and **Alt+Ctrl (AltGr)** checkboxes to choose what to edit, then click a key and enter a character.
3. Save the file, uninstall the installed version, then build and install again.

To change the language the layout belongs to, use **Project → Properties → Language**.

## Known limitations

- Capital `Ô` and `Ä` are not available.
- The layout is registered under Slovak, so the taskbar shows `SLK`, and some apps treat the text you type as Slovak for spell checking.
- Windows treats Ctrl + Alt as AltGr. App shortcuts that use Ctrl + Alt with one of the AltGr keys above may type a character instead.
- Layouts built with MSKLC do not work on Windows on ARM.
- The installer you build is not signed, so Smart App Control may block it.

## License

[MIT](LICENSE)
