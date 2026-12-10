# X-IT Mouse

[Français](README.md) · [English](README.en.md) · [Español](README.es.md) · **Deutsch**

**Kostenloses, portables Maus-Remapping für Windows – pro physischer Maus, ohne Konto, ohne Telemetrie, ~4 MB.**

X-IT Mouse unterscheidet Ihre Mäuse: Jede *physische* Maus (per Raw Input) erhält ihre eigene Tastenzuordnung, eigene Profile pro Anwendung, einen Aktionsring, Gesten, eine HyperShift-Ebene und einen vollständigen Makro-Editor (einfache Taste, Kombination, drücken, halten – feste Dauer oder *bis Sie die Taste loslassen* –, loslassen, Klick, Verzögerung, Text, Wiederholung/Auto-Fire). Kein Installer, keine Registrierung, keine Cloud: entpacken, starten, Ordner löschen zum Deinstallieren.

![Tastenansicht — G502 X Plus](images/boutons-g502.png)
![Makro-Editor](images/editeur-macros.png)

---

## Warum dieses Tool?

- **4 MB**, portabel: eine einzige Exe, kein Installer, kein Dienst.
- **Kein Konto, keine Telemetrie, keine Netzwerkverbindung.** Die Konfiguration ist eine lokale Datei auf Ihrem Rechner.
- **Profile pro Anwendung UND pro Maus**, mit automatischem Wechsel je nach aktivem Programm.
- **Ausgebaute Makros**: einfache Taste, Kombination, drücken, halten (feste Dauer oder bis Sie die Taste loslassen), loslassen, Klick, Verzögerung, getippter Text, haptische Vibration; Wiederholungsmodi (einmal, N-mal, solange gehalten, Umschalter) und eine Test-Schaltfläche.
- **Aktionsring** (mit Ordnern und Programmen), **Gesten** in 5 Richtungen, **HyperShift-Ebene**.
- Dunkle Oberfläche (derzeit auf Französisch) mit anklickbarem Foto der Maus: Ein Klick auf einen Namen lässt die Taste aufleuchten; ein Klick auf die Taste wählt den Namen aus.

## Download

Siehe die **Releases**: `X-IT-Mouse-1.02.zip` entpacken, `IxItMouse.exe` starten. Die im Archiv enthaltene LIESMICH-Datei erklärt alles, einschließlich der folgenden Hinweise.

## Voraussetzungen und bekannte Grenzen (die ehrliche Liste)

- Nur **Windows 10/11 64-Bit**.
- Basis-Remapping: jede Maus. **Vollständige Umleitung** der Sondertasten (Zurück, Vorwärts, Gesten, Ring): eine Logitech-Maus mit **HID++** an einem Bolt- oder Lightspeed-Empfänger. Entwickelt und getestet an **MX Master 4** und **G502 X Plus**; andere HID++-Modelle können funktionieren, ohne Garantie.
- Virtuelles Gamepad: Der **ViGEmBus**-Treiber ist erforderlich (separat).
- Die Exe ist **nicht signiert**: SmartScreen warnt beim ersten Start („Weitere Informationen“ → „Trotzdem ausführen“). Tools mit Tastatur-/Maus-Hooks ziehen manchmal die Aufmerksamkeit von Antivirenprogrammen auf sich – das ist der normale Mechanismus des Remappings.
- Manche Spiele verbieten Makros und Auto-Fire: Verwendung im Wettkampf auf eigenes Risiko.
- Gemessener Speicherverbrauch auf dem Rechner des Autors: etwa 180 MB im Betrieb.

## Roadmap (kurz)

- Weitere HID++-Modelle anhand von Rückmeldungen erproben.
- Englische Übersetzung der Oberfläche (das Tool ist französisch zuerst).
- Korrekturen, sobald Fehler gemeldet werden.

## Fehler und Ideen

Öffnen Sie ein **Issue** in diesem Repository: Mausmodell, Empfänger, Windows-Version – und was Sie erwartet haben gegenüber dem, was passiert ist.

## Lizenz

**Kostenlose** Software. Das Archiv darf **unverändert** weiterverbreitet werden. Bereitgestellt **ohne jede Garantie**, wie es ist. Der Quellcode wird nicht veröffentlicht.

*X-IT Mouse ist kein Produkt von Logitech und steht in keiner Verbindung zu Logitech.*
