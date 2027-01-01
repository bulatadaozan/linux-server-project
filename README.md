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

### Schritt 2: VM aufsetzen

Nach dem Download der Ubuntu-Server-ISO und Installation von VirtualBox konnte ich die VM aufsetzen.

Virtualbox: 7.2.14
ISO: ubuntu-26.04-live-server-amd64.iso
RAM: 1024MB
CPU: 1
Festplatte: 20GB (dynamische alloziert) als VDI

Dynmaische Allozierung gibt der VM 20GB, nimmt diese aber nicht direkt vom System weg.
Um sich mit der VM zu verbinden habe ich zuerst folgende Netzwerkeinstellungen eingerichtet.

Netzwerkmodus: NAT
Portweiterleitung für SSH
	Name: SSH
	Protokoll: TCP
	Host-IP: leer
	Host-Port: 2222
	Gast-IP: leer
	Gast-Port: 22

Danach konnte ich die VM starten und damit auch den Ubuntu Installer.

### Schritt 3: Ubuntu Server starten

Während der Installation von Ubuntu Server 26.04 traten wiederholt Fehler auf. 
Auch ein Wechsel auf Ubuntu Server 24.04 führte nicht zum Erfolg.

Anschließend erhöhte ich den zugewiesenen Arbeitsspeicher auf 1.536 MB. 
Die CPU- und Festplatteneinstellungen blieben unverändert. 
Da auch dieser Versuch scheiterte, testete ich Debian mit denselben Ressourceneinstellungen.

Auch damit konnte das Installationsproblem nicht behoben werden. Die genaue Fehlerursache konnte ich nicht feststellen.

Aufgrund der begrenzten Hardware-Ressourcen habe ich mich entschieden, das Projekt mit einer Cloud-VM fortzusetzen.

### Schritt 4: Cloud Umgebung vorbereiten

Da ich bereits für die AZ-900 Zertifizierung lerne, würde ich gerne daran anknüpfen um mein bislang theoretisches Wissen in die Praxis umzusetzen.

#### Schritt 4.1: Azure Abbonement, Ressourcengruppe

Durch Azure For Students erhalte ich einen kostenlosen Kredit.
Daraufhin erstellte ich eine Ressourcengruppe für Virtuelle Maschinen um Ressourcen in Zukunft sorgfältig zu ordnen.

Abonnement: Azure For Students
Ressourcengruppe: VirtualMachines
Standort: West Europe

#### Schritt 4.2: Kostenkontrolle

Um zu vermeiden, dass mein Guthaben durch versehentlich laufende Ressourcen verbraucht wird,
richte ich ein monatliches Budget mit mehreren Warnschwellen ein.

Budgethöhe: 10€
Warnschwelle 1: 50% des Budgets
Warnschwelle 2: 80% des Budgets
Warnschwelle 3: 100% des Budgets

Nun stehen sowohl Ressourcengruppe als auch Kostenkontrolle.
Als nächster Schritt wird die VM aufgesetzt.

### Schritt 5: VM aufsetzen

#### Schritt 5.1 Grundlagen + Datenträger

In meinem Azure-For-Students Abo habe ich eine Ressourcengruppe VirtualMachines erstellt. In ihr wird die VM linux-server-vm liegen,
wieder mit Ubuntu Server 24.04 LTS. Die VM hat folgende Größe:

VM-Größe: Standard B2ls_v2
RAM: 4 GB
CPU: 2 vCPUs
Betriebssystemdatenträger: 30 GB Standard SSD
Verfügbarkeitsoptionen: Keine Infrastrukturredundanz erforderlich
Sicherheitstyp: VMs mit vertrauenswürdigem Start
Benutzername: azureuser

Die VM wird nur grundlegende Serveraufgaben bekommen weshalb ich kleinere Größen wähle um Kosten zu sparen.
Aus dem gleichen Grund verwende ich keine Verfügbarkeitszonen. Auf die zusätzlichen Sicherheitsfunktionen von Trusted Launch greif ich zu
Um letzlich auf die VM zuzugreifen werde ich den SSH Port (22) und zunächst nur diesen erlauben.

#### Schritt 5.2 Networking

Nachdem eine neue IP-Adresse erstellt wird wähle ich folgende Netzwerk Einstellungen

