# Linux Server Projekt

## Ziel

Ich mache einen kleinen Linux Server Projekt um SSH, Ubuntu Server, Docker, Nginx, Firewall, Logs und GitHub Dokumentationen praktisch zu lernen

## Ausgangslage

- Host-System: Ubuntu Desktop auf Laptop
- Benutzer: ada
- Hostname: ada-MacBookAir5-2
- SSH localhost funktioniert
- Ziel: Ubuntu Server VM erstellen und per SSH verbinden

## Lernziele

- Linux-Server verwalten
- SSH-Verbindungen nutzen
- Dienste mit systemctl prüfen
- Docker installieren und Container starten
- Webserver mit Nginx betreiben
- Firewall Grundlagen verstehen
- Logs lesen und Fehler dokumentieren

## Projektfortschritt

### Schritt 0: Projekt gestartet

Ich habe einen Projektordner erstellt, Git vorbereitet (git config --global user.name / user.email) (git init im Ordner) und README.md angelegt.

Nächster Schritt: Ubuntu Server VM aufsetzen. 

### Schritt 1: System prüfen

Ich habe mit lscpu |  grep Virtualization geprüft, ob das System VM's laufen lassen kann
mit free -h nach RAM geschaut um für die VM zu planen
und mit df -h nach verfügbaren Speicher.

Virtualization: VT-x
Arbeitsspeicher: 3 Gb RAM
Freier Speicherplatz: 92 Gb

Da das MacBook Air alt ist und nicht viel RAM hat, 
muss die VM klein gehalten werden
