# पुष्पक (Pushpak) — NE Annotation Correction Tool

A browser-based tool for correcting Named Entity (NE) annotation errors in Marathi XML corpora. Built for the CFILT Lab, IIT Bombay.

> **Live Tool →** [https://sonigovind.github.io/pushpak-annotation-tool/](https://sonigovind.github.io/pushpak-annotation-tool/)

---

## Background

The Marathi NE annotated corpus is stored in XML format. During quality checking, annotation errors are frequently identified — incorrect tag types, missing tags, wrong boundaries. Correcting these directly in XML files is slow, error-prone, and difficult for annotators unfamiliar with XML syntax.

Pushpak provides a visual interface where annotators can correct all common errors by clicking, without ever touching the raw XML.

---

## Features

- **Load XML files** — supports standard Marathi NE corpus format (`<Sentence>`, `<W>`, `<NUMEX>`, `<ENAMEX>`, `<TIMEX>`)
- **Visual annotation display** — sentences rendered in readable Devanagari with color-coded tag spans
- **Full editing support**
  - Change tag type
  - Extend / shrink annotation boundaries
  - Split one annotation into two
  - Merge two adjacent annotations
  - Delete an annotation
  - Add a new annotation on any word selection
- **Punctuation token splitting** — handles glued tokens like `(७०` → `(` + `७०`
- **Auto-validation** — detects duplicate IDs, empty tags, missing attributes, non-standard types, nested annotations
- **Per-sentence progress tracker** — mark sentences as ⬜ Not reviewed / 🔄 In progress / ✅ Done with a live progress bar
- **Auto-save to localStorage** — work is saved automatically on every edit; restores on next page open even after refresh or crash
- **Export corrected XML** — produces a clean, well-formed XML file ready to submit
- **Correction log** — every change is timestamped and exportable as JSON for audit

---

## Typical Annotation Errors Handled

### 1. Incorrect tag type
```xml
<!-- Before -->
<NUMEX ID="31" TYPE="QUANTITY"><W>रंगाचे,</W><W>२०-४०</W><W>सेमी</W></NUMEX>

<!-- After correction -->
<W>रंगाचे,</W>
<NUMEX ID="31" TYPE="COUNT"><W>२०-४०</W></NUMEX>
<NUMEX ID="32" TYPE="UNIT"><W>सेमी</W></NUMEX>
```

### 2. Missing tag
```xml
<!-- Before -->
<W>एक</W><W>माणूस</W>

<!-- After correction -->
<NUMEX ID="33" TYPE="COUNT"><W>एक</W></NUMEX><W>माणूस</W>
```

### 3. Wrong boundary
```xml
<!-- Before -->
<NUMEX ID="39" TYPE="COUNT"><W>१०</W><W>वर्षांनंतर</W></NUMEX>

<!-- After correction -->
<NUMEX ID="39" TYPE="COUNT"><W>१०</W></NUMEX><W>वर्षांनंतर</W>
```

### 4. Punctuation glued to token
```xml
<!-- Before -->
<NUMEX ID="146" TYPE="COUNT"><W>(७०</W><W>ते</W><W>७२%).</W></NUMEX>

<!-- After splitting tokens and fixing boundaries -->
<W>(</W>
<NUMEX ID="146" TYPE="COUNT"><W>७०</W><W>ते</W><W>७२%</W></NUMEX>
<W>).</W>
```

---

## How to Use

### For annotators

1. Open the tool link in **Chrome or Edge** (recommended)
2. Click **Load XML file** and select your file
3. Your sentences appear on screen with existing annotations highlighted
4. Make corrections by clicking words and tags — the Inspector panel on the right guides each action
5. Mark each sentence ⬜ → 🔄 → ✅ as you go using the button on the right of each sentence
6. When done for the day, click **Export corrected XML** to download your corrected file
7. Next session — open the link again and click **Restore my work** to continue where you left off

### Keyboard-free workflow
No XML knowledge required. Every correction is done through point-and-click. The tool builds and validates the XML structure automatically.

---

## XML Format Expected

```xml
<DOC>
  <Sentence ID="1">
    <W>word</W>
    <NUMEX ID="1" TYPE="COUNT"><W>एक</W></NUMEX>
    <W>word</W>
  </Sentence>
</DOC>
```

Supported annotation tags: `NUMEX`, `ENAMEX`, `TIMEX` (configurable in the Settings panel).

Supported sentence wrapper tags: `Sentence`, `Sent`, `S` (auto-detected).

---

## Running Locally

No installation needed. Just open `index.html` in any modern browser.

```bash
git clone https://github.com/sonigovind/pushpak-annotation-tool.git
cd pushpak-annotation-tool
# open index.html in Chrome or Edge
```

---

## Project Structure

```
pushpak-annotation-tool/
└── index.html       # Complete self-contained tool (HTML + CSS + JS)
```

The entire tool is a single HTML file with no external dependencies, no build step, and no server required.

---

## Technical Notes

- All editing operates on an in-memory XML DOM — the original file is never modified
- localStorage auto-save stores the current XML state + progress after every edit (800ms debounce + 30s heartbeat)
- Validation runs with a 400ms debounce after edits to avoid blocking the UI on large files
- The missing-tag heuristic (checks for untagged Devanagari number words) is opt-in to avoid slowdown on large corpora

---

## Developed By

**Govind Kumar Soni**  
PhD Scholar, CFILT Lab  
Department of Computer Science and Engineering  
Indian Institute of Technology Bombay (IIT Bombay)

---

## Acknowledgements

Built as part of the Marathi NE corpus quality improvement effort under the CFILT Lab's multilingual NLP research, contributing to the Bhashini / MeitY multilingual AI initiative.
