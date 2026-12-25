# Discord bot boshqaruv paneli

**Discord Bot Control Panel** · Панель управления Discord-ботом · 1.0.4

Kompyuterdagi Python yoki Node.js Discord botini boshqarish paneli. Botni konsol oynasisiz ishga tushiradi, jurnalini jonli ko'rsatadi, CPU va RAM ni kuzatadi, qulasa qayta ishga tushiradi. JSON ma'lumot fayllarini tahrirlash, loglarni ko'rish va yordamchi skriptlarni ishga tushirish ham bor.

[**O'rnatish: DiscordBotPanel-ornatgich.exe**](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel-ornatgich.exe) · [**O'rnatmasdan ishlatish: DiscordBotPanel.exe**](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel.exe) · [Dastur sahifasi](https://eduhakimov.github.io/ishlar/d-discord-bot-panel.html)

![Discord bot boshqaruv paneli](1.webp)
![Discord bot boshqaruv paneli](2.webp)

## Imkoniyatlar

- Botni konsol oynasisiz ishga tushirish, to'xtatish va qayta ishga tushirish
- Rangli jonli konsol: stdout, stderr, saqlash va nusxalash
- Ish vaqti, PID, CPU va RAM (barcha bola jarayonlar bilan)
- Qulaganda avtomatik qayta ishga tushirish, har kuni yoki har N soatda rejali qayta ishga tushirish
- JSON muharriri: tekshiruv, saqlashdan oldin zaxira, zaxiradan tiklash
- Log ko'ruvchi: UTF-16 va UTF-8 avtomatik, qidiruv, daraja filtri, jonli kuzatish
- Yordamchi skriptlar (.py, .ps1, .js, .bat) tasdiq bilan ishga tushadi
- token.txt, .env va boshqa maxfiy fayllar ochilmaydi va ko'rsatilmaydi
- O'zbek, rus va ingliz tillari; yorug' va qorong'i mavzu

## O'rnatish

1. [DiscordBotPanel-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel-ornatgich.exe) (o'rnatgich) yoki [DiscordBotPanel.exe](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel.exe) (o'rnatmasdan ishlatiladigan bitta fayl) ni yuklab oling.
2. O'rnatgich yorliqlarni qo'yadi va eski versiyani ustidan yangilaydi, administrator huquqi kerak emas. Ikkinchi fayl esa to'g'ridan to'g'ri ochiladi.
3. Dasturda pullik raqamli imzo yo'q, shuning uchun Windows SmartScreen ogohlantirishi mumkin: **Batafsil → Baribir ishga tushirish**. Fayl nazorat summasi [SHA256.txt](SHA256.txt) da.

Tizim talablari: Windows 10 (1809+) / Windows 11, x64

## Hujjatlar

[Ilmiy maqola](https://eduhakimov.github.io/ishlar/hujjat/discord-bot-panel-maqola.html) · [Foydalanish qo'llanmasi](https://eduhakimov.github.io/ishlar/hujjat/discord-bot-panel-qollanma.html) · [Uslubiy ko'rsatma](https://eduhakimov.github.io/ishlar/hujjat/discord-bot-panel-uslubiy.html)

## Русский

Панель управления локальным Discord-ботом на Python или Node.js. Запускает бота без окна консоли, показывает журнал в реальном времени, следит за CPU и RAM, перезапускает при сбое. Также редактирует JSON-файлы данных, показывает логи и запускает вспомогательные скрипты.

- Запуск, остановка и перезапуск бота без окна консоли
- Цветная консоль: stdout, stderr, сохранение и копирование
- Время работы, PID, CPU и RAM (вместе с дочерними процессами)
- Автоперезапуск при сбое и плановый перезапуск: ежедневно или каждые N часов
- Редактор JSON: проверка, резервная копия перед сохранением, восстановление
- Просмотр логов: UTF-16 и UTF-8 автоматически, поиск, фильтр по уровню, слежение
- Вспомогательные скрипты (.py, .ps1, .js, .bat) запускаются после подтверждения
- token.txt, .env и другие секретные файлы не открываются и не показываются
- Узбекский, русский и английский; светлая и тёмная тема

Установщик [DiscordBotPanel-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel-ornatgich.exe) создаёт ярлыки и обновляет старую версию, права администратора не нужны. Файл [DiscordBotPanel.exe](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel.exe) запускается без установки.

## English

A control panel for a local Python or Node.js Discord bot. It runs the bot without a console window, streams its log, tracks CPU and RAM and restarts it after a crash. It also edits JSON data files, shows log files and runs helper scripts.

- Start, stop and restart the bot without a console window
- Colored live console: stdout, stderr, save and copy
- Uptime, PID, CPU and RAM, including child processes
- Auto-restart after a crash, scheduled restart daily or every N hours
- JSON editor: validation, backup before save, restore from backup
- Log viewer: UTF-16 and UTF-8 detection, search, level filter, live tail
- Helper scripts (.py, .ps1, .js, .bat) run after confirmation
- token.txt, .env and other secret files are never opened or shown
- Uzbek, Russian and English; light and dark themes

The installer [DiscordBotPanel-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel-ornatgich.exe) adds shortcuts and updates an older version, no administrator rights are needed. The file [DiscordBotPanel.exe](https://github.com/eduhakimov/dasturlar/raw/main/discord-bot-panel/DiscordBotPanel.exe) runs without installation.

## Litsenziya

© 2026 Bahtiyorjon Hakimov. Faqat shaxsiy foydalanish uchun bepul. Sotish, tijoratda ishlatish, o'zgartirish, kodini tiklash va qayta tarqatish taqiqlanadi: [LICENSE](LICENSE). Uchinchi tomon komponentlari: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
