# Third-party notices / Uchinchi tomon komponentlari

| Component | License | Website |
|---|---|---|
| Python | PSF License | https://www.python.org |
| Qt for Python (PySide6) | LGPL-3.0 | https://www.qt.io/qt-for-python |
| Nuitka (runtime) | AGPL-3.0 with Nuitka Runtime Library Exception | https://nuitka.net |
| icmplib | LGPL-3.0 | https://github.com/ValentinBELYN/icmplib |
| psutil | BSD-3-Clause | https://github.com/giampaolo/psutil |
| openpyxl | MIT | https://openpyxl.readthedocs.io |
| requests | Apache-2.0 | https://requests.readthedocs.io |

## MAC vendor (OUI) data: `assets/oui.txt.gz`

The vendor table is derived from the public IEEE Registration Authority assignment listings
(MA-L, MA-M, MA-S, https://standards.ieee.org/products-programs/regauth/). The listing was obtained
in the form exported by the Wireshark project (`tshark -G manuf`,
https://www.wireshark.org/download/automated/data/manuf) and reduced to two columns
(hex prefix, organization name). Organization names are factual registry data published by the IEEE;
the trademark and company names belong to their respective owners. No Wireshark program code is included.

icmplib is used unmodified as a separate Python module (dynamically imported); per LGPL-3.0 you may
replace it; its source is available at the website above.

Qt and PySide6 are used as unmodified dynamic libraries (`.dll`, `.pyd`) that can be replaced. Qt source code: https://download.qt.io/official_releases/qt/6.8/ , PySide6: https://download.qt.io/official_releases/QtForPython/ (version 6.8.3).
`icmplib` is shipped uncompiled, as readable `.py` files, in the `lgpl` folder of the program.
License texts: https://github.com/eduhakimov/dasturlar/tree/main/litsenziyalar
