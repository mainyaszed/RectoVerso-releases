# Recto Verso

Print front and back (recto verso), step by step, on a printer without automatic duplex. Made for the
**HP LaserJet 1020**. Windows 10 / 11. Interface in French.

- Add as many *dossiers* as you want: each row is one sheet, its recto and verso side by side.
  Photos (2 per side), PDFs or whole folders, dragged into the window.
- **Imprimer tout** prints every recto, tells you exactly how to put the pile back, then prints every verso.
- Fast on host-based printers: pages are prepared ahead, in black and white at 600 dpi, on several cores.
- A 2-sheet test teaches it how your printer feeds paper (once).
- Two photos on one side, each filling its half; ⇅ swaps them.
- Guided recovery when paper, toner or a jam stops a job.
- Updates itself from this page (at start, or every 6 hours), and goes back to the previous version if a new one fails to start.

## Install

1. Download **`RectoVerso-Setup.exe`** from the [latest release](https://github.com/mainyaszed/RectoVerso-releases/releases/latest).
2. Double-click it. It installs for your user (no administrator), adds a **Recto Verso** icon on the Desktop and in
   the Start menu, and opens the app. Uninstall: Settings → Apps → Recto Verso.

Without installing: download `RectoVerso-X.Y.Z.zip`, unzip it anywhere, keep `RectoVerso.exe` and `pdfium.dll`
together, double-click `RectoVerso.exe`. The French guide is in `LISEZMOI.txt`.

Windows SmartScreen may warn about an unknown program the first time: **More info → Run anyway**.

PDF reading uses [PDFium](https://pdfium.googlesource.com/pdfium/) (BSD licence, included).
