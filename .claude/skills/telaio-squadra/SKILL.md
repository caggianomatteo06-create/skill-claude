---
name: telaio-squadra
description: Come dividere il lavoro su una pagina-artifact grande (Telaio e Trama) tra più agenti, uno per sezione. Usala quando crei o modifichi un agente di sezione (chat fissa o task programmato), quando due chat rischiano di fare lo stesso lavoro, o quando una sezione va rivista da capo.
---

# La squadra di Telaio

Una pagina, tante sezioni, un agente per sezione. Serve a non pagare due volte lo stesso lavoro e a non pestarsi i piedi quando si pubblica.

Idea presa da team-agent-orchestration (affaan-m/ecc): responsabile, perimetro, stato, prove, controllo prima di unire. Qui è riscritta per artifact, DB e task, non per rami git.

## 0. Il capo
Matteo scrive in una chat sola: il **capo** (in `meta/squadra` è l'agente con `sezione:"capo"`). Il capo:
- capisce la richiesta e la smista all'agente giusto. Un task si sveglia con `fire_trigger` e un testo; un prompt si cambia con `update_trigger`; per le chat fisse c'è `meta/squadra.richieste`;
- fa da solo le cose piccole;
- riporta a Matteo in una riga.

Gli altri agenti non chiedono niente a Matteo direttamente. Le domande le passano al capo, tramite `meta/squadra.domande`.

## 1. Il registro della squadra
Il registro sta nel DB della pagina, documento `meta/squadra`. Ogni agente ha una voce:

```json
{"sezione":"rassegna", "agente":"Rassegna", "tipo":"task|chat",
 "id":"trig_… o session_…", "tocca":["rassegna/*","meta/scheda"],
 "nonTocca":["codice della pagina"], "pubblica":false,
 "stato":"attivo|in revisione|fermo", "note":"…"}
```

Prima di lavorare su una sezione leggi `meta/squadra`. Se la sezione ha un agente e non sei tu, non lavorarci: lascia una richiesta in `meta/squadra.richieste` (chi, cosa, quando) oppure dillo a Matteo.

## 2. Le regole del perimetro
- **Dati**: ogni agente scrive solo nelle collezioni del suo `tocca`. Ogni scrittura è fissata con `if_version`.
- **Codice della pagina**: lo pubblica solo l'agente con `pubblica:true` (l'agente «Pagina»). Gli altri, se serve una modifica al codice, la chiedono a lui in `meta/squadra.richieste`.
- **Eccezione**: una modifica piccola chiesta da Matteo nella chat in cui scrive può essere fatta da quella chat. Parti sempre dalla versione live e unisci.
- **Commenti sulla pagina**: li gestisce un solo agente («Commenti»). Le altre chat, dopo aver pubblicato, smettono di guardare (`ArtifactComments watch on:false`).
- **Notifiche**: una riga, solo se è cambiato qualcosa. Mai «niente di nuovo».

## 3. Creare un agente di sezione
1. Scegli chat fissa o task:
   - chat fissa (`create_session`) per cose che arrivano quando capita, come i commenti;
   - task (`create_trigger`) per lavori a orario.
2. Il prompt deve stare in piedi da solo. I task partono senza il repo e senza CLAUDE.md, quindi il prompt dice:
   - di leggere le regole da `memoria` nel DB;
   - qual è il perimetro (copialo da `meta/squadra`);
   - cosa fare;
   - quando fermarsi;
   - come notificare.
3. Aggiungi la voce in `meta/squadra` e la riga in `memory/projects/routine.md`.
4. Se il task ha bisogno di connettori (Gmail, Drive), da qui non si aggiungono: dillo a Matteo con il link della pagina del task.

## 4. Rivedere una sezione da capo
Prima dell'analisi non si cambia niente:
1. **Com'è adesso**: guarda gli ultimi 3-5 giorni veri (DB, asset, notifiche) e misura (tempo, costo, errori).
2. **Cosa non va**: le parole di Matteo, testuali, più quello che si vede nei dati.
3. **Proposte**: due o tre strade, con pro, contro, costo al giorno e cosa serve installare (le installazioni si chiedono prima).
4. **Prova piccola**: un esempio vero, da guardare.
5. Matteo sceglie. Poi si aggiornano il task, `meta/squadra` e la memoria.

Lo stato della revisione va in `meta/squadra` (`stato:"in revisione"`), così gli altri agenti non toccano la sezione nel frattempo.
