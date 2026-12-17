# Recto Verso

Print front and back (recto verso), step by step, on a printer without automatic duplex. Made for the
**HP LaserJet 1020**. Windows 10 / 11. Interface in French.

- Add as many *dossiers* as you want: each row is one sheet, its recto and verso side by side.
  Photos (2 per side), PDFs or whole folders, dragged into the window.
- **Imprimer tout** prints every recto, tells you exactly how to put the pile back, then prints every verso.
- Fast on host-based printers: pages are prepared ahead, in black and white at 600 dpi, on several cores.
- A 2-sheet test teaches it how your printer feeds paper (once).
- Updates itself from this page.

## Install

1. Download `RectoVerso-X.Y.Z.zip` from the latest release (on the right: **Releases**).
2. Unzip it anywhere (for example on the Desktop). Keep `RectoVerso.exe` and `pdfium.dll` together.
3. Double-click `RectoVerso.exe`. The French guide is in `LISEZMOI.txt`.

Windows SmartScreen may warn about an unknown program the first time: **More info → Run anyway**.

PDF reading uses [PDFium](https://pdfium.googlesource.com/pdfium/) (BSD licence, included).
