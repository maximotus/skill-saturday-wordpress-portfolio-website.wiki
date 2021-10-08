# Übersicht

Eigenschaft | Wert
--- | ---
Zusammensetzung | Kein Vertrag (Website wird nicht im Internet erreichbar sein!)
Anzahl Verträge | 0
Vertragsart | keine, lokal auf eigenem Notebook
Kosten | 0€
Vorteile | kostenlos
Nachteile | offline (nur lokal), aufwendige Installation, fehleranfällig
Empfehlung | Nein

# Anleitungen

## Installation des WordPress-Stacks

### WordPress-Stack

WordPress ist eine Software, die verschiedene Programmiersprachen, weitere Frameworks und Programme benutzt, um zu funktionieren. Diese Menge an zusätzlich benötigten Programmen wird WordPress-Stack (auch **AMP**-Stack oder **NMP**-Stack genannt) bezeichnet. Dieser umfasst:
* **A**pache oder **N**ginx (Web-Server)
* **M**ySQL (Datenbank)
* **P**HP (Open Source Skriptsprache)

### Bitnami

[Bitnami](https://bitnami.com/stack/wordpress/installer) ist eine Anwendung, die alle benötigten Komponenten beinhaltet. Quasi eine 1-Klick Installation des WordPress-Stacks.

Diesen lädst du folgendermaßen herunter:
1. Navigiere zu [Bitnami](https://bitnami.com/stack/wordpress/installer) mit deinem Browser und lade dort die Version für dein Betriebssystem herunter.
2. Wähle die Installationssprache aus.
3. Falls eine Antivirus-Warnung kommt, bestätige diese mit "Ja".
4. Nun sollte sich das Dialogfenster fürs Setup öffnen. Drücke dort auf "Weiter".
5. Wähle bei der Komponentenauswahl WordPress und PhpMyAdmin aus. Bestätige anschließend mit "Weiter".
6. Lasse den vor-ausgefüllten Installationspfad so, wie er ist. Erfahrungsgemäß treten beim Ändern von diesem später Probleme auf.
7. Fülle alle Felder für die Registrierung als Administrator aus. Merke dir dein Passwort oder besser: notiere es irgendwo. **Achtung: Für das Passwort werden komischerweise nur alphanumerische Zeichen akzeptiert!**
8. Gib deiner Website einen Namen (lass dich nicht davon verwirren, dass dort "Blog" und nicht "Website" steht).
9. E-Mails muss deine Anwendung nicht verschicken können.
10. Du willst nicht mehr über Bitnami Cloud Hosting erfahren 😜.
11. Bereit zur Installation. Auf "Weiter" klicken. Nun beginnt die Installation, dabei kannst du dich für ein paar Minuten zurücklehnen und dir einen Drink gönnen!
12. Nach erfolgreicher Installation musst du nur noch das Häkchen bei "WordPress packaged by Bitnami ausführen" setzen und auf "Beenden" drücken.
13. Jetzt sollte sich automatisch dein Browser öffnen. Falls nicht, gib einfach mal `127.0.0.1` in die Suchleiste ein. Drücke dann auf "Access WordPress".
14. Die Admin-Oberfläche deiner WordPress-Installation kannst du unter http://http://127.0.0.1/wordpress/wp-login.php aufrufen. Dort musst du dich mit deinem Benutzernamen und deinem Passwort anmelden. Danach kannst du dort die Website designen, doch dazu kommen wir später. **Die erste Lernrunde ist jetzt abgeschlossen und du kannst dir ein paar Snacks & Drinks gönnen oder anderen helfen, die Probleme haben!**
