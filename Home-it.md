[English](Home) · [简体中文](Home-zh-CN) · [繁體中文](Home-zh-TW) · [Español](Home-es) · [العربية](Home-ar) · [Français](Home-fr) · [Português (Brasil)](Home-pt-BR) · [Deutsch](Home-de) · [हिन्दी](Home-hi) · [日本語](Home-ja) · [한국어](Home-ko) · [Русский](Home-ru) · [Bahasa Indonesia](Home-id) · [Türkçe](Home-tr) · **Italiano** · [Tiếng Việt](Home-vi)

<!-- Translated from wiki/Home.md (git blob 4724ddd12e6c213e92a003c3fc882558d8e2edfc). See wiki/TRANSLATION_GUIDE.md. -->
# Wiki di docxi: generare documenti Word (.docx) con Ruby

docxi è una gem Ruby che genera file `.docx` di Microsoft Word a partire dal codice. Offre paragrafi, testo formattato, tabelle, immagini, intestazioni e piè di pagina, numeri di pagina, collegamenti ipertestuali e un sommario semplice. Non richiede Microsoft Word, LibreOffice né un modello, e funziona sia in Ruby puro sia nelle applicazioni Ruby on Rails.

Il [README](https://github.com/hammad417/docxi#readme) è l'introduzione breve. Questa wiki copre ogni opzione, offre ricette pronte da copiare, spiega come funziona docxi al suo interno e ti aiuta quando qualcosa non va.

Versione attuale: **0.1.1**, per Ruby 2.5 o successivo. Consulta il [registro delle modifiche](Changelog-it).

## <a id="start-here"></a>Da dove iniziare

**Se docxi è nuovo per te**

- [Primi passi](Getting-Started-it): installa la gem e crea il tuo primo documento
- [Installazione](Installation-it): requisiti, Bundler e aggiornamento dalla 0.0.x
- [Esempi d'uso](Usage-Examples-it): report, fatture, lettere e tabelle a partire dai dati, pronti da copiare

**Creare documenti**

- [Funzionalità](Features-it): ogni elemento e le opzioni che accetta
- [Configurazione](Configuration-it): margini, impostazioni di pagina e unità di misura
- [Riferimento API](API-Reference-it): classi e metodi a colpo d'occhio
- [Buone pratiche](Best-Practices-it): abitudini che evitano le sorprese più comuni

**Quando qualcosa non va**

- [Risoluzione dei problemi](Troubleshooting-it): messaggi di errore e documenti che non appaiono come dovrebbero
- [Domande frequenti](FAQ-it): risposte brevi alle domande più comuni
- [Sicurezza](Security-it): segnalare problemi e gestire input non attendibili

**Per approfondire**

- [Architettura](Architecture-it): come le chiamate Ruby diventano un pacchetto `.docx`
- [Integrazioni](Integrations-it): controller Rails, applicazioni Rack e job in background
- [Deployment](Deployment-it): usare docxi in produzione e come vengono pubblicate le versioni
- [Contribuire](Contributing-it) e [Ambiente di sviluppo](Development-Setup-it)
- [Roadmap](Roadmap-it), [Registro delle modifiche](Changelog-it) e [Riconoscimenti](Credits-it)

## <a id="what-docxi-does-and-what-it-doesnt"></a>Cosa fa docxi e cosa non fa

docxi crea documenti nuovi. Non può aprire né modificare un `.docx` esistente, compilare un modello di Word o eseguire una stampa unione. Non ha elenchi numerati, stili titolo né un sommario automatico, e le pagine sono sempre in formato US Letter con orientamento verticale. I problemi noti previsti per la 0.2.0 sono elencati nella [Roadmap](Roadmap-it).

## <a id="credits"></a>Riconoscimenti

La manutenzione di docxi è curata da [Hammad Maqbool](https://github.com/hammad417) presso [Phaedra Solutions](https://www.phaedrasolutions.com/). Il progetto è nato nel 2016 a partire da [docxer](https://github.com/gtimti/docxer) di Timur Gabdrakipov. Consulta i [Riconoscimenti](Credits-it) per i dettagli.

## <a id="languages"></a>Lingue

La versione inglese è quella di riferimento per questa wiki. I link alle traduzioni si trovano nella barra laterale e in cima a ogni pagina.

---

[README](https://github.com/hammad417/docxi#readme) · [RubyGems](https://rubygems.org/gems/docxi) · [Segnala un problema](https://github.com/hammad417/docxi/issues)
