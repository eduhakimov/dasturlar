# Third-party notices / Uchinchi tomon komponentlari

| Component | License | Website |
|---|---|---|
| Python | PSF License | https://www.python.org |
| Qt for Python (PySide6) | LGPL-3.0 | https://www.qt.io/qt-for-python |
| Nuitka (runtime) | AGPL-3.0 with Nuitka Runtime Library Exception | https://nuitka.net |
| Pillow | MIT-CMU (HPND) | https://python-pillow.org |
| NumPy | BSD-3-Clause | https://numpy.org |
| pypdfium2 / PDFium | Apache-2.0 / BSD-3-Clause | https://github.com/pypdfium2-team/pypdfium2 |
| Send2Trash | BSD-3-Clause | https://github.com/arsenetar/send2trash |
| SQLite (FTS5) | Public domain | https://sqlite.org |

## Bundled OCR engine (separate program in the `tesseract` folder)

The app runs `tesseract.exe` as a separate process. It is the official Windows build by UB Mannheim
(https://github.com/UB-Mannheim/tesseract, v5.4.0.20240606), unmodified, with these libraries:

| Component | License |
|---|---|
| Tesseract OCR | Apache-2.0 (https://github.com/tesseract-ocr/tesseract) |
| tessdata_fast models: uzb, uzb_cyrl, rus, eng, osd | Apache-2.0 (https://github.com/tesseract-ocr/tessdata_fast) |
| Leptonica | BSD-2-Clause |
| libarchive, libb2, bzip2, liblzma, lz4, zstd, zlib | BSD / CC0 / public domain / zlib |
| libjpeg-turbo, libpng, libtiff, libwebp, giflib, OpenJPEG, libdeflate, LERC | IJG/BSD/MIT/libtiff/Apache-2.0 |
| GCC runtime (libgcc, libstdc++, winpthreads) | GPL-3.0 with GCC Runtime Library Exception / MIT |
| JBIG-KIT (libjbig-0.dll, used by libtiff) | GPL-2.0-or-later. Source: https://www.cl.cam.ac.uk/~mgk25/jbigkit/ |

These components are distributed as part of the separate Tesseract program under their own licenses; they are
not linked into this application.

Qt and PySide6 are used as unmodified dynamic libraries (`.dll`, `.pyd`) that can be replaced. Qt source code: https://download.qt.io/official_releases/qt/6.8/ , PySide6: https://download.qt.io/official_releases/QtForPython/ (version 6.8.3).
License texts: https://github.com/eduhakimov/dasturlar/tree/main/litsenziyalar