Virtuelles Netzwerk: linux-server-vnet
Subnet: default
NIC-NSG: Erweitert
NSG: linux-server-vm-nsg

Die Netzwerksicherheitsgruppe kommt mit Sicherheitsregeln inklusive die für die SSH-Verbindung und ihren Port 22

Aufgrund der Einschränkungen meines Studentenabos und der VM Einstellung kann man in den nächsten Schritte einige Optionen nicht nutzen
zum Beispiel Entra ID, automatisches herunterfahren etc. welches für mein Ziel allerdings nicht notwendig sind.


### Schritt 6 VM Server Konfigurationen

Ich verbinde mich mit der Vm mit meinem private key, den Nutzernamen und die ip Adresse der VM
ssh -i ~/.ssh/linux-server-vm_key.pem azureuser@<VM_IP>

![SSH-Login in die Azure-VM](images/SSHLogin.png)

#### Schritt 6.1 Paket- und Kernelupgrades

Ich bringe meine VM auf den neusten Stand mit Sudo apt Update und Upgrade

![Teil vom Upgrade Output](images/UpgradeOutput.png)

Der Output empfiehlt einen Neustart um das neue Kernel 7.0.0-1027-azure zu laden, was ich mit sudo reboot machen werde.
Danach kann ich mit uname -r die Kernelversion ansehen

![uname -r vorm reboot](images/KernelPreBoot.png)

![uname -r nach dem reboot](images/KernelPostBoot.png) 

Mit Systemctl status unattended-upgrades kann ich prüfen ob automatische Sicherheitsupdates aktiv sind. In meinem Fall sind diese aktiv und ich brauche nichts
zu ändern

![Status vom unattended-upgrades](images/UnattendedUpgrades.png)

### Schritt 7 Deploy-Nutzer und Website Ordner

Ich will am Ende vom Projekt eine laufende Website haben, die in einem Ordner liegt. Zugriff zu diesem Ordner erfolgt durch einen Nutzer namens Deploy.
Später wird dieser einen SSH-Schlüssel bekommen mit dem man dann durch den User auf die Website zugreifen kann, deshalb kriegt er noch keinen Passwort
Danach mach ich einen Ordner in dem die Website liegen wird und mache deploy zu dem Besitzer des Ordners.
Er wird nur die Ordnerrechte bekommen und sonst nichts wegen dem Prinzip Least Privilege: Jeder bekommt nur die Rechte die er braucht.
Sollte sein Zugriff geknackt werden, ist nicht gleich der Ganze Server betroffen.

![Deploy Nutzer und Website Ordner](images/DeployAndDir.png)

### Schritt 8 SSH absichern

Weil die VM über das Internet per SSH erreichbar ist, möchte ich den Zugang weiter einschränken.

#### Schritt 8.1 Root und Passwort Login

zuerst prüfe ich die aktuellen Einstellungen

![Einstellungen zu Beginn](images/EinstellungsStand.png)

Passwortanmeldung ist bereits aus, allerdings kann man sich noch bei root 'ohne Passwort' anmelden was heißt dass man sich mit dem Key bei root einloggen kann.
Das ändere ich mit einer config Datei '10-hardening.conf' im '/etc/ssh/sshd_config.d' wo auch andere config Dateien liegen. 
Darin übernehme ich die 2 korrekten Einstellung und ändere die 'permitrootlogin' von 'without-password' zu 'no'

![config Datei im sshd_config.d Ordner](images/ConfigDatei.png)

Diese werden beim Start vom sshd eingelesen und die darin liegenden Einstellungen werden übernommen. 
Bei config Dateien bilden die Zahlen die Priorität wie sie gelesen werden und falls ähnliche Einstellungen in unterschiedlichen Dateien liegen, 
zählt der erste Wert. Das ist der Grund für die 10.
Hardening ist frei gewählt, steht für Härtung für spätere Sortierung.

Die Datei prüfe ich mit sudo sshd -t. Die Leere Zeile zeigt dass es keine Probleme gibt und die Konfiguration klappen würde.
Die Konfiguration wird erst übernommen bei einem Neustart von sshd was ich mit systemctl restart sshd mache.

![Neustart von sshd](images/NeustartMitConfig.png)

Die Leere Zeile zeigt erneut dass es keine Probleme gab und die Konfigurationen übernommen wurden. Den Login teste ich mit einem zweiten Terminal
und rufe auf diesem die Einstellungen mit dem selben Befehl wieder auf.

