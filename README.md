# Vokabeltrainer – Lern-App mit Kamera-Import und Gamification

Plattformübergreifende App zum Vokabellernen in kurzen Einheiten. Vokabeln lassen sich abfotografieren, offline übersetzen und in eigene Listen übernehmen; XP, Lernserien und eine Bestenliste sollen zum regelmäßigen Lernen motivieren.

Entstanden als Prüfungsleistung im Modul *Mobile Applikationen* an der FH Südwestfalen (März 2026) im Team mit [Carlo Iuliano](https://github.com/Carlo2903) und Melih Acar.

> **Hinweis:** Dieses Repository zeigt den gemeinsamen Projektstand aus dem Modul. Spätere Weiterentwicklungen im Original-Repository sind nicht enthalten.

<p align="center">
  <img width="250" alt="Bestenliste" src="https://github.com/user-attachments/assets/d2a3aab7-ce2b-43c1-af0b-eaa042c65772" />
  &nbsp;&nbsp;&nbsp;
  <img width="250" alt="Text aus Bild scannen" src="https://github.com/user-attachments/assets/4a1fa1a5-2c83-4e3f-ad2c-4a4af921b57f" />
  &nbsp;&nbsp;&nbsp;
  <img width="250" alt="Training starten" src="https://github.com/user-attachments/assets/8937a410-0bfb-453e-9609-0ab7d87751b5" />
</p>

## Funktionen

- **Kamera-Import:** Foto einer Vokabelliste aufnehmen, Text auf dem Gerät erkennen, Wörter auswählen, offline übersetzen und nach einer Vorschau übernehmen.
- **Vokabellisten je Sprachpaar** mit Stapelsystem: Vokabeln wandern bei richtiger Antwort von *Training* über *Wiederholung* zu *Gelernt*.
- **Lernsitzungen** mit Tagesziel und Erinnerung per lokaler Benachrichtigung.
- **Gamification:** XP für den Lernfortschritt, Level mit Level-up-Anzeige, tägliche Lernserien, Erfolge und eine Bestenliste der besten 100 Nutzer.
- **Smart Suggest:** Vorschläge beim Anlegen neuer Vokabeln.
- **Konto:** Registrierung mit E-Mail oder Google, Passwort zurücksetzen, Profil und Einstellungen.

## Architektur

```mermaid
flowchart LR
    UI["Flutter-Oberfläche"] --> P["Provider<br/>ChangeNotifier"]
    P --> S["Services"]
    S --> FB["Firebase Auth<br/>Cloud Firestore"]
    S --> ML["Google ML Kit<br/>auf dem Gerät"]
```

- **Zustand:** Provider (`ChangeNotifier`) für Anmeldung, Vokabeln, Lernsitzung, Sprache und Gamification.
- **Daten:** Cloud Firestore mit `users/{uid}/vocabLists/{sprachpaar}/vocabularies/{id}` je Nutzer sowie einer gemeinsamen Sammlung `global_catalog`.
- **Texterkennung und Übersetzung:** Google ML Kit läuft vollständig auf dem Gerät; Übersetzungsmodelle werden je Sprache einmalig geladen.

## Mein Beitrag

- **Kamera-Import:** Der ML-Kit-`TextRecognizer` liefert Textblöcke, die in einzelne Wörter zerlegt und bereinigt werden; Nutzer wählen die gewünschten Wörter als Chips aus. Quell- und Zielsprache ergeben sich aus dem Sprachpaar, fehlende Übersetzungsmodelle werden vor der ersten Übersetzung geladen, Fehler erscheinen in der Oberfläche statt still verworfen zu werden.
- **Gamification:** XP- und Levelberechnung, Lernserien, Erfolge und die Bestenliste. Level-ups meldet der Gamification-Provider über einen Broadcast-Stream, auf den die Oberfläche mit einer eigenen Ansicht reagiert.
- **Release-Build:** In der Android-Release-Version verhinderte die Code-Minimierung (R8) das Laden der ML-Kit-Klassen; eigene Keep-Regeln in `proguard-rules.pro` beheben das.

## Teamleistung

- [Carlo Iuliano](https://github.com/Carlo2903): Grundarchitektur, Dashboard, Vokabelverwaltung mit Stapelsystem, Lernsitzungen mit Tagesziel und Erinnerungen, Smart Suggest, Einstellungen.
- Melih Acar: Anmeldung und Registrierung mit E-Mail und Google, Passwort-Reset.

Die Beiträge aller Autoren sind in der Commit-Historie nachvollziehbar.

## Technologien

| | |
|---|---|
| App | Flutter, Dart, Provider, go_router |
| Backend | Firebase Authentication, Cloud Firestore, Google Sign-In |
| Gerätefunktionen | Google ML Kit (Text Recognition, Translation), Kamera/Galerie, lokale Benachrichtigungen |

## Lokales Setup

**Voraussetzungen:** Flutter SDK, ein eigenes Firebase-Projekt, ein Android-Gerät oder Emulator mit Kamera.

```bash
git clone https://github.com/isham002/vokabeltrainer.git
cd vokabeltrainer
flutter pub get
```

1. Firebase Authentication (E-Mail/Passwort, optional Google) und Cloud Firestore im eigenen Projekt aktivieren.
2. Die eigene Konfiguration hinterlegen, z. B. mit `flutterfire configure`, oder `android/app/google-services.json` ersetzen. Die Datei im Repository gehört zum ursprünglichen Projekt und ist für eigene Builds nicht vorgesehen.
3. App starten: `flutter run`

## Projektstatus und Einschränkungen

Abgeschlossenes Studienprojekt (Stand März 2026), keine Weiterentwicklung in diesem Repository:

- Automatisierte Tests fehlen bis auf einen Platzhalter.
- Die Firestore-Sicherheitsregeln sind nicht im Repository versioniert.
- Profil- und Bestenlistendaten liegen im selben Dokument; für einen produktiven Betrieb gehört die Bestenliste in eine eigene, öffentlich lesbare Sammlung.
- Die Texterkennung ist auf lateinische Schrift ausgelegt.

## Lizenz

MIT, mit Zustimmung aller Autoren. Details in [`LICENSE`](LICENSE).
