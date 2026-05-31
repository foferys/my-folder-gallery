# TASKS

Roadmap delle cose da fare per migliorare il plugin.

## Da fare

- [ ] Add public filters to customize queries, file formats, and markup.
  - Aggiungere filtri WordPress pubblici per permettere agli sviluppatori di personalizzare query, formati file accettati e markup HTML generato.

- [x] Add translation support with a `.pot` file.
  - Rendere il plugin traducibile con funzioni WordPress come `__()`, `_e()`, `esc_html__()` e generare il file template `.pot`.

- [ ] Add an automated test suite.
  - Introdurre test automatici per shortcode, output HTML, opzioni, validazioni e funzioni principali del plugin.

- [ ] Add shortcode options for ordering and columns.
  - Estendere lo shortcode con opzioni come `orderby`, `order` e `columns`.
  - Esempio: `[my_folder_gallery orderby="date" order="DESC" columns="3"]`

- [ ] Add Media Library selection in addition to direct upload.
  - Permettere di scegliere file gia presenti nella Libreria Media di WordPress, oltre al caricamento diretto.

- [ ] Improve modal accessibility with a full focus trap.
  - Migliorare la modale/lightbox con gestione completa del focus da tastiera.
  - Bloccare il `Tab` dentro la modale quando e aperta.
  - Supportare chiusura con `Esc`.
  - Migliorare attributi ARIA e comportamento per screen reader.

- [ ] Add developer documentation.
  - Documentare shortcode, filtri disponibili, esempi di utilizzo, struttura del plugin e note per contribuire.

## Procedura consigliata

1. Scegliere una singola attivita dalla lista.
2. Creare un branch dedicato, per esempio `feature/shortcode-options`.
3. Implementare la modifica in modo piccolo e verificabile.
4. Testare manualmente il plugin in WordPress.
5. Aggiungere o aggiornare test automatici, quando disponibili.
6. Aggiornare documentazione e changelog/README se necessario.
7. Fare commit della modifica.
8. Passare alla prossima attivita.

## Priorita suggerita

1. Shortcode options for ordering and columns.
2. Public filters.
3. Translation support.
4. Media Library selection.
5. Modal accessibility.
6. Automated test suite.
7. Developer documentation.
