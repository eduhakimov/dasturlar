# Third-party notices / Uchinchi tomon komponentlari

| Component | Used for | License | Website |
|---|---|---|---|
| Python | runtime | PSF License | https://www.python.org |
| Qt for Python (PySide6) | user interface | LGPL-3.0 | https://www.qt.io/qt-for-python |
| cryptography | AES-GCM, AES-CBC (pairing protocol) | Apache-2.0 / BSD-3-Clause | https://cryptography.io |
| pywin32 | DPAPI, Credential Manager, LogonUser, LSA rights | PSF License | https://github.com/mhammond/pywin32 |
| psutil | network interface list | BSD-3-Clause | https://github.com/giampaolo/psutil |
| Nuitka (runtime) | single-file executable | AGPL-3.0 with Nuitka Runtime Library Exception | https://nuitka.net |

Windows components called at run time (PowerShell PrintManagement, NetSecurity, SmbShare, ScheduledTasks,
LocalAccounts modules, pnputil, robocopy, icacls) are part of the operating system and are not distributed
with the app.

Qt and PySide6 are used as unmodified dynamic libraries (`.dll`, `.pyd`) that can be replaced. Qt source code: https://download.qt.io/official_releases/qt/6.8/ , PySide6: https://download.qt.io/official_releases/QtForPython/ (version 6.8.3).
License texts: https://github.com/eduhakimov/dasturlar/tree/main/litsenziyalar
