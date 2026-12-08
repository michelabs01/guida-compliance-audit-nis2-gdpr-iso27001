# 📋 Scheda 02: Come Eseguire un Audit in Azienda Step-by-Step

> Che si tratti di un **Audit Interno** (condotto dal team Compliance/Internal Audit aziendale), di un **Audit di Seconda Parte** (eseguito da un cliente importante per verificare la Supply Chain NIS2) o di un **Audit di Certificazione ISO 27001**, il processo segue sempre **5 fasi precise**.

---

## Flusso Operativo di un Audit Aziendale

```mermaid
flowchart LR
    F1["1. Piano di Audit\n& Scope"] --> F2["2. Review Documentale\n(Policy, SoA, Registri)"]
    F2 --> F3["3. Verifiche sul Campo\n(Interviste + Evidenze IT)"]
    F3 --> F4["4. Report di Audit\n(Conformità / NC)"]
    F4 --> F5["5. Piano CAPA &\nFollow-Up"]
```

---

## Fase 1: Pianificazione e Definizione del Perimetro (*Audit Plan*)
* **Cosa si fa:** il Lead Auditor definisce l'obiettivo (es. verifica conformità ISO 27001 + requisiti NIS2), il perimetro delle sedi/sistemi inclusi e invia con 2–3 settimane di anticipo il **Piano di Audit** con gli orari delle sessioni per ciascun reparto (**IT Operations, SOC, HR, Legal/DPO, Acquisti/Fornitori, Facility**).
* **Consiglio pratico:** l'audit non è un "interrogatorio di polizia", ma una verifica oggettiva basata su **evidenze campionarie** (*sampling*).

## Fase 2: Analisi Documentale (*Stage 1 / Desk Review*)
* **Cosa si fa:** prima ancora di parlare con i tecnici, l'auditor legge i documenti di governo per verificare che esistano, siano approvati dalla Direzione e siano aggiornati almeno annualmente:
  * Politica per la Sicurezza delle Informazioni e Politica Privacy.
  * Metodologia di **Valutazione dei Rischi** e registro dei rischi aggiornato.
  * **Statement of Applicability (SoA)** per ISO 27001 e **Registro dei Trattamenti (Art. 30)** per GDPR.
  * Piano di **Incident Response** (con tempistiche 24h/72h ACN e Garante) e **Business Continuity / Disaster Recovery (BCP/DRP)**.

## Fase 3: Interviste e Verifiche Tecniche sul Campo (*Stage 2 / Fieldwork*)
* **La regola d'oro dell'Auditor (*"Show me, don't just tell me"*):** non basta che il responsabile IT dica *"Sì, abbiamo l'MFA attiva per tutti"*. L'auditor chiede di condividere lo schermo e **mostrare dal vivo** la console di Entra ID / Active Directory o i log.
* **Campionamento (*Sampling*):** l'auditor prende ad esempio **5 dipendenti assunti nell'ultimo anno** e **5 dipendenti dimessi**, e verifica nei log HR e Active Directory che le utenze siano state create su richiesta formale e **disabilitate il giorno stesso della cessazione**.

## Fase 4: Classificazione dei Risultati (*Audit Findings*)

| Esito | Significato Operativo | Esempio Reale in Azienda |
| :--- | :--- | :--- |
| **Conformità (OK)** | Il controllo è documentato, applicato e supportato da evidenze oggettive. | MFA attiva sul 100% degli accessi VPN/Cloud e verificata nei log. |
| **Osservazione / OFI** | *Opportunity for Improvement*: il requisito è rispettato, ma il processo può essere migliorato per prevenire rischi futuri. | La procedura di gestione incidenti è valida, ma non cita ancora esplicitamente il portale ACN. |
| **Non Conformità Minore (NC Minore)** | Singola svista isolata o mancanza formale che non compromette l'intero sistema di sicurezza. | Su 10 server campionati, 1 server di test aveva l'antivirus disallineato da 10 giorni. |
| **Non Conformità Maggiore (NC Maggiore)** | Assenza totale di un controllo obbligatorio o falla sistemica che espone l'azienda a gravi rischi. | Nessun backup offline/immutabile dei database critici e nessun test di restore eseguito negli ultimi 2 anni. |

## Fase 5: Azioni Correttive (CAPA) e Chiusura
* Per ogni **Non Conformità**, l'azienda deve aprire una **CAPA (*Corrective and Preventive Action*)** indicando: **Analisi della Causa Radice** (perché è successo?), **Azione Correttiva** (cosa facciamo per risolverlo?), **Responsabile** e **Data di scadenza** (di solito 30–90 giorni). L'auditor chiude la NC solo dopo aver ricevuto l'evidenza tecnica dell'avvenuta risoluzione.

---

[⬅️ Torna alla Scheda 01: Dettaglio Operativo in Italia](01-confronto-normativo-italia.md) | [🏠 Indice](README.md) | [Vai alla Scheda 03: Checklist Evidenze Tecniche & Colloqui ➡️](03-checklist-evidenze-tecniche-audit.md)
