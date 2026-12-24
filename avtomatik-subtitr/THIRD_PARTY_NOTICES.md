# Third-party notices / Uchinchi tomon komponentlari

| Component | License | Website |
|---|---|---|
| Python | PSF License | https://www.python.org |
| Qt for Python (PySide6) | LGPL-3.0 | https://www.qt.io/qt-for-python |
| FFmpeg libraries of Qt Multimedia (avcodec-61.dll, avformat-61.dll, avutil-59.dll, swresample-5.dll, swscale-8.dll) | LGPL-2.1-or-later | https://doc.qt.io/qt-6/qtmultimedia-attribution-ffmpeg.html |
| Nuitka (runtime) | AGPL-3.0 with Nuitka Runtime Library Exception | https://nuitka.net |
| faster-whisper | MIT | https://github.com/SYSTRAN/faster-whisper |
| CTranslate2 | MIT | https://github.com/OpenNMT/CTranslate2 |
| Whisper model weights (Systran/faster-whisper-small, -base; OpenAI Whisper) | MIT | https://huggingface.co/Systran |
| Silero VAD (bundled in faster-whisper) | MIT | https://github.com/snakers4/silero-vad |
| ONNX Runtime | MIT | https://onnxruntime.ai |
| tokenizers (Hugging Face) | Apache-2.0 | https://github.com/huggingface/tokenizers |
| NumPy | BSD-3-Clause | https://numpy.org |
| FFmpeg (ffmpeg.exe, ffprobe.exe, LGPL build) | LGPL-3.0 | https://ffmpeg.org |
| libass (inside FFmpeg) | ISC | https://github.com/libass/libass |

FFmpeg is a separate, unmodified program: build N-129308-g17de9f8597-20261126 by BtbN, LGPL v3.
You may replace it with your own build. Its license text is shipped in `ffmpeg/LICENSE.txt`.
Source code: https://github.com/FFmpeg/FFmpeg (commit 17de9f8597), build scripts: https://github.com/BtbN/FFmpeg-Builds

Qt and PySide6 are used as unmodified dynamic libraries (`.dll`, `.pyd`) that can be replaced. Qt source code: https://download.qt.io/official_releases/qt/6.8/ , PySide6: https://download.qt.io/official_releases/QtForPython/ (version 6.8.3).
License texts: https://github.com/eduhakimov/dasturlar/tree/main/litsenziyalar
