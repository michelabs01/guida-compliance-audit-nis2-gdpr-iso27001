# 📋 Scheda 02: Come Eseguire un Audit in Azienda Step-by-Step (Guida Pratica)

> Molti immaginano l'Audit come una semplice "spunta su un foglio Excel". In realtà, in una media o grande azienda italiana, un Audit ben fatto è un processo investigativo strutturato che mette alla prova se ciò che è scritto nelle **Policy aziendali** corrisponde davvero a ciò che accade ogni giorno nei **sistemi IT e nel SOC**.

---

## Flusso Operativo Completo di un Audit Aziendale

```mermaid
flowchart LR
    F1["1. Piano di Audit\n& Scope"] --> F2["2. Review Documentale\n(Stage 1)"]
    F2 --> F3["3. Verifiche sul Campo\n(Stage 2 / Sampling)"]
    F3 --> F4["4. Report di Audit\n(Conformità / NC)"]
    F4 --> F5["5. Piano CAPA &\nFollow-Up"]
```

---

## 1. Le 5 Fasi Pratiche dell'Audit (Chi Fa Cosa)

1. **Pianificazione e Definizione del Perimetro (*Audit Plan*):**
   * Il Lead Auditor definisce l'obiettivo (es. *Audit interno integrato ISO 27001 + NIS2*), i reparti coinvolti (**IT Operations, SOC, HR, Legal/DPO, Acquisti, Facility**) e invia il calendario dettagliato con 2–3 settimane di anticipo.
2. **Analisi Documentale (*Stage 1 / Desk Review*):**
   * L'auditor verifica l'esistenza, la data di approvazione e la coerenza dei documenti: *Politica di Sicurezza*, *Metodologia e Registro Rischi*, *SoA (Statement of Applicability)*, *Registro Trattamenti GDPR*, *Piano Incident Response* (con tempistiche 24h/72h ACN e Garante) e *BCP/DRP*.
3. **Interviste e Verifiche Tecniche sul Campo (*Stage 2 / Fieldwork*):**
   * È il cuore dell'audit. Seguendo il principio **"Show me, don't just tell me"** (*Mostrami, non limitarti a raccontarlo*), l'auditor chiede ai referenti tecnici di condividere lo schermo ed estrarre log, configurazioni e ticket davanti a lui.
4. **Classificazione dei Risultati (*Audit Findings*):**
   * Ogni verifica viene classificata come **Conformità (OK)**, **Osservazione / OFI** (spunto di miglioramento), **Non Conformità Minore** o **Non Conformità Maggiore**.
5. **Piano di Azioni Correttive (*CAPA*) e Chiusura:**
   * Per ogni Non Conformità viene aperto un piano di rientro con analisi della causa radice, azione correttiva, responsabile e scadenza verificata in fase di *Follow-Up*.

---

## 2. Simulazione Reale: Dialogo tra Lead Auditor, IT Manager e SOC Analyst

Ecco come si svolge realmente un'intervista tecnica durante un audit su **Gestione Accessi (IAM)** e **Monitoraggio Log**:

* **Lead Auditor:** *"Nella vostra Policy di Sicurezza c'è scritto che gli account dei dipendenti dimessi vengono disabilitati entro 24 ore dalla cessazione. Possiamo verificare come funziona il flusso e prendere un campione?"*
* **IT Manager:** *"Certamente. Quando HR chiude un contratto, apre automaticamente un ticket su ServiceNow verso il team IT. Le mostro la coda dei ticket chiusi nell'ultimo trimestre."*
* **Lead Auditor:** *"Perfetto. Scegliamo a caso 3 nominativi da questo elenco HR: **Mario Rossi** (cessato il 15 maggio), **Laura Bianchi** (cessata il 3 giugno) e **Luca Verdi** (cessato il 20 luglio). Apriamo Active Directory / Entra ID e i log del SIEM per vedere l'orario esatto di disabilitazione e l'ultimo accesso effettuato."*
* **SOC Analyst:** *(Condivide lo schermo del SIEM)* *"Ecco la query sui log di autenticazione per Mario Rossi: l'account è stato disabilitato alle 17:45 del 15 maggio (Event ID 4725), e non risultano tentativi di accesso VPN o Microsoft 365 successivi a quell'ora."*
* **Lead Auditor:** *"Ottimo, evidenza oggettiva verificata: controllo conforme."*

---

## 3. Classificazione dei Risultati (*Audit Findings*)

| Esito | Significato Operativo | Esempio Reale in una Media/Grande Azienda |
| :--- | :--- | :--- |
| **Conformità (OK)** | Il controllo è documentato, applicato regolarmente e supportato da prove tecniche. | MFA attiva sul 100% degli accessi VPN e Cloud, verificata nei log di autenticazione. |
| **Osservazione / OFI** | *Opportunity for Improvement*: il requisito è rispettato, ma c'è margine per renderlo più robusto. | Il piano Incident Response è completo, ma non include ancora il link diretto al nuovo portale ACN. |
| **Non Conformità Minore (NC Minore)** | Singola svista isolata o carenza formale che non compromette l'intero sistema. | Su 15 laptop campionati, 1 portatile muletto di magazzino aveva l'agente EDR non aggiornato da 12 giorni. |
| **Non Conformità Maggiore (NC Maggiore)** | Mancanza totale di un controllo critico o falla sistemica che espone l'azienda a gravi rischi. | Mancata revoca di 4 utenze VPN di consulenti esterni cessati da mesi, oppure assenza totale di test di ripristino dei backup. |

---

## 4. Esempio Reale: Scheda di Non Conformità (NC) & Piano CAPA

Quando emerge una Non Conformità, il team Compliance/IT compila una scheda strutturata come questa per portarla a chiusura prima del *Follow-Up*:

* **ID Rilievo:** `NC-MIN-2026-04` (Controllo ISO 27001 `A.8.13` / Requisito NIS2 Continuità Operativa)
* **Descrizione dell'Evidenza Rilevata:** Durante la verifica dei backup del server gestionale ERP, si è riscontrato che i backup giornalieri vengono eseguiti correttamente su storage NAS, ma l'ultimo test documentato di ripristino (*Restore Test*) risale a 16 mesi fa (oltre la frequenza semestrale prevista dalla Policy interna).
* **Analisi della Causa Radice (*Root Cause Analysis*):** Mancanza di un task ricorrente pianificato nel sistema di ticketing IT e assenza di una checklist standardizzata per verbalizzare il test di ripristino.
* **Azione Correttiva Immediata (*Containment*):** Esecuzione immediata di un *Restore Test* del database ERP su una macchina virtuale isolata entro 10 giorni lavorativi, con verifica dell'integrità dei dati da parte del responsabile applicativo.
* **Azione Preventiva (*CAPA*):** Creazione di un ticket ricorrente automatico ogni 6 mesi su ServiceNow assegnato al Team Infrastruttura, con allegato il modello di verbale da firmare a fine test.
* **Responsabile & Scadenza:** IT Infrastructure Manager — Chiusura entro **30 giorni**.
* **Stato Follow-Up Auditor:** **CHIUSA CON ESITO POSITIVO** (acquisito verbale del test eseguito il 18/10/2026 con screenshot di avvio VM ripristinata).

---

[⬅️ Torna alla Scheda 01: Dettaglio Operativo in Italia](01-confronto-normativo-italia.md) | [🏠 Indice](README.md) | [Vai alla Scheda 03: Checklist Evidenze Tecniche & Colloqui ➡️](03-checklist-evidenze-tecniche-audit.md)
