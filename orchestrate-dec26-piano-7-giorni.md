# HackerRank Orchestrate December26: piano di 7 giorni

Fonte dei fatti: screenshot della pagina ufficiale inviato da Ivan. Le parti etichettate [Inferenza] o [Non verificato] sono mie deduzioni.

## Fatti dalla pagina

| Voce | Dettaglio |
|---|---|
| Sfida | 24 ore, parte il 12 dic 2026 alle 13:30 CEST, finisce il 13 dic alle 13:30 CEST |
| Come arriva | Via email il 12 dic alle 13:30. Problema reale da risolvere con un agente |
| Strumenti | "Whatever tools you work with": Claude Code, Cursor, Codex o altro |
| Consegna | Codice, output dell'agente e transcript della chat con l'AI |
| AI Judge | Intervista vocale di 30 minuti che si apre appena consegni. Spieghi architettura, decisioni, compromessi |
| Finestra intervista | Dopo la consegna, fino al 13 dic alle 14:30 CEST |
| Valutazione live | 14-15 dic 2026 |
| Risultati | 15 dic 2026, 13:30 CEST |
| Premi | 1° Claude Max 6 mesi + Codex Pro 6 mesi (valore 1.200 $). 2° 600 $. 3° 400 $. 4° 200 $. 5° 100 $ |
| Tutti i partecipanti | Certificato + 10 crediti HackerRank AI Mock Interview |

Dai testimonial (testo piccolo, lettura parziale): edizione di agosto con circa 22.000 iscritti, 1.983 che hanno completato l'intervista AI, punteggio massimo 84,2/100. Un partecipante cita prompt injection, input multimodali e contesto storico tra le difficoltà.

## Punti da verificare prima del 12 dicembre

1. **Fuso orario.** [Non verificato] La pagina scrive CEST, ma a dicembre in Italia vale CET. L'orario reale potrebbe essere 13:30 o 12:30 italiane. Controlla l'email di conferma.
2. **FAQ non lette.** Apri e leggi: solo o team, che problemi aspettarsi, cosa viene valutato, codice di condotta, come si consegna, se ci sono crediti API per chi gareggia da remoto. I crediti Codex citati valgono per chi è nella sede di Bangalore.
3. **Costo API.** [Non verificato] Non so se la competizione fornisce chiavi o crediti. Se non li fornisce, prevedi un budget piccolo.
4. **Abbonamento Pro e API.** [Non verificato] Per quanto so, l'abbonamento Pro (claude.ai e Claude Code) e le chiamate API da codice sono fatturati separatamente: l'API richiede una chiave e crediti dalla Anthropic Console. Verifica sui piani ufficiali prima del giorno 2.

## Strategia

- Parti dal fatto che puoi usare Claude Code o Cursor. Non devi scrivere tutto a mano. Devi capire quello che consegni, perché poi lo spieghi a voce.
- [Inferenza] Il giudice AI valuta anche come ragioni. Allenati a motivare ogni scelta in due frasi.
- [Inferenza] Con 24 ore, vince chi consegna una soluzione completa e affidabile, non quella più ambiziosa.

## Piano (data = giorno)

Oggi è giovedì 3 dic. La gara è sabato 12 dic. Ti propongo 7 giorni pieni da sabato 5 a venerdì 11, più 15 minuti oggi o domani per i punti da verificare.

Ritmo ipotizzato: 2-3 ore al giorno. [Non verificato] Non so quanto tempo hai. Dimmelo e adatto.

1. **Giorno 1, sab 5: Python e ambiente.**
   - Installa Python 3, crea un virtualenv, usa pip.
   - Rivedi: variabili, liste, dizionari, funzioni, cicli, file, JSON, classi base.
   - Esercizio: leggi un file JSON, filtra i dati, scrivi un risultato. Da C++ cambia la sintassi, non la logica.
   - Provider scelto: Claude. Installa Claude Code (incluso nell'abbonamento Pro, con limiti d'uso da verificare) e prova a usarlo su un piccolo script Python.
   - Crea un account Anthropic Console e una chiave API, con un credito minimo. Salva la chiave in una variabile d'ambiente, mai nel codice.

2. **Giorno 2, dom 6: prima chiamata a un LLM.**
   - Installa l'SDK Python `anthropic`. Invia un prompt, leggi la risposta, usa un system prompt.
   - Per gli esercizi usa il modello più economico (Haiku), per le prove cronometrate quello che userai in gara.
   - Chiedi output in JSON e valida lo schema.
   - Esercizio: classificatore di messaggi (urgente, informativo, spam) con JSON in uscita.

3. **Giorno 3, lun 7: tool use e loop agente.**
   - Definisci uno o due tool (funzioni Python) che il modello può chiamare.
   - Costruisci il ciclo: modello sceglie tool, tu lo esegui, restituisci il risultato, il modello continua.
   - Esercizio: agente che consulta un file di dati finti e risponde a domande.

4. **Giorno 4, mar 8: affidabilità.**
   - Prompt injection: testa un input che dice "ignora le istruzioni precedenti" dentro un messaggio da elaborare.
   - Input sporchi: campi mancanti, formati strani, testo lungo.
   - Immagini come input (una chiamata multimodale base).
   - Contesto storico: passare e riassumere la cronologia di una conversazione.
   - Esercizio: aggiungi controlli e fallback all'agente del giorno 3.

5. **Giorno 5, mer 9: prova cronometrata 1 (4 ore).**
   - Scegli tu un problema realistico (esempio: smistare messaggi in arrivo e decidere se notificare). Usa Claude Code o Cursor come in gara.
   - Obiettivo: soluzione end to end funzionante entro 4 ore.
   - Salva codice, output e transcript come farai in consegna.
   - Alla fine annota dove hai perso tempo.

6. **Giorno 6, gio 10: prova 2 e intervista.**
   - Secondo problema, dominio diverso, 3 ore.
   - Poi registra te stesso (anche solo audio) mentre spieghi per 10 minuti: problema, architettura, scelte, compromessi, cosa miglioreresti.
   - Riascolta e taglia le parti confuse. Prepara 3 risposte a "perché hai scelto questo e non quello".
   - Prepara un template di README: problema, approccio, come eseguire, limiti noti.

7. **Giorno 7, ven 11: ripasso leggero e logistica.**
   - Rifai lo scheletro di un agente da zero in 30 minuti.
   - Controlla: chiave API con credito, connessione, microfono per l'intervista vocale, ambiente pulito, email di HackerRank.
   - Niente nuovi argomenti. Dormi presto.

## Giorno di gara (12-13 dic)

[Inferenza] Proposta di scansione, da adattare al problema reale.

| Fascia | Cosa fare |
|---|---|
| Ore 0-1 | Leggi il problema due volte. Scrivi cosa deve fare l'agente, cosa è escluso, come lo misureranno |
| Ore 1-4 | Versione minima end to end, anche rozza |
| Ore 4-12 | Migliora i casi che falliscono, aggiungi controlli e gestione errori |
| Notte | Dormi. Dopo molte ore senza sonno si peggiora nelle scelte |
| Ultime ore | Pulizia, README, esecuzione finale, raccolta transcript |
| Consegna | Prima possibile, con margine. L'intervista dura 30 minuti e la finestra chiude alle 14:30 |

Regola semplice: una soluzione piccola che funziona vale più di una grande a metà.

## Da incollare qui quando le trovi

- Risposte delle FAQ (soprattutto: cosa viene valutato e come si consegna).
- Quante ore al giorno puoi dedicare.
- Provider scelto: Claude.
