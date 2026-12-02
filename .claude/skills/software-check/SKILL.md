---
name: software-check
description: Audit completo del codice (GAS/webapp): bug per gravità, sicurezza, snellimento, backend, idee e grafica; ogni 5 pubblicazioni parere webapp/PWA/APK.
---

# Software check

Usare quando Ste chiede un audit/revisione/check del codice di un suo software (tipicamente Google Apps Script webapp: .gs + HTML client), o richiama /software-check. Rispondere sempre in italiano, denso, schematico.

## Regole
- Audit in sola lettura: NON modificare né riscrivere codice finché Ste non dice "vai". Alla fine proporre quali fix applicare e in che ordine.
- Leggere TUTTO il codice del repo prima di giudicare. Se manca una parte (file, funzione, foglio, trigger, proprietà script), dirlo e dichiarare cosa non è stato verificato.
- Ogni finding: tag [VERIFIED] (visto nel codice, citare file/funzione/riga), [INFERRED] (deduzione), [UNCERTAIN] (con % confidenza). Mai inventare righe o funzioni inesistenti.
- Niente finding generici: ognuno deve avere posizione, effetto concreto, fix proposto (1 riga).
- Se non trovi nulla in una categoria, scrivilo; non riempire.

## Struttura output (in quest'ordine)
1. **Bug gravi** — perdita/corruzione dati, crash, notifiche sbagliate o mancanti, race condition (LockService/trigger sovrapposti), quote GAS superate, errori che bloccano l'intero script.
2. **Bug medi** — comportamento errato ma recuperabile, edge case (fusi orari, DST, celle vuote, valori non numerici), gestione errori assente.
3. **Bug piccoli** — cosmetici, typo, codice morto, incoerenze.
4. **Sicurezza** — token/chiavi in chiaro nel codice (spostare in PropertiesService), endpoint doGet/doPost senza autenticazione/validazione, parametri non sanitizzati, XSS (innerHTML con dati non fidati), funzioni esposte via google.script.run che non dovrebbero esserlo, permessi/scope OAuth eccessivi, dati personali in log o fogli condivisi, deploy "chiunque" non necessario.
5. **Backend vs client** — elencare tutto il lavoro oggi nel client (HTML/JS) che può/deve stare nel backend (.gs): calcoli, aggregazioni, parsing, chiamate API, logica di business, validazioni. Il client deve fare solo UI e chiamate. Indicare per ciascuno beneficio (velocità, sicurezza, coerenza multi-dispositivo).
6. **Snellimento** — duplicazioni, letture/scritture di fogli non batchate (getValues/setValues), chiamate API ripetute, cache mancante (CacheService), trigger inutili, funzioni troppo lunghe, dipendenze superflue, payload client troppo pesanti. Stima impatto (alto/medio/basso).
7. **Migliorie al codice** — struttura, naming, modularizzazione, gestione errori/log, test manuali minimi, versioning.
8. **Idee innovative** — funzionalità nuove coerenti con lo scopo del software (max 5, ordinate per valore/sforzo).
9. **Idee grafiche** — UX mobile-first (Ste lavora da telefono): leggibilità, tap target, tema scuro, feedback di caricamento, gerarchia visiva (max 5).
10. **Piano d'azione** — tabella priorità: cosa fare per primo (gravi + sicurezza), poi resto; chiedere "vai" per applicare.

## Parere periodico: webapp vs PWA vs APK
Contatore: cercare nel codice (commento di testata) la riga `// AUDIT_PUBBLICAZIONI: N`. Se manca, chiedere a Ste "da quante pubblicazioni dall'ultimo parere?".
- A ogni audit/pubblicazione incrementare N di 1 e dire a Ste di aggiornare la riga nel codice (o includerla nel file riscritto se Ste chiede il codice completo).
- Quando N raggiunge 5 (multiplo di 5): aggiungere la sezione **Parere formato** e riportare il contatore a 0.
- Parere: confrontare per QUESTO software webapp GAS / PWA / APK su: notifiche push, uso offline, installabilità su iPhone e Android, accesso a sensori/file/Bluetooth, limiti dell'iframe GAS (HtmlService), autenticazione Google, manutenzione, costi/pubblicazione store, sicurezza. Dare una raccomandazione netta (una sola) con motivazione, cosa si perde/guadagna e se ha senso aspettare. Se il software è cambiato poco dall'ultimo parere, dirlo in 2 righe.

## Chiusura
Solo: riepilogo conteggi (gravi/medi/piccoli/sicurezza), i 3 interventi a maggior valore, e domanda "Applico? Dimmi quali."
