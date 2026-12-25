# Drayver zaxiralovchi

**Driver Backup** · Резервное копирование драйверов · 1.0.4

Windows'ni qayta o'rnatishdan oldin uchinchi tomon drayverlarini sinflar bo'yicha papkalarga eksport qiladi, manifest va ZIP arxiv yaratadi, keyin ularni bir bosishda qayta o'rnatadi.

[**O'rnatish: DrayverZaxira-ornatgich.exe**](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira-ornatgich.exe) · [**O'rnatmasdan ishlatish: DrayverZaxira.exe**](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira.exe) · [Dastur sahifasi](https://eduhakimov.github.io/ishlar/d-drayver-zaxira.html)

![Drayver zaxiralovchi](1.webp)
![Drayver zaxiralovchi](2.webp)

## Imkoniyatlar

- Uchinchi tomon drayver paketlari ro'yxati (pnputil), qaysi qurilmada ishlatilishi (WMI)
- Ishlab chiqaruvchi, sinf, versiya, sana; Microsoft drayverlarini yashirish va qidiruv
- Tanlanganlarni sinflar bo'yicha papkalarga eksport (pnputil /export-driver)
- drivers_manifest.json: kompyuter, sana va har bir drayver ma'lumoti
- ZIP arxiv yaratish
- Tiklash: zaxira papkasidan pnputil /add-driver /subdirs /install
- Buyruqlarni oldindan ko'rish va .bat fayl sifatida saqlash
- Administrator huquqini tekshirish va qayta ishga tushirish
- O'zbek, rus, ingliz tillari; yorug' va qorong'i mavzu

## O'rnatish

1. [DrayverZaxira-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira-ornatgich.exe) (o'rnatgich) yoki [DrayverZaxira.exe](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira.exe) (o'rnatmasdan ishlatiladigan bitta fayl) ni yuklab oling.
2. O'rnatgich yorliqlarni qo'yadi va eski versiyani ustidan yangilaydi, administrator huquqi kerak emas. Ikkinchi fayl esa to'g'ridan to'g'ri ochiladi.
3. Dasturda pullik raqamli imzo yo'q, shuning uchun Windows SmartScreen ogohlantirishi mumkin: **Batafsil → Baribir ishga tushirish**. Fayl nazorat summasi [SHA256.txt](SHA256.txt) da.

Tizim talablari: Windows 10 (1809+) / Windows 11, x64

## Hujjatlar

[Ilmiy maqola](https://eduhakimov.github.io/ishlar/hujjat/drayver-zaxira-maqola.html) · [Foydalanish qo'llanmasi](https://eduhakimov.github.io/ishlar/hujjat/drayver-zaxira-qollanma.html) · [Uslubiy ko'rsatma](https://eduhakimov.github.io/ishlar/hujjat/drayver-zaxira-uslubiy.html)

## Русский

Перед переустановкой Windows экспортирует сторонние драйверы по папкам классов, создаёт манифест и ZIP-архив, а затем восстанавливает их одним нажатием.

- Список сторонних пакетов драйверов (pnputil) и устройств, которые их используют (WMI)
- Поставщик, класс, версия, дата; скрытие драйверов Microsoft и поиск
- Экспорт выбранных по папкам классов (pnputil /export-driver)
- drivers_manifest.json: компьютер, дата и данные каждого драйвера
- Создание ZIP-архива
- Восстановление из папки: pnputil /add-driver /subdirs /install
- Предпросмотр команд и сохранение в .bat
- Проверка прав администратора и перезапуск
- Узбекский, русский, английский; светлая и тёмная тема

Установщик [DrayverZaxira-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira-ornatgich.exe) создаёт ярлыки и обновляет старую версию, права администратора не нужны. Файл [DrayverZaxira.exe](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira.exe) запускается без установки.

## English

Before reinstalling Windows, exports third-party drivers into class folders with a manifest and ZIP archive, then reinstalls them in one click.

- Third-party driver packages (pnputil) and the devices that use them (WMI)
- Provider, class, version, date; hide Microsoft drivers, search
- Export selected drivers into class folders (pnputil /export-driver)
- drivers_manifest.json with computer, date and per-driver details
- ZIP archive creation
- Restore from a backup folder: pnputil /add-driver /subdirs /install
- Preview commands and save them as a .bat file
- Administrator rights check and restart
- Uzbek, Russian and English interface; light and dark themes

The installer [DrayverZaxira-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira-ornatgich.exe) adds shortcuts and updates an older version, no administrator rights are needed. The file [DrayverZaxira.exe](https://github.com/eduhakimov/dasturlar/raw/main/drayver-zaxira/DrayverZaxira.exe) runs without installation.

## Litsenziya

© 2026 Bahtiyorjon Hakimov. Faqat shaxsiy foydalanish uchun bepul. Sotish, tijoratda ishlatish, o'zgartirish, kodini tiklash va qayta tarqatish taqiqlanadi: [LICENSE](LICENSE). Uchinchi tomon komponentlari: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