![Einstellungen nach Neustart auf zweiten Terminal](images/ZweiterTerminal.png)

Der Login hat geklappt und die gewünschten Einstellungen wurden übernommen. Wenn es ein Problem gäbe oder ich einen Fehler gemacht hätte,
wie bsp. 'pubkeykeyauthentication' auf 'no' gesetzt, dann hätte ich mich nicht mit dem public key anmelden können.
Deshalb ist es wichtig bei diesem Schritt den ersten Terminal nicht zu schließen weil ich mich in diesem Fall ausgesperrt hätte.
Da der Login aber problemlos verlief, kann ich den alten Terminal schließen.

#### Schritt 8.2 fail2ban

fail2ban ist ein Sicherheitsprogramm der bei mehreren falschen Anmeldeversuchen die Ip-Adresse sperrt und SSH Logs speichert.
Es ist ein fertiges Installationspaket weshalb es mit apt update und upgrade installiert werden kann.

![fail2ban Installation](images/fail2banInstallation.png)

Die oberen Meldungen nach dem upgrade zeigen dass kein Neustart oder Reboot nötig ist.
Nach dem aktivieren mit '--now' startet fail2ban direkt und ab jetzt bei jedem hochfahren automatisch.

![fail2ban Status](images/fail2banStatus.png) 

### Schritt 9 Firewall

#### Schritt 9.1 Firewall auf dem Server

mit 'ufw' lege ich fest welche Verbindungen akzeptiert werden. Alle anderen werden blockiert.

![ufw Ports](images/ufwPorts.png)

SSH muss vor dem einschalten erlaubt werden um mich nicht auszusperren. 
Um das zu testen hab ich wieder nach der Aktivierung einen zweiten Terminal genutzt und die Anmeldung funktioniert.
Port 80 und 443 sind für die Website.

![ufw Aktivierung und Status](images/ufwAktivierung.png)

#### Schritt 9.2 Vergleich mit Azure-NSG

Vor der VM sitzt die Azure-NSG. Eine Verbindung geht ein wenn die beiden Firewalls diese erlaubt.

![Azure-NSG Ports](images/AzureNSG.png)

Port 22 für SSH ist offen. Später, wenn Nginx läuft, öffne ich Port 80 weil er gerade noch nicht nötig ist.

### Schritt 10 Logs + Überwachung

Ich lasse mir bisherigen 20 SSH Logs ausgeben und schaue ob es neben meinen Anmeldungen noch andere Versuche gab.

![Letzten 20 SSH-Logs](images/SSHLogs.png)

Es gab Anmeldeversuche als root, Port-Scans und andere. Alle wurden abgelehnt weil sie nicht den Schlüssel haben.
Ich benutze fail2ban um zu gucken ob es reagiert hat.

![fail2ban Protokoll](images/SSHLogsUndfail2ban.png)

Es hat die fehlgeschlagenen Anmeldungen protokolliert aber noch keine IP-Adressen blockiert. Vermutlich weil die Bots zu langsam sind.
Um noch weiteren Schutz zu gewähren werde ich die Azure-NSG strenger setzen, damit Bots nicht verbinden können.

![Azure-NSGAnpassung](images/AzureNSGAnpassung.png)

Anstelle von vorhin 'Any' wird für den Login nur noch meine IP-Adresse erlaubt. Die gelbe Warnung vorhin sagte dass Port 22 fürs Internet offen ist und nun nicht mehr.
Ich teste erneut die Verbindung auf einem zweiten Terminal und die Verbindung klappt.
Nun warte ich ein wenig und werde mir wieder die Logs anzeigen lassen um zu sehen ob die NSG Regel funktioniert.

![SSH-Logs nach NSG Anpassung](images/SSHLogsDanach.png)

Seit der NSG Anpassung gab es keinen weiteren Versuch mehr außer meinen eigenen. Davor gab es alle paar Minuten Versuche doch jetzt nicht mehr was der Beweis ist.
Hiermit ist der Server mit dem Prinzip Defense in Depth geschützt: Mehrere Schichten (NSG, ufw, fail2ban, SSH nur mit key) sichern ihn ab. Fällt eine aus,
schützen die anderen weiter.
