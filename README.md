# My Folder Gallery

![WordPress Plugin](https://img.shields.io/badge/WordPress-Plugin-blue?logo=wordpress)
![PHP](https://img.shields.io/badge/PHP-8.0%2B-777BB4?logo=php)
![License](https://img.shields.io/badge/license-GPL--2.0%2B-green)
![Status](https://img.shields.io/badge/status-active-success)

> Plugin WordPress per creare una gallery portfolio ordinata per progetti: i media vengono letti automaticamente dalle immagini e dai video presenti nelle cartelle dedicate, mentre il titolo viene preso dal progetto WordPress collegato.

---

## Indice

- [Descrizione](#descrizione)
- [Funzionalita](#funzionalita)
- [Requisiti](#requisiti)
- [Installazione](#installazione)
- [Configurazione](#configurazione)
- [Utilizzo](#utilizzo)
- [Shortcode](#shortcode)
- [Hooks e Filters](#hooks-e-filters)
- [Struttura del progetto](#struttura-del-progetto)
- [Sviluppo locale](#sviluppo-locale)
- [Testing](#testing)
- [Screenshot](#screenshot)
- [Roadmap](#roadmap)
- [Contribuire](#contribuire)
- [Changelog](#changelog)
- [Licenza](#licenza)
- [Autore](#autore)

---

## Descrizione

**My Folder Gallery** e un plugin per WordPress pensato per gestire lavori, progetti e portfolio visuali direttamente dal pannello admin.

La parte centrale del plugin e la lettura automatica dei media dalle cartelle progetto: ogni gallery viene costruita a partire dai file realmente presenti nella directory dedicata, senza dover duplicare manualmente liste di immagini o configurazioni pesanti. Il titolo mostrato nel frontend viene invece preso dal titolo del progetto WordPress, che viene usato anche per generare la cartella del lavoro al primo salvataggio.

Questo approccio mantiene il codice piu leggero, riduce la quantita di dati da gestire nel database e rende il plugin piu semplice e veloce rispetto a soluzioni che salvano l'intera struttura della gallery in opzioni o campi complessi.

Il plugin permette di:

- creare progetti tramite un custom post type dedicato;
- leggere automaticamente immagini e video dalla cartella specifica di ogni progetto;
- usare il titolo del progetto WordPress come titolo frontend del lavoro;
- caricare nuovi media direttamente dal pannello admin;
- scegliere una cover per ogni progetto;
- ordinare i file con drag and drop;
- mostrare la gallery nel frontend tramite shortcode;
- aprire ogni progetto in una modale fullscreen con navigazione tra media;
- personalizzare titolo gallery, colore accent e bordi delle card.

I file vengono salvati sotto la cartella `uploads`, in una sottocartella base configurabile. Ogni progetto usa una propria directory generata a partire dal titolo del lavoro.

---

## Funzionalita

- Custom post type `Folder Gallery`
- Upload multiplo di file per progetto
- Supporto immagini JPG, PNG, GIF e video MP4
- Cartelle progetto dedicate dentro `wp-content/uploads`
- Scelta della cover del progetto
- Ordinamento manuale dei media via drag and drop
- Eliminazione selettiva dei file caricati
- Descrizione progetto mostrata nella modale frontend
- Shortcode frontend con titolo personalizzabile
- Modale fullscreen per immagini e video
- Navigazione con frecce, pallini e tastiera
- Impostazioni admin per cartella base, titolo, colore accent e bordi
- Copia rapida dello shortcode dalla pagina impostazioni
- Sicurezza tramite capability check, nonce, escaping e sanitizzazione

---

## Requisiti

| Tecnologia | Versione minima |
|---|---|
| WordPress | 6.0+ |
| PHP | 8.0+ |
| MySQL | 5.7+ |
| WooCommerce | Non richiesto |
| Composer | Non richiesto |
| Node.js | Non richiesto |

---

## Installazione

### Installazione manuale

1. Scarica o copia la cartella del plugin.
2. Carica la cartella in:

```bash
wp-content/plugins/my-folder-gallery
```

3. Accedi al pannello WordPress.
4. Vai in **Plugin**.
5. Attiva **my-folder-gallery**.

### Installazione in ambiente locale XAMPP

Nel progetto attuale il plugin si trova in:

```bash
/.../project-name/wp-content/plugins/my-folder-gallery
```

Dopo l'attivazione, WordPress aggiunge la voce **Folder Gallery** al menu admin.

---

## Configurazione

Vai in:

```text
Folder Gallery > Impostazioni
```

Da questa pagina puoi configurare:

| Opzione | Descrizione | Default |
|---|---|---|
| Cartella base in uploads | Directory principale in cui salvare le cartelle progetto | `sportime-lavori` |
| Titolo gallery | Titolo mostrato sopra la gallery frontend | `SELECTED WORKS` |
| Colore pulsanti e accenti | Colore usato per frecce, pallini e dettagli della modale | `#fbed51` |
| Bordi progetti | Forma delle card progetto | `square` |

La cartella base viene creata automaticamente dentro la directory uploads di WordPress.

---

## Utilizzo

### Creare un progetto

1. Vai in **Folder Gallery > Aggiungi nuovo progetto**.
2. Inserisci il titolo del progetto.
3. Salva una prima volta il progetto per generare la cartella dedicata.
4. Carica immagini o video dal box **Media progetto**.
5. Aggiungi una descrizione, se necessaria.
6. Scegli una cover.
7. Trascina i file per modificare l'ordine.
8. Pubblica o aggiorna il progetto.

### Gestione file

Ogni progetto salva i propri media in:

```bash
wp-content/uploads/{cartella-base}/{cartella-progetto}
```

Esempio:

```bash
wp-content/uploads/sportime-lavori/nome-progetto
```

Se un progetto viene spostato nel cestino o eliminato, il plugin rimuove anche la cartella e gli allegati collegati.

---

## Shortcode

Per mostrare la gallery in una pagina o in un articolo:

```text
[my_folder-gallery]
```

Il plugin supporta anche la variante con trattino lungo:

```text
[my_folder–gallery]
```

### Attributi disponibili

| Attributo | Descrizione | Default |
|---|---|---|
| `title` | Sovrascrive il titolo configurato nelle impostazioni | Titolo globale |
| `limit` | Limita il numero di progetti mostrati | `-1` |

Esempio con titolo personalizzato:

```text
[my_folder-gallery title="Selected projects"]
```

Esempio senza titolo:

```text
[my_folder-gallery title=""]
```

Esempio con limite:

```text
[my_folder-gallery limit="6"]
```

---

## Hooks e Filters

Il plugin usa hook WordPress standard per registrare post type, impostazioni, shortcode, asset e salvataggio dei media.

### Action principali

| Hook | Funzione |
|---|---|
| `init` | Registra il custom post type |
| `admin_menu` | Aggiunge la pagina impostazioni |
| `admin_init` | Registra le opzioni plugin |
| `add_meta_boxes` | Aggiunge il box media al progetto |
| `save_post_pwg_work` | Salva cartella, descrizione, upload, ordine e cover |
| `wp_enqueue_scripts` | Carica gli asset frontend |
| `admin_enqueue_scripts` | Carica gli asset admin |
| `trashed_post` | Rimuove i file quando un progetto viene cestinato |
| `before_delete_post` | Rimuove file e allegati quando un progetto viene eliminato |

### Shortcode registrati

| Shortcode | Funzione |
|---|---|
| `[my_folder-gallery]` | Renderizza la gallery frontend |
| `[my_folder–gallery]` | Variante compatibile con trattino lungo |

Al momento non sono presenti filter pubblici pensati per estensioni esterne.

---

## Struttura del progetto

```text
my-folder-gallery/
├── assets/
│   ├── admin.css
│   ├── admin.js
│   ├── frontend.css
│   └── frontend.js
├── my-folder-gallery.php
└── README.md
```

### File principali

| File | Descrizione |
|---|---|
| `my-folder-gallery.php` | File principale del plugin: post type, impostazioni, upload, shortcode e rendering frontend |
| `assets/admin.css` | Stili per box media e pagina impostazioni |
| `assets/admin.js` | Ordinamento drag and drop, selezione eliminazione e copia shortcode |
| `assets/frontend.css` | Stili gallery, card e modale frontend |
| `assets/frontend.js` | Logica frontend per apertura modale e navigazione media |

---

## Sviluppo locale

Il plugin non richiede build step, Composer o Node.js.

Durante lo sviluppo locale:

1. Modifica i file PHP, CSS o JS.
2. Ricarica WordPress.
3. Se necessario, disattiva e riattiva il plugin per rigenerare rewrite rules.

Per verificare rapidamente la sintassi PHP:

```bash
php -l my-folder-gallery.php
```

---

## Testing

Non e ancora presente una suite automatizzata.

Checklist manuale consigliata:

- attivare il plugin senza errori;
- creare un nuovo progetto;
- caricare immagini JPG/PNG/GIF;
- caricare un video MP4;
- salvare descrizione progetto;
- scegliere una cover;
- riordinare i media;
- eliminare uno o piu file;
- inserire lo shortcode in una pagina;
- verificare apertura modale, frecce, pallini e tasto Esc;
- verificare layout desktop e mobile;
- cestinare/eliminare un progetto e controllare la rimozione dei file.

---

## Screenshot

Sezione da completare con immagini reali del plugin:

1. Lista progetti in admin.
2. Box media del singolo progetto.
3. Pagina impostazioni.
4. Gallery frontend.
5. Modale fullscreen.

---

## Roadmap

- Aggiungere filtri pubblici per personalizzare query, formati file e markup.
- Aggiungere supporto traduzioni con file `.pot`.
- Aggiungere una suite di test automatizzati.
- Aggiungere opzioni shortcode per ordinamento e colonne.
- Aggiungere selezione immagine da Media Library oltre all'upload diretto.
- Migliorare accessibilita della modale con focus trap completo.
- Aggiungere documentazione per sviluppatori.

---

## Contribuire

Per contribuire:

1. Crea un branch dedicato.
2. Mantieni le modifiche il piu possibile isolate.
3. Verifica la sintassi PHP.
4. Testa manualmente upload, shortcode e frontend.
5. Documenta eventuali nuove opzioni o shortcode.

---

## Changelog

### 0.2.9

- Aggiunte impostazioni per titolo gallery, colore accent e bordi progetto.
- Aggiunto shortcode frontend per gallery portfolio.
- Aggiunta gestione upload in cartelle progetto.
- Aggiunta modale frontend con navigazione media.

---

## Licenza

Licenza personalizzata: Copyright (c) 2026 Gianpiero Ferraro.
Fork e modifiche sono permessi a condizione che questa informazione rimanga inclusa nelle opere derivate.

---

## Autore

Creato da [**Foferys**](https://github.com/foferys) e disponibile per fork con attribuzione.
