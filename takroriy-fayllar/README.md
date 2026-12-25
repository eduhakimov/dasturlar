# Takroriy fayl topuvchi

**Duplicate File Finder** · Поиск дубликатов файлов · 1.0.4

Bir xil fayllarni, o'xshash rasmlarni va zaxira nusxalarni (Backup_of_*.cdr, "copy", "(1)") topadi. Ortiqchasini Savatga yuboradi, boshqa papkaga ko'chiradi yoki qattiq havola bilan almashtiradi.

[**O'rnatish: TakroriyFayllar-ornatgich.exe**](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar-ornatgich.exe) · [**O'rnatmasdan ishlatish: TakroriyFayllar.exe**](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar.exe) · [Dastur sahifasi](https://eduhakimov.github.io/ishlar/d-takroriy-fayllar.html)

![Takroriy fayl topuvchi](1.webp)
![Takroriy fayl topuvchi](2.webp)

## Imkoniyatlar

- Aniq takrorlar: o'lcham, fayl boshi va oxiri, so'ng to'liq xxHash3 xeshi; bir necha oqimda, istalgan payt to'xtatiladi
- O'xshash rasmlar: perseptiv xesh va o'xshashlik chegarasi, ro'yxatda kichik rasmlar
- Zaxira nusxalar: Backup_of_*.cdr, - Copy, nusxa, копия, (1), .bak
- Avto-belgilash: asl nusxa, eng yangi, eng eski, qisqa yo'l yoki tanlangan papkadagi fayl qoladi
- Savatga yuborish, papkaga ko'chirish yoki qattiq havola bilan almashtirish
- Bajarishdan oldin ro'yxat va bo'shaydigan joy ko'rsatiladi
- Amallar jurnali, CSV eksport
- O'zbek, rus va ingliz tillari; yorug' va qorong'i mavzu; internet kerak emas

## O'rnatish

1. [TakroriyFayllar-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar-ornatgich.exe) (o'rnatgich) yoki [TakroriyFayllar.exe](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar.exe) (o'rnatmasdan ishlatiladigan bitta fayl) ni yuklab oling.
2. O'rnatgich yorliqlarni qo'yadi va eski versiyani ustidan yangilaydi, administrator huquqi kerak emas. Ikkinchi fayl esa to'g'ridan to'g'ri ochiladi.
3. Dasturda pullik raqamli imzo yo'q, shuning uchun Windows SmartScreen ogohlantirishi mumkin: **Batafsil → Baribir ishga tushirish**. Fayl nazorat summasi [SHA256.txt](SHA256.txt) da.

Tizim talablari: Windows 10 (1809+) / Windows 11, x64

## Hujjatlar

[Ilmiy maqola](https://eduhakimov.github.io/ishlar/hujjat/takroriy-fayllar-maqola.html) · [Foydalanish qo'llanmasi](https://eduhakimov.github.io/ishlar/hujjat/takroriy-fayllar-qollanma.html) · [Uslubiy ko'rsatma](https://eduhakimov.github.io/ishlar/hujjat/takroriy-fayllar-uslubiy.html)

## Русский

Находит одинаковые файлы, похожие изображения и резервные копии (Backup_of_*.cdr, «copy», «(1)»). Лишнее отправляет в Корзину, переносит в другую папку или заменяет жёсткой ссылкой.

- Точные дубликаты: размер, начало и конец файла, затем полный хеш xxHash3; несколько потоков, поиск можно остановить
- Похожие изображения: перцептивный хеш и порог сходства, миниатюры в списке
- Резервные копии: Backup_of_*.cdr, - Copy, копия, nusxa, (1), .bak
- Автовыбор: остаётся оригинал, самый новый, самый старый, с коротким путём или из выбранной папки
- Отправка в Корзину, перенос в папку или замена жёсткой ссылкой
- Перед выполнением показывается список и освобождаемый объём
- Журнал действий, экспорт в CSV
- Узбекский, русский и английский; светлая и тёмная тема; работает без интернета

Установщик [TakroriyFayllar-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar-ornatgich.exe) создаёт ярлыки и обновляет старую версию, права администратора не нужны. Файл [TakroriyFayllar.exe](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar.exe) запускается без установки.

## English

Finds identical files, similar images and backup copies (Backup_of_*.cdr, "copy", "(1)"). Extra copies can be sent to the Recycle Bin, moved to another folder or replaced with a hard link.

- Exact duplicates: size, file start and end, then a full xxHash3 hash; multithreaded and can be stopped at any time
- Similar images: perceptual hash with a similarity threshold, thumbnails in the list
- Backup copies: Backup_of_*.cdr, - Copy, nusxa, копия, (1), .bak
- Auto-select keeps the original, the newest, the oldest, the shortest path or the file in a preferred folder
- Send to Recycle Bin, move to a folder or replace with a hard link
- A review list with the space to be freed is shown before anything changes
- Action log and CSV export
- Uzbek, Russian and English; light and dark themes; works offline

The installer [TakroriyFayllar-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar-ornatgich.exe) adds shortcuts and updates an older version, no administrator rights are needed. The file [TakroriyFayllar.exe](https://github.com/eduhakimov/dasturlar/raw/main/takroriy-fayllar/TakroriyFayllar.exe) runs without installation.

## Litsenziya

© 2026 Bahtiyorjon Hakimov. Faqat shaxsiy foydalanish uchun bepul. Sotish, tijoratda ishlatish, o'zgartirish, kodini tiklash va qayta tarqatish taqiqlanadi: [LICENSE](LICENSE). Uchinchi tomon komponentlari: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
