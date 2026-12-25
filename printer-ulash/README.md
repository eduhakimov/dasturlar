# Printer ulash

**Printer Share** · Подключение принтеров · 3.2.2

Tashkilot tarmog'ida printerni bir kompyuterdan boshqalariga ulashish va ularga ulanish uchun dastur: server va mijozni sozlaydi, drayverni o'rnatadi, chop etish muammolarini aniqlaydi va tuzatadi. Printer Ulash 3.0 ning yangi, xavfsiz versiyasi.

[**O'rnatish: PrinterUlash-ornatgich.exe**](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash-ornatgich.exe) · [**O'rnatmasdan ishlatish: PrinterUlash.exe**](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash.exe) · [Dastur sahifasi](https://eduhakimov.github.io/ishlar/d-printer-ulash.html)

![Printer ulash](1.webp)
![Printer ulash](2.webp)

## Imkoniyatlar

- Ikki yo'l: shu kompyuterdagi printerni ulashish yoki tarmoqdagi printerga ulanish
- Server tarmoqda o'zi topiladi; ulanish 8 belgili bir martalik kod bilan, parol shifrlangan holda uzatiladi
- Drayver Windows omboridan yoki serverdan avtomatik o'rnatiladi; 0x0000011b va 0x00000709 xatolarini chetlab o'tadi
- Diagnostika: Spooler, tarmoq turi, brandmauer, hisob, agent, navbat va PrintService hodisalari; bir tugma bilan tuzatish
- Chop etish navbati: vazifalarni to'xtatish, davom ettirish, qayta chop etish va bekor qilish
- Har bir o'zgarishdan oldin bajariladigan amallar ro'yxati ko'rsatiladi; sinov rejimi (--dry-run)
- Parollar Windows DPAPI bilan shifrlangan; brandmauer faqat mahalliy Xususiy tarmoq uchun ochiladi
- O'zbek, rus, ingliz tillari; yorug' va qorong'i mavzu; to'liq offline

## O'rnatish

1. [PrinterUlash-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash-ornatgich.exe) (o'rnatgich) yoki [PrinterUlash.exe](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash.exe) (o'rnatmasdan ishlatiladigan bitta fayl) ni yuklab oling.
2. O'rnatgich yorliqlarni qo'yadi va eski versiyani ustidan yangilaydi, administrator huquqi kerak emas. Ikkinchi fayl esa to'g'ridan to'g'ri ochiladi.
3. Dasturda pullik raqamli imzo yo'q, shuning uchun Windows SmartScreen ogohlantirishi mumkin: **Batafsil → Baribir ishga tushirish**. Fayl nazorat summasi [SHA256.txt](SHA256.txt) da.

Tizim talablari: Windows 10 (1809+) / Windows 11, x64

## Hujjatlar

[Ilmiy maqola](https://eduhakimov.github.io/ishlar/hujjat/printer-ulash-maqola.html) · [Foydalanish qo'llanmasi](https://eduhakimov.github.io/ishlar/hujjat/printer-ulash-qollanma.html) · [Uslubiy ko'rsatma](https://eduhakimov.github.io/ishlar/hujjat/printer-ulash-uslubiy.html)

## Русский

Программа для общего доступа к принтерам в сети организации: настраивает сервер и клиенты, устанавливает драйвер, находит и исправляет проблемы печати. Новая, защищённая версия Printer Ulash 3.0.

- Два сценария: открыть общий доступ к принтеру этого компьютера или подключиться к сетевому
- Сервер находится в сети автоматически; подключение по одноразовому 8-символьному коду, пароль передаётся в зашифрованном виде
- Драйвер устанавливается из хранилища Windows или с сервера; обход ошибок 0x0000011b и 0x00000709
- Диагностика: Spooler, тип сети, брандмауэр, учётная запись, агент, очередь и события PrintService; исправление одной кнопкой
- Очередь печати: приостановка, продолжение, повторная печать и отмена заданий
- Перед каждым изменением показывается список действий; тестовый режим (--dry-run)
- Пароли зашифрованы Windows DPAPI; брандмауэр открывается только для локальной частной сети
- Узбекский, русский, английский; светлая и тёмная тема; полностью офлайн

Установщик [PrinterUlash-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash-ornatgich.exe) создаёт ярлыки и обновляет старую версию, права администратора не нужны. Файл [PrinterUlash.exe](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash.exe) запускается без установки.

## English

Shares printers across an office network and connects other computers to them: sets up the server and clients, installs drivers, finds and fixes printing problems. A new, hardened version of Printer Ulash 3.0.

- Two paths: share a printer attached to this computer or connect to a network one
- Servers are discovered automatically; pairing uses a one-time 8-character code and the password travels encrypted
- Drivers are installed from the Windows driver store or from the server; works around 0x0000011b and 0x00000709
- Diagnostics: Spooler, network category, firewall, account, agent, queue and PrintService events; one-click fix
- Print queue: pause, resume, restart and cancel jobs
- Every change is listed before it runs; dry-run mode (--dry-run)
- Passwords are protected with Windows DPAPI; the firewall is opened only for the local private network
- Uzbek, Russian, English; light and dark themes; fully offline

The installer [PrinterUlash-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash-ornatgich.exe) adds shortcuts and updates an older version, no administrator rights are needed. The file [PrinterUlash.exe](https://github.com/eduhakimov/dasturlar/raw/main/printer-ulash/PrinterUlash.exe) runs without installation.

## Litsenziya

© 2026 Bahtiyorjon Hakimov. Faqat shaxsiy foydalanish uchun bepul. Sotish, tijoratda ishlatish, o'zgartirish, kodini tiklash va qayta tarqatish taqiqlanadi: [LICENSE](LICENSE). Uchinchi tomon komponentlari: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
