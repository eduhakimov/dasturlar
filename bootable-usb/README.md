# Bootable USB yordamchisi

**Bootable USB Helper** · Помощник загрузочных USB · 1.0.4

Windows yoki Linux ISO faylidan yuklanadigan USB fleshka yaratish uchun 3 qadamli usta. Papkadan ISO yaratadi va ISO nazorat summasini (SHA-256, SHA-1, MD5) tekshiradi. Ro'yxatda faqat olinadigan USB disklar chiqadi, yozishdan oldin bir necha marta tasdiq so'raladi.

[**O'rnatish: BootableUsbYordamchisi-ornatgich.exe**](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi-ornatgich.exe) · [**O'rnatmasdan ishlatish: BootableUsbYordamchisi.exe**](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi.exe) · [Dastur sahifasi](https://eduhakimov.github.io/ishlar/d-bootable-usb.html)

![Bootable USB yordamchisi](1.webp)
![Bootable USB yordamchisi](2.webp)

## Imkoniyatlar

- ISO turini aniqlash: Windows o'rnatuvchi, Linux gibrid (isohybrid) va boshqalar
- Faqat olinadigan USB fleshkalar ro'yxati, ichki va tizim disklari ko'rsatilmaydi
- GPT + UEFI (tavsiya etiladi) yoki MBR + BIOS sxemasi
- Windows: FAT32, fayllarni nusxalash, 4 GB dan katta install.wim ni DISM bilan bo'lish
- Linux: ISO ni diskka bayt-bayt yozish va o'qib tekshirish (SHA-256)
- Ogohlantirish, rozilik belgisi, disk harfini qo'lda kiritish va sinov rejimi
- Papkadan ISO yaratish (ISO9660, Joliet, UDF, Rock Ridge) va Windows yuklanadigan ISO (oscdimg)
- SHA-256, SHA-1 va MD5 nazorat summasini tekshirish
- O'zbek, rus va ingliz tillari; yorug' va qorong'i mavzu; internet talab qilinmaydi

## O'rnatish

1. [BootableUsbYordamchisi-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi-ornatgich.exe) (o'rnatgich) yoki [BootableUsbYordamchisi.exe](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi.exe) (o'rnatmasdan ishlatiladigan bitta fayl) ni yuklab oling.
2. O'rnatgich yorliqlarni qo'yadi va eski versiyani ustidan yangilaydi, administrator huquqi kerak emas. Ikkinchi fayl esa to'g'ridan to'g'ri ochiladi.
3. Dasturda pullik raqamli imzo yo'q, shuning uchun Windows SmartScreen ogohlantirishi mumkin: **Batafsil → Baribir ishga tushirish**. Fayl nazorat summasi [SHA256.txt](SHA256.txt) da.

Tizim talablari: Windows 10 (1809+) / Windows 11, x64

## Hujjatlar

[Ilmiy maqola](https://eduhakimov.github.io/ishlar/hujjat/bootable-usb-maqola.html) · [Foydalanish qo'llanmasi](https://eduhakimov.github.io/ishlar/hujjat/bootable-usb-qollanma.html) · [Uslubiy ko'rsatma](https://eduhakimov.github.io/ishlar/hujjat/bootable-usb-uslubiy.html)

## Русский

Мастер из 3 шагов для создания загрузочной флешки из ISO Windows или Linux. Создаёт ISO из папки и проверяет контрольную сумму ISO (SHA-256, SHA-1, MD5). В списке только съёмные USB-диски, перед записью требуется несколько подтверждений.

- Определение типа ISO: установщик Windows, гибридный Linux (isohybrid) и другие
- Только съёмные USB-флешки, внутренние и системные диски не показываются
- Схема GPT + UEFI (рекомендуется) или MBR + BIOS
- Windows: FAT32, копирование файлов, разделение install.wim больше 4 ГБ через DISM
- Linux: побайтовая запись ISO и проверка чтением (SHA-256)
- Предупреждение, флажок согласия, ввод буквы диска и тестовый режим
- Создание ISO из папки (ISO9660, Joliet, UDF, Rock Ridge) и загрузочного ISO Windows (oscdimg)
- Проверка контрольных сумм SHA-256, SHA-1 и MD5
- Узбекский, русский и английский; светлая и тёмная тема; работает без интернета

Установщик [BootableUsbYordamchisi-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi-ornatgich.exe) создаёт ярлыки и обновляет старую версию, права администратора не нужны. Файл [BootableUsbYordamchisi.exe](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi.exe) запускается без установки.

## English

A 3-step wizard that makes a bootable USB drive from a Windows or Linux ISO. It also builds ISO images from folders and verifies ISO checksums (SHA-256, SHA-1, MD5). Only removable USB drives are listed, and writing requires several confirmations.

- ISO type detection: Windows installer, Linux hybrid (isohybrid) and others
- Lists removable USB drives only; internal and system disks are never shown
- GPT + UEFI (recommended) or MBR + BIOS partition scheme
- Windows: FAT32, file copy, install.wim over 4 GB split with DISM
- Linux: byte-for-byte ISO write with read-back verification (SHA-256)
- Warning, consent checkbox, typed drive letter and dry-run mode
- ISO from a folder (ISO9660, Joliet, UDF, Rock Ridge) and bootable Windows ISO (oscdimg)
- SHA-256, SHA-1 and MD5 checksum verification
- Uzbek, Russian and English; light and dark themes; works offline

The installer [BootableUsbYordamchisi-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi-ornatgich.exe) adds shortcuts and updates an older version, no administrator rights are needed. The file [BootableUsbYordamchisi.exe](https://github.com/eduhakimov/dasturlar/raw/main/bootable-usb/BootableUsbYordamchisi.exe) runs without installation.

## Litsenziya

© 2026 Bahtiyorjon Hakimov. Faqat shaxsiy foydalanish uchun bepul. Sotish, tijoratda ishlatish, o'zgartirish, kodini tiklash va qayta tarqatish taqiqlanadi: [LICENSE](LICENSE). Uchinchi tomon komponentlari: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
