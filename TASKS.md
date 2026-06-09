# TASKS

Roadmap delle cose da fare per migliorare il plugin.

## Da fare

### Funzionalita principali

- [ ] Add project categories and frontend filters.
  - Aggiungere una tassonomia per classificare i progetti, per esempio Web, Video e Branding.
  - Mostrare filtri frontend per visualizzare tutti i progetti o una singola categoria.
  - Permettere di limitare lo shortcode a una o piu categorie.

- [ ] Add shortcode options for ordering, columns, categories, and layout.
  - Estendere lo shortcode con opzioni come `orderby`, `order`, `columns`, `category` e `layout`.
  - Esempio: `[my_folder-gallery orderby="date" order="DESC" columns="3" category="video" layout="grid"]`.
  - Validare ogni attributo e mantenere valori predefiniti compatibili con le versioni precedenti.

- [ ] Add selectable gallery layouts.
  - Aggiungere layout come griglia uniforme, masonry, carosello e layout editoriale.
  - Permettere di scegliere il layout globale dalle impostazioni o per singolo shortcode.
  - Garantire un comportamento responsive per ogni layout.

- [ ] Add Media Library selection in addition to direct upload.
  - Permettere di scegliere immagini e video gia presenti nella Libreria Media di WordPress.
  - Mantenere disponibile il caricamento diretto nelle cartelle dedicate.
  - Evitare duplicazioni inutili dei file quando possibile.

- [ ] Add a Gutenberg Folder Gallery block.
  - Creare un blocco Gutenberg per inserire la galleria senza scrivere manualmente lo shortcode.
  - Esporre nel pannello del blocco titolo, limite, categorie, ordinamento, colonne e layout.
  - Mostrare un'anteprima coerente nell'editor.

- [ ] Add a live gallery preview in the admin settings.
  - Mostrare un'anteprima della galleria mentre si modificano colori, bordi, layout e altre impostazioni.
  - Aggiornare l'anteprima senza richiedere il salvataggio della pagina.

### Esperienza frontend

- [ ] Add optimized thumbnails and lazy loading.
  - Usare miniature WordPress ottimizzate per le cover invece dei file originali quando possibile.
  - Aggiungere lazy loading a immagini e video.
  - Caricare i media completi della modale solo quando necessari.
  - Conservare dimensioni e proporzioni per ridurre il layout shift.

- [ ] Add mobile swipe navigation.
  - Permettere di passare al media precedente o successivo con uno swipe orizzontale.
  - Evitare conflitti con lo scorrimento verticale della pagina.
  - Mantenere disponibili frecce, pallini e controlli da tastiera.

- [ ] Add deep links for projects and media.
  - Assegnare a ogni progetto un URL condivisibile, per esempio `/portfolio/#project-slug`.
  - Aprire automaticamente il progetto corretto quando il link viene visitato.
  - Aggiornare la cronologia del browser senza ricaricare la pagina.
  - Valutare un collegamento diretto anche a uno specifico media.

- [ ] Add optional download and sharing controls.
  - Aggiungere pulsanti configurabili per scaricare il media corrente.
  - Permettere di copiare il link diretto del progetto.
  - Integrare la Web Share API sui dispositivi compatibili.
  - Consentire di disabilitare download e condivisione globalmente o per progetto.

- [ ] Add configurable slideshow autoplay.
  - Permettere l'avanzamento automatico dei media nella modale.
  - Rendere configurabili durata, pausa, ripresa e comportamento in loop.
  - Sospendere l'autoplay quando la scheda non e visibile o l'utente interagisce con i controlli.
  - Rispettare la preferenza `prefers-reduced-motion`.

- [ ] Improve video support.
  - Aggiungere supporto ai file WebM.
  - Valutare il supporto a video YouTube e Vimeo tramite URL.
  - Permettere di scegliere un'immagine poster personalizzata.
  - Rendere configurabili autoplay, audio, loop e controlli.

- [ ] Add responsive column settings.
  - Permettere di configurare separatamente il numero di colonne per desktop, tablet e mobile.
  - Esporre le opzioni nelle impostazioni, nello shortcode e nel blocco Gutenberg.

- [ ] Add per-gallery visual settings.
  - Permettere di configurare colore, bordi, spaziatura, hover e formato delle cover per singola galleria.
  - Fare in modo che gli attributi locali sovrascrivano le impostazioni globali.

### Gestione dei progetti

- [ ] Add project duplication.
  - Aggiungere un'azione per duplicare titolo, descrizione, metadati e impostazioni di un progetto.
  - Permettere di scegliere se duplicare anche i file multimediali.
  - Generare una nuova cartella e un nuovo slug senza sovrascrivere il progetto originale.

- [ ] Add existing-folder import.
  - Scansionare la cartella base configurata.
  - Mostrare le cartelle che non sono ancora collegate a un progetto.
  - Creare automaticamente uno o piu progetti dalle cartelle selezionate.
  - Permettere di verificare titolo, cover e ordine prima dell'importazione.

- [ ] Add folder synchronization and diagnostics.
  - Rilevare file aggiunti, rinominati o rimossi tramite FTP o filesystem.
  - Aggiornare ordine, cover e riferimenti non piu validi.
  - Mostrare avvisi per cartelle mancanti, file non supportati e permessi insufficienti.
  - Aggiungere un comando manuale per eseguire la sincronizzazione.

- [ ] Add project visibility controls.
  - Supportare progetti pubblici, privati e protetti da password.
  - Permettere di limitare la visualizzazione a determinati ruoli WordPress.
  - Escludere correttamente i progetti non accessibili da query, filtri e deep link.

- [ ] Add structured project metadata.
  - Aggiungere campi opzionali come cliente, anno, servizio, luogo e link esterno.
  - Permettere di scegliere quali metadati mostrare nelle card e nella modale.
  - Rendere i metadati disponibili per ordinamento, filtri e template personalizzati.

### Personalizzazione e sviluppo

- [ ] Add custom CSS and template overrides.
  - Aggiungere un campo opzionale per CSS personalizzato con sanitizzazione e controlli adeguati.
  - Permettere ai temi di sovrascrivere i template frontend del plugin.
  - Documentare struttura, priorita e compatibilita degli override.

- [ ] Add public filters to customize queries, file formats, and markup.
  - Aggiungere filtri WordPress pubblici per permettere agli sviluppatori di personalizzare query, formati file accettati e markup HTML generato.

- [x] Add translation support with a `.pot` file.
  - Rendere il plugin traducibile con funzioni WordPress come `__()`, `_e()`, `esc_html__()` e generare il file template `.pot`.

- [ ] Add an automated test suite.
  - Introdurre test automatici per shortcode, output HTML, opzioni, validazioni e funzioni principali del plugin.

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

1. Project categories and frontend filters.
2. Shortcode options for ordering, columns, categories, and layout.
3. Optimized thumbnails and lazy loading.
4. Gutenberg Folder Gallery block.
5. Media Library selection.
6. Responsive columns and selectable layouts.
7. Modal accessibility and mobile swipe navigation.
8. Deep links, sharing, and download controls.
9. Project duplication and existing-folder import.
10. Folder synchronization and diagnostics.
11. Structured metadata and visibility controls.
12. Public filters, template overrides, and developer documentation.
13. Automated test suite.
