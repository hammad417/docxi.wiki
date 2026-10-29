[English](Home) · [简体中文](Home-zh-CN) · [繁體中文](Home-zh-TW) · [Español](Home-es) · [العربية](Home-ar) · [Français](Home-fr) · [Português (Brasil)](Home-pt-BR) · **Deutsch** · [हिन्दी](Home-hi) · [日本語](Home-ja) · [한국어](Home-ko) · [Русский](Home-ru) · [Bahasa Indonesia](Home-id) · [Türkçe](Home-tr) · [Italiano](Home-it) · [Tiếng Việt](Home-vi)

<!-- Translated from wiki/Home.md (git blob 4724ddd12e6c213e92a003c3fc882558d8e2edfc). See wiki/TRANSLATION_GUIDE.md. -->
# docxi-Wiki: Word-Dokumente (.docx) mit Ruby erzeugen

docxi ist ein Ruby-Gem, das Microsoft-Word-Dateien im Format `.docx` aus Code erzeugt. Es unterstützt Absätze, formatierten Text, Tabellen, Bilder, Kopf- und Fußzeilen, Seitenzahlen, Hyperlinks und ein einfaches Inhaltsverzeichnis. Es braucht weder Microsoft Word noch LibreOffice noch eine Vorlage und funktioniert in reinem Ruby ebenso wie in Ruby-on-Rails-Anwendungen.

Die [README](https://github.com/hammad417/docxi#readme) ist die kurze Einführung. Dieses Wiki beschreibt alle Optionen, enthält Rezepte zum Kopieren, erklärt, wie docxi intern arbeitet, und hilft, wenn etwas nicht funktioniert.

Aktuelle Version: **0.1.1**, für Ruby 2.5 oder neuer. Siehe das [Änderungsprotokoll](Changelog-de).

## <a id="start-here"></a>Hier anfangen

**Neu bei docxi**

- [Erste Schritte](Getting-Started-de): das Gem installieren und das erste Dokument erstellen
- [Installation](Installation-de): Voraussetzungen, Bundler und Upgrade von 0.0.x
- [Anwendungsbeispiele](Usage-Examples-de): Berichte, Rechnungen, Briefe und Tabellen aus Daten, fertig zum Kopieren

**Dokumente erstellen**

- [Funktionen](Features-de): jedes Element und die Optionen, die es akzeptiert
- [Konfiguration](Configuration-de): Seitenränder, Seiteneinrichtung und Einheiten
- [API-Referenz](API-Reference-de): Klassen und Methoden im Überblick
- [Best Practices](Best-Practices-de): Gewohnheiten, die typische Überraschungen vermeiden

**Wenn etwas nicht funktioniert**

- [Fehlerbehebung](Troubleshooting-de): Fehlermeldungen und Dokumente, die nicht richtig aussehen
- [FAQ](FAQ-de): kurze Antworten auf häufige Fragen
- [Sicherheit](Security-de): Probleme melden und mit nicht vertrauenswürdigen Eingaben umgehen

**Weiterführendes**

- [Architektur](Architecture-de): wie aus Ruby-Aufrufen ein `.docx`-Paket wird
- [Integrationen](Integrations-de): Rails-Controller, Rack-Anwendungen und Hintergrundjobs
- [Deployment](Deployment-de): docxi in Produktion betreiben, und wie Versionen veröffentlicht werden
- [Mitwirken](Contributing-de) und [Entwicklungsumgebung](Development-Setup-de)
- [Roadmap](Roadmap-de), [Änderungsprotokoll](Changelog-de) und [Danksagungen](Credits-de)

## <a id="what-docxi-does-and-what-it-doesnt"></a>Was docxi kann und was nicht

docxi erstellt neue Dokumente. Es kann keine vorhandene `.docx`-Datei öffnen oder bearbeiten, keine Word-Vorlage ausfüllen und keinen Seriendruck ausführen. Es gibt keine nummerierten Listen, keine Überschriftenformatvorlagen und kein automatisches Inhaltsverzeichnis, und die Seiten sind immer US Letter im Hochformat. Die für 0.2.0 geplanten bekannten Probleme stehen in der [Roadmap](Roadmap-de).

## <a id="credits"></a>Danksagungen

docxi wird von [Hammad Maqbool](https://github.com/hammad417) bei [Phaedra Solutions](https://www.phaedrasolutions.com/) gepflegt. Das Projekt entstand 2016 auf Basis von [docxer](https://github.com/gtimti/docxer) von Timur Gabdrakipov. Details stehen unter [Danksagungen](Credits-de).

## <a id="languages"></a>Sprachen

Die englische Fassung ist die Referenzversion dieses Wikis. Die Übersetzungen sind in der Seitenleiste und oben auf jeder Seite verlinkt.

---

[README](https://github.com/hammad417/docxi#readme) · [RubyGems](https://rubygems.org/gems/docxi) · [Problem melden](https://github.com/hammad417/docxi/issues)
