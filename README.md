# Sanskrit-Morphologietrainer

🚀 **[Live-App im Browser öffnen](https://t-kintaert.github.io/sanskrit-morphology-trainer/)**

[Deutsch](#projektinformationen-de) | [English](#project-information-en)

---

## Projektinformationen (DE)

**Version:** Sanskrit-Morphologietrainer 3.21.0  
**Konzeption:** Thomas Kintaert (Institut für Südasien-, Tibet- und Buddhismuskunde [ISTB], Universität Wien)  
**Erstellungszeitraum:** Jänner – Dezember 2026

### Inhalt
Trainer für die Deklination und Konjugation des Sanskrit: Paradigmen anlegen oder importieren, ansehen, als PDF drucken und in mehreren Übungsformen (Quiz, Verortung, Flashcards, Vollständige Flexion) mit Wiederholungssystem üben. Eine ausführliche Anleitung findet sich im Info-Fenster der App.

### Online-Bibliothek
Über das Wolkensymbol in der App lassen sich Paradigmen-Sammlungen aus dem Ordner `collections` hinzufügen, derzeit:
*   **Sanskrit-Deklination und -Konjugation nach Ruppel 2017:** Paradigmen nach Antonia Ruppel, *The Cambridge Introduction to Sanskrit*. Cambridge: Cambridge University Press 2017. Bei Ruppel nicht gedruckte Formen sind nach ihren Regeln ergänzt oder (gekennzeichnet) übernommen aus William Dwight Whitney, *A Sanskrit Grammar*. 2nd ed. Leipzig: Breitkopf und Härtel 1889.

### Technische Umsetzung
Diese Anwendung wurde im dialogischen Prozess mit Künstlicher Intelligenz entwickelt. Die Programmierung wurde durch den Einsatz der Google-Gemini-Modelle 3 (Flash und Pro, inkl. der Gemini-Funktion Canvas) sowie der Claude-Modelle Sonnet 4.6, Sonnet 5, Sonnet 5.5 und Opus 5.5 ermöglicht.

### Schriftarten und Umwandlung
Eingebettete Schriften (Inter und Gelasio) für die korrekte Darstellung der Diakritika. Für Devanāgarī stehen neun eingebettete Schriften zur Wahl (Sanskrit 2020U, Sanskrit 2003, Siddhanta, Siddhanta Calcutta, Jaini, Jaini Purva, Shobhika Regular und Bold, Tiro Devanagari Sanskrit). Die Umwandlung zwischen IAST und Devanāgarī erfolgt mit der Bibliothek Sanscript.js (MIT-Lizenz).

### Lokaler Start
Die App ist eine einzelne HTML-Datei und läuft auch ohne Internetverbindung direkt im Browser. Die aktuelle Version kann im Info-Fenster der Online-App heruntergeladen werden.

### Datenschutz
Alle Daten werden nur lokal im Browser gespeichert. Die Schriften sind in die Datei eingebettet. Nur beim Öffnen der Online-Bibliothek lädt die App Daten von GitHub Pages; dabei wird technisch bedingt die IP-Adresse an GitHub übertragen.

### Lizenz
CC BY-NC-SA 4.0.

---

## Project Information (EN)

**Version:** Sanskrit Morphology Trainer 3.21.0  
**Conceptualization:** Thomas Kintaert (Department of South Asian, Tibetan and Buddhist Studies [ISTB], University of Vienna)  
**Creation period:** January – December 2026

### Content
A trainer for Sanskrit declension and conjugation: create or import paradigms, view them, print them as PDF and practise them in several exercise types (Quiz, Placement, Flashcards, Full inflection) with a spaced-repetition system. A detailed guide is available in the app's information window.

### Online library
Via the cloud icon in the app, paradigm collections from the `collections` folder can be added, currently:
*   **Sanskrit declension and conjugation after Ruppel 2017:** paradigms after Antonia Ruppel, *The Cambridge Introduction to Sanskrit*. Cambridge: Cambridge University Press 2017. Forms not printed by Ruppel are supplied according to her rules or (marked as such) taken from William Dwight Whitney, *A Sanskrit Grammar*. 2nd ed. Leipzig: Breitkopf and Härtel 1889.

### Technical implementation
This application was developed in a dialogic process with Artificial Intelligence. Programming was made possible through the use of the Google Gemini 3 models (Flash and Pro, incl. the Gemini Canvas feature) and the Claude models Sonnet 4.6, Sonnet 5, Sonnet 5.5 and Opus 5.5.

### Fonts and transliteration
Embedded fonts (Inter and Gelasio) for correct diacritic display. Nine embedded fonts are available for Devanāgarī (Sanskrit 2020U, Sanskrit 2003, Siddhanta, Siddhanta Calcutta, Jaini, Jaini Purva, Shobhika Regular and Bold, Tiro Devanagari Sanskrit). Transliteration between IAST and Devanāgarī uses the Sanscript.js library (MIT license).

### Local start
The app is a single HTML file and also runs directly in the browser without an internet connection. The current version can be downloaded from the information window of the online app.

### Privacy
All data are stored only locally in the browser. The fonts are embedded in the file. Only when the online library is opened does the app load data from GitHub Pages; for technical reasons, your IP address is then transmitted to GitHub.

### License
CC BY-NC-SA 4.0.
