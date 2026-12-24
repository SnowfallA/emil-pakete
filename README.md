# EMIL – Einsatzmonitoring Linux

> **In Entwicklung.** EMIL ist noch nicht für andere Feuerwehren vorgesehen. Pakete und Skripte liegen hier, damit der
> Server der eigenen Feuerwehr sie laden kann. Alles kann sich noch ändern.

Einsatzmonitoring für Feuerwehren: Einsätze vom WAS und aus der LFK, Alarmierung per App und E-Mail,
Einsatzausdrucke, Einsatzkartei, Alarmpläne, Atemschutzüberwachung, Termine und Weboberfläche. Läuft als Dienst auf
Debian (amd64 und arm64), am einfachsten in einem Container auf Proxmox.

Hier liegen nur die fertigen Pakete und Installationsskripte – unter [Releases](../../releases/latest).

## Proxmox: ein Befehl

In der Shell des Proxmox-Hosts als root:

```bash
bash -c "$(curl -fsSL https://github.com/SnowfallA/emil-pakete/releases/latest/download/emil.sh)"
```

Das Skript fragt alles ab und zeigt vor dem Anlegen eine Übersicht, in der sich jede Angabe noch ändern lässt:

1. Auswahl: neuen Container anlegen, neue Version einspielen, Einstellungen ändern, root-Passwort setzen, Netz der
   WAS-Endstelle einrichten, Zugang von außen einrichten (HTTPS mit Caddy in einem eigenen Container)
2. Container: Nummer, Name, Adresse (oder dhcp), Speicher, Kerne, Arbeitsspeicher, Platte, root-Passwort
3. Netz der WAS-Endstelle: zweite Netzwerkkarte mit einer Adresse aus `192.168.130.x` (Vorgabe, abwählbar)
4. Danach im Container die Einrichtung von EMIL: Feuerwehr, Erreichbarkeit, Datenbank, WAS, Drucker, E-Mail, LFK,
   Einsatz-App

Am Ende stehen die Adresse der Weboberfläche und das Passwort für die erste Anmeldung (Benutzer `admin`).

Derselbe Befehl später noch einmal: neue Version einspielen oder Einstellungen ändern. Direkt geht es auch:

```bash
bash -c "$(curl -fsSL https://github.com/SnowfallA/emil-pakete/releases/latest/download/emil.sh)" emil --update 120
bash -c "$(curl -fsSL https://github.com/SnowfallA/emil-pakete/releases/latest/download/emil.sh)" emil --help
```

Voraussetzungen: Proxmox VE 8 oder 9, Internet am Host und im Container. Angelegt wird ein unprivilegierter
Debian-13-Container (2 Kerne, 2 GB Arbeitsspeicher, 16 GB Platte als Vorgabe).

## Proxmox: neuer Server komplett

Datenbank (PostgreSQL), Mobil-Dienst der Atemschutz-Verwaltung und EMIL in je einem Container, mit einem Befehl.
EMIL wird dabei mit dem Mobil-Dienst gekoppelt: Die Atemschutzüberwachung in der Weboberfläche nimmt Träger und
Geräte aus der Atemschutz-Verwaltung und übergibt abgeschlossene Überwachungen dorthin. Auf Wunsch kommt ein vierter
Container dazu: Caddy macht EMIL über HTTPS aus dem Internet erreichbar, für die App am Handy.

```bash
bash -c "$(curl -fsSL https://github.com/SnowfallA/emil-pakete/releases/latest/download/emil-komplett.sh)"
```

Die Passwörter der Datenbank und die erste Anmeldung bei EMIL stehen danach auf dem Proxmox-Host in
`/root/emil-zugangsdaten-<Datum>.txt`. **In einen Passwortmanager übernehmen und die Datei danach löschen.**

Vorher fragt das Skript, ob es die Grundeinstellungen von Proxmox VE 8 oder 9 anpassen soll; jeder Punkt ist einzeln
wählbar: Debian-Quellen richtigstellen, Enterprise-Repository aus, No-Subscription-Repository an (auch für Ceph),
Test-Repository eintragen (ausgeschaltet), Hinweis „No valid subscription“ aus (bleibt es auch nach Updates),
Proxmox VE aktualisieren. Die alten Paketquellen sichert es vorher nach `/root/emil-apt-sicherung-<Datum>`.
Nur diesen Teil, ohne Container:

```bash
bash -c "$(curl -fsSL https://github.com/SnowfallA/emil-pakete/releases/latest/download/emil-komplett.sh)" emil --nur-proxmox
```

## Eigener Rechner, VM oder Raspberry Pi

Debian 12/13, Ubuntu oder Raspberry Pi OS (64 Bit):

```bash
sudo bash -c "$(curl -fsSL https://github.com/SnowfallA/emil-pakete/releases/latest/download/emil-installieren.sh)"
```

Installiert das Paket oder spielt eine neue Version ein und startet die Einrichtung. Einstellungen später ändern:
`sudo emil-einrichten`.

## Von Hand

Paket aus dem [neuesten Release](../../releases/latest) laden und installieren, dann einrichten:

```bash
sudo apt install ./emil_<version>_amd64.deb
sudo emil-einrichten
```

## Dateien eines Releases

| Datei | Zweck |
|---|---|
| `emil_<version>_amd64.deb` | EMIL für PC, Server, Proxmox |
| `emil_<version>_arm64.deb` | EMIL für Raspberry Pi und andere ARM-Rechner (64 Bit) |
| `emil.sh` | Ein-Befehl-Einrichtung auf einem Proxmox-Host (lädt `emil-lxc.sh`) |
| `emil-komplett.sh` | Neuer Server auf einem Proxmox-Host: auf Wunsch die Grundeinstellungen von Proxmox VE, dann Datenbank, Mobil-Dienst und EMIL in je einem Container |
| `emil-lxc.sh` | Container anlegen, aktualisieren, einrichten (`--help` zeigt alle Angaben) |
| `emil-installieren.sh` | Installation und Einrichtung direkt auf dem Zielrechner |
| `emil-altdaten_<version>_linux-*.tar.gz` | Werkzeug für die Datenübernahme aus dem bisherigen System |
| `EMIL-App_<version>.apk` | EMIL-App für Android |
| `emil-monitor_<version>_all.deb`, `emil-monitor-kiosk_<version>_all.deb` | EMIL-Monitor (Anzeige für den Bildschirm im Feuerwehrhaus) für Debian und Raspberry Pi OS; der Kiosk zeigt ihn im Vollbild am Fernseher |
| `emil-monitor-pi.sh` | EMIL-Monitor auf einem Raspberry Pi einrichten: `sudo ./emil-monitor-pi.sh --pakete github:SnowfallA/emil-pakete` (`--help` zeigt alle Angaben) |
| `EMIL-Monitor-Windows.zip` | EMIL-Monitor für Windows, ohne Installation |
| `SHA256SUMS` | Prüfsummen: `sha256sum -c SHA256SUMS` |

Daten und Einstellungen bleiben bei einem Update erhalten (`/var/lib/emil`, `/etc/emil/emil.json`).

© David Luger. Lizenzen der enthaltenen fremden Bestandteile: im Paket unter `/usr/share/doc/emil/copyright`.
