# Third-party notices / Uchinchi tomon komponentlari

| Component | License | Website |
|---|---|---|
| Python | PSF License | https://www.python.org |
| Qt for Python (PySide6) | LGPL-3.0 | https://www.qt.io/qt-for-python |
| pycdlib | LGPL-2.1-only | https://github.com/clalancette/pycdlib |
| WMI (Tim Golden) | MIT | https://github.com/tjguk/wmi |
| pywin32 | PSF-2.0 | https://github.com/mhammond/pywin32 |
| Nuitka (runtime) | AGPL-3.0 with Nuitka Runtime Library Exception | https://nuitka.net |

pycdlib is used unmodified as a Python library; its source code is available at the link above.
Windows tools invoked at run time (`diskpart`, `dism`, `bootsect`, optional `oscdimg` from the Windows ADK)
belong to Microsoft Windows / Windows ADK and are not distributed with this program.

Qt and PySide6 are used as unmodified dynamic libraries (`.dll`, `.pyd`) that can be replaced. Qt source code: https://download.qt.io/official_releases/qt/6.8/ , PySide6: https://download.qt.io/official_releases/QtForPython/ (version 6.8.3).
`pycdlib` is shipped uncompiled, as readable `.py` files, in the `lgpl` folder of the program.
License texts: https://github.com/eduhakimov/dasturlar/tree/main/litsenziyalar
