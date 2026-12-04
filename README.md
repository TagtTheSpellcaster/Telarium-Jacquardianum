# Telarium Jacquardianum

Un progetto di Officina degli Enigmi · Machina N° 020 · BREVETTO MECCANICO 2.1 – 1894

App didattica in un unico file HTML, da collegare al museo interattivo del calcolo «Calcolatorium». Spiega che cos'è una macchina Jacquard e come funziona un telaio, racconta la storia delle schede perforate e propone 16 esercizi più un esercizio libero. Pensata per scuole medie e superiori (da 10 anni), solo in italiano.

[Puoi usarla qui](https://tagtthespellcaster.github.io/Telarium-Jacquardianum/)

## Struttura

- **Esercizi**: 16 esercizi numerati in 4 fasi (Leggere, Perforare, Ripetere, Maestro tessitore), sempre tutti accessibili dalla barra dei numeri; ✓ segna quelli completati. Più l'**Esercizio libero**.
- **Tutorial**: 6 scene animate (il telaio, l'ordito e la trama, la macchina Jacquard e le sue parti, una riga alla volta, le schede in catena, schede e programmi), con presentazione guidata o passo per passo.
- **Storia**: da Bouchon (1725) a Jacquard, Babbage, Lovelace e Hollerith.
- **Aiuto**.

## Lettura del disegno

Foro = filo di ordito sollevato: il filo di trama (cremisi) passa sotto quello di ordito (giallo), quindi si vede il colore dell'ordito (giallo). Casella piena = filo di ordito abbassato: il filo di trama (cremisi) passa sopra quello di ordito (giallo), quindi si vede il colore della trama (cremisi).

## Esercizio libero e perforatrice a tastiera

Si scelgono fili d'ordito (fino a 40), anello, righe da tessere e si compongono fino a 64 schede. La perforatrice a tastiera ha 40 tasti numerati in 4 file da 10, come nelle perforatrici originali: si possono cliccare o toccare, oppure premere i tasti fisici (righe 1–0, Q–P, A–L più punto e virgola, Z–M più virgola, punto, barra; si usa la posizione del tasto, non la lettera). Invio = scheda successiva (la crea se è l'ultima), Backspace = scheda precedente. Il tessuto si può salvare in PNG.

## Uso

Aprire `Telarium-Jacquardianum.html` in un browser moderno, anche da disco. Nessuna installazione, richiesta esterna, cookie. Mouse e touch. Progressi e impostazioni in `localStorage` (con try/catch); senza, l'app funziona e non conserva nulla. Suoni sintetizzati con Web Audio.

## Fonti storiche

Encyclopaedia Britannica (Jacquard, Joseph-Marie; Jacquard attachment), Wikipedia (Jacquard machine), Science Museum Group, scheda di catalogo Lombardia Beni Culturali e descrizione del telaio Jacquard del Museo Didattico della Seta di Como, testo delle Note di Ada Lovelace. Sono fonti secondarie o terziarie; alcune date variano e sono indicate con le incertezze. Il meccanismo è semplificato (aghi verticali nello schema, orizzontali nella macchina reale).

## Licenza

- Codice: GPL-3.0-or-later.
- Testi didattici: CC BY-SA 4.0.

Copyright (C) 2026 Alessandro Valli
