# raport-aktualizacji

Codzienny raport mailowy o pakietach czekających na aktualizację, dla Raspberry Pi OS i Debiana.

Skrypt niczego nie instaluje. Odświeża listy pakietów (`apt-get update`), symuluje `apt-get -s dist-upgrade` i wysyła wynik mailem przez [msmtp](https://marlam.de/msmtp/) i konto Gmail. O tym, kiedy aktualizować, decydujesz sam.

## Przykładowy raport

```
Temat: [raspberrypi] 4 aktualizacje, bezpieczeństwa: 1, jądro/bootloader

raspberrypi: pakiety czekające na aktualizację
2026-12-12 04:10, Debian GNU/Linux 13 (trixie), jądro 6.18.65+rpt-rpi-v8

Do aktualizacji: 4 pakiety, w tym 1 z poprawkami bezpieczeństwa.

JĄDRO, FIRMWARE, BOOTLOADER (2)
  • linux-image-rpi-v8: 1:6.18.20-1+rpt1 → 1:6.18.65-1+rpt1 (Raspberry Pi Foundation)
  • rpi-eeprom: 28.10-1 → 28.41-1 (Raspberry Pi Foundation)
  Przed aktualizacją: /boot/firmware musi być zamontowany (teraz: zamontowany z /dev/sda1).
  Po aktualizacji: restart, żeby ruszyło nowe jądro lub firmware.

POPRAWKI BEZPIECZEŃSTWA (1)
  • openssl: 3.5.1-1 → 3.5.10-1~deb13u1+rpt1 (Raspberry Pi Foundation)

POZOSTAŁE (1)
  • syncthing: 2.1.0 → 2.2.0 (Syncthing)

STAN SYSTEMU
  Restart: niepotrzebny
  /boot/firmware: zamontowany z /dev/sda1
  Wolne miejsce: / 7.2G (zajęte 52%), /boot/firmware 444M (zajęte 14%)
  Listy pakietów: odświeżone

Aktualizacja: sudo apt update && sudo apt full-upgrade
```

Gdy nic nie czeka, temat brzmi `[raspberrypi] brak aktualizacji`.

## Co potrafi

- **Jądro, firmware i bootloader osobno** (`linux-image-*`, `initramfs-tools`, `raspi-firmware`, `rpi-eeprom` i pokrewne), z przypomnieniem, że `/boot/firmware` musi być zamontowany.
- **Poprawki bezpieczeństwa także w wersjach przebudowanych przez Raspberry Pi.** Raspberry Pi wydaje część poprawek Debiana jako własne pakiety (`+rpt` w wersji, źródło archive.raspberrypi.com), więc samo źródło pakietu ich nie zdradza. Pakiet liczy się jako poprawka bezpieczeństwa, gdy repozytorium `*-security` ma wersję nowszą od zainstalowanej.
- **Potrzeba restartu:** wykrywa nowsze jądro zainstalowane, ale nieuruchomione, oraz `/run/reboot-required`.
- **Błędy odświeżania list.** `apt-get update` kończy się sukcesem nawet wtedy, gdy nie pobrał list, więc skrypt sprawdza też komunikaty. Robi 3 próby co 2 minuty, a potem wysyła raport z tematem zaczynającym się od `BŁĄD odświeżania list`.
- Pokazuje też nowe pakiety, które dojdą, pakiety do usunięcia, wstrzymane (*kept back*), zablokowane (`apt-mark hold`) oraz wolne miejsce na `/` i `/boot/firmware`.
- **Domyślnie mail przychodzi codziennie, także gdy nic nie czeka.** Brak maila oznacza wtedy, że coś przestało działać.

## Wymagania

- Debian 13 albo Raspberry Pi OS na nim oparty. Sprawdzone na Raspberry Pi 3 (arm64). Na innym Debianie skrypt też zadziała, tylko sekcja „jądro, firmware, bootloader” rozpoznaje nazwy pakietów Raspberry Pi.
- `msmtp`.
- Konto Gmail z weryfikacją dwuetapową i [hasłem aplikacji](https://myaccount.google.com/apppasswords). Zwykłe hasło do konta nie zadziała.

## Instalacja

```bash
git clone https://github.com/wojciech-urbanowski/raport-aktualizacji.git
cd raport-aktualizacji
sudo apt install msmtp
sudo install -m 755 raport-aktualizacji /usr/local/sbin/
sudo install -m 644 systemd/raport-aktualizacji.service systemd/raport-aktualizacji.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now raport-aktualizacji.timer
sudo raport-aktualizacji --konfiguruj
```

`--konfiguruj` pyta o adres Gmail nadawcy, hasło aplikacji i adres odbiorcy, a potem od razu wysyła próbny raport. Zapisuje przy tym:

| Plik | Zawartość | Prawa |
|---|---|---|
| `/etc/msmtprc` | konto SMTP Gmail, bez hasła | 644 |
| `/etc/msmtp-gmail.haslo` | hasło aplikacji | 600, root |
| `/etc/raport-aktualizacji.conf` | odbiorca i `ZAWSZE_WYSYLAJ` | 644 |

Jeśli `/etc/msmtprc` już istniał, jego kopia trafia do `/etc/msmtprc.przed-raport-aktualizacji`. Hasło może czytać tylko root, więc przez to konto pocztę może wysyłać tylko root.

## Użycie

```bash
sudo raport-aktualizacji --podglad      # raport na ekran, bez wysyłki
sudo raport-aktualizacji                # wyślij raport teraz
sudo raport-aktualizacji --konfiguruj   # zmień nadawcę, hasło albo odbiorcę
```

Ustawienia w `/etc/raport-aktualizacji.conf`:

```sh
MAIL_TO="ja@example.com"   # kilka adresów oddziel przecinkami
ZAWSZE_WYSYLAJ=1           # 0 = mail tylko wtedy, gdy są aktualizacje albo błąd
```

Inna godzina niż 4:10:

```bash
sudo systemctl edit raport-aktualizacji.timer
```

W edytorze wpisz:

```ini
[Timer]
OnCalendar=
OnCalendar=*-*-* 06:30:00
```

Timer ma `Persistent=true`: jeśli komputer był o tej porze wyłączony, raport pójdzie po starcie.

## Gdy raport nie przychodzi

```bash
systemctl list-timers raport-aktualizacji.timer
journalctl -u raport-aktualizacji -n 50
journalctl -t msmtp -n 20
```

## Licencja

[MIT](LICENSE)
