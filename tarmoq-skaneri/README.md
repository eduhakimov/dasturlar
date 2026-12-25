# Tarmoq skaneri

**Network Scanner** · Сканер сети · 1.1.4

Mahalliy tarmoqdagi qurilmalarni topadi: IP, MAC, ishlab chiqaruvchi (offline baza), nom, ochiq portlar va qurilma turi (kamera, printer, router, kompyuter). Skanerlarni saqlash va taqqoslash, Wake-on-LAN, ping, traceroute va DNS.

[**O'rnatish: TarmoqSkaneri-ornatgich.exe**](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri-ornatgich.exe) · [**O'rnatmasdan ishlatish: TarmoqSkaneri.exe**](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri.exe) · [Dastur sahifasi](https://eduhakimov.github.io/ishlar/d-tarmoq-skaneri.html)

![Tarmoq skaneri](1.webp)
![Tarmoq skaneri](2.webp)

## Imkoniyatlar

- Adapter va subnetni avtomatik aniqlash, ping sweep (cheklangan parallel so'rovlar)
- MAC manzillar ARP jadvalidan, ping'ga javob bermaydigan qurilmalar ham ko'rinadi
- Offline IEEE OUI bazasi: 58 000 dan ortiq ishlab chiqaruvchi
- DNS va NetBIOS nomlari, qurilmaga o'z nomingizni berish
- Portlar bo'yicha tur: kamera (554, 8000, 37777), printer (9100), PC (445, 3389), server (22)
- Qurilma veb-interfeysini bir bosishda ochish
- Skanerlarni saqlash va taqqoslash: yangi, yo'qolgan, IP o'zgargan qurilmalar
- CSV va Excel eksport
- Wake-on-LAN, ping, traceroute, DNS, tashqi IP
- O'zbek, rus, ingliz tillari; yorug' va qorong'i mavzu

## O'rnatish

1. [TarmoqSkaneri-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri-ornatgich.exe) (o'rnatgich) yoki [TarmoqSkaneri.exe](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri.exe) (o'rnatmasdan ishlatiladigan bitta fayl) ni yuklab oling.
2. O'rnatgich yorliqlarni qo'yadi va eski versiyani ustidan yangilaydi, administrator huquqi kerak emas. Ikkinchi fayl esa to'g'ridan to'g'ri ochiladi.
3. Dasturda pullik raqamli imzo yo'q, shuning uchun Windows SmartScreen ogohlantirishi mumkin: **Batafsil → Baribir ishga tushirish**. Fayl nazorat summasi [SHA256.txt](SHA256.txt) da.

Tizim talablari: Windows 10 (1809+) / Windows 11, x64

## Hujjatlar

[Ilmiy maqola](https://eduhakimov.github.io/ishlar/hujjat/tarmoq-skaneri-maqola.html) · [Foydalanish qo'llanmasi](https://eduhakimov.github.io/ishlar/hujjat/tarmoq-skaneri-qollanma.html) · [Uslubiy ko'rsatma](https://eduhakimov.github.io/ishlar/hujjat/tarmoq-skaneri-uslubiy.html)

## Русский

Находит устройства в локальной сети: IP, MAC, производитель (офлайн-база), имя, открытые порты и тип устройства (камера, принтер, роутер, компьютер). Сохранение и сравнение сканов, Wake-on-LAN, ping, traceroute и DNS.

- Автоопределение адаптера и подсети, ping sweep с ограничением параллельных запросов
- MAC-адреса из ARP-таблицы, видны и устройства без ответа на пинг
- Офлайн-база IEEE OUI: более 58 000 производителей
- Имена DNS и NetBIOS, собственные имена устройств
- Тип по портам: камера (554, 8000, 37777), принтер (9100), ПК (445, 3389), сервер (22)
- Открытие веб-интерфейса устройства в один клик
- Сохранение и сравнение сканов: новые, пропавшие, сменившие IP устройства
- Экспорт в CSV и Excel
- Wake-on-LAN, ping, traceroute, DNS, внешний IP
- Узбекский, русский, английский; светлая и тёмная тема

Установщик [TarmoqSkaneri-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri-ornatgich.exe) создаёт ярлыки и обновляет старую версию, права администратора не нужны. Файл [TarmoqSkaneri.exe](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri.exe) запускается без установки.

## English

Finds devices on the local network: IP, MAC, vendor (offline database), name, open ports and device type (camera, printer, router, PC). Saved scans with comparison, Wake-on-LAN, ping, traceroute and DNS.

- Automatic adapter and subnet detection, ping sweep with limited parallel requests
- MAC addresses from the ARP table, including devices that ignore ping
- Offline IEEE OUI database with 58,000+ vendors
- DNS and NetBIOS names, custom device names
- Type by ports: camera (554, 8000, 37777), printer (9100), PC (445, 3389), server (22)
- Open a device web UI in one click
- Saved scans and comparison: new, missing and readdressed devices
- CSV and Excel export
- Wake-on-LAN, ping, traceroute, DNS, public IP
- Uzbek, Russian, English; light and dark themes

The installer [TarmoqSkaneri-ornatgich.exe](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri-ornatgich.exe) adds shortcuts and updates an older version, no administrator rights are needed. The file [TarmoqSkaneri.exe](https://github.com/eduhakimov/dasturlar/raw/main/tarmoq-skaneri/TarmoqSkaneri.exe) runs without installation.

## Litsenziya

© 2026 Bahtiyorjon Hakimov. Faqat shaxsiy foydalanish uchun bepul. Sotish, tijoratda ishlatish, o'zgartirish, kodini tiklash va qayta tarqatish taqiqlanadi: [LICENSE](LICENSE). Uchinchi tomon komponentlari: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
