# ✅ Scheda 03: Checklist Dettagliata Evidenze Tecniche & Guida ai Colloqui

> Durante un audit integrato (**NIS2 + GDPR + ISO 27001**), la domanda più frequente che i team tecnici si fanno è: *"Che cosa devo preparare concretamente da far vedere all'Auditor?"*. Qui trovi l'elenco completo delle **evidenze oggettive** suddivise per area, seguito dagli spunti pronti per i colloqui.

---

## 1. La Checklist delle Evidenze Tecniche (Cosa Mostrare Davvero)

### 🔐 Area 1: Controllo Accessi & Gestione Identità (IAM)
* **Perché viene controllata:** la compromissione delle credenziali è il primo vettore d'ingresso per ransomware e data breach (controlli ISO `A.5.15–A.5.18`, `A.8.5` + requisiti NIS2).
* **Evidenze esatte da preparare:**
  * [ ] **Policy MFA (Autenticazione Multi-Fattore):** screenshot delle regole *Conditional Access* (Entra ID) o del gateway VPN che dimostrano l'obbligo di MFA per tutti gli utenti e amministratori.
  * [ ] **Campione Onboarding & Offboarding:** 5 ticket HR di assunzione e 5 ticket di cessazione confrontati con i log di Active Directory/Entra ID per provare che gli account vengono disabilitati **entro i tempi previsti** (es. il giorno stesso delle dimissioni).
  * [ ] **Access Review Periodica:** verbale firmato semestrale di revisione degli appartenenti ai gruppi privilegiati (`Domain Admins`, `Global Admin`, `root` Linux) per dimostrare l'applicazione del principio del *Minimo Privilegio*.

### 🛡️ Area 2: Gestione Vulnerabilità, Patch & Hardening
* **Perché viene controllata:** NIS2 e ISO `A.8.8` impongono di individuare e correggere tempestivamente le falle note prima che vengano sfruttate.
* **Evidenze esatte da preparare:**
  * [ ] **Report di Vulnerability Assessment:** ultimi 3 report mensili/trimestrali generati da scanner (es. Nessus, Qualys, OpenVAS) con evidenza del piano di remediation per le CVE *Critical* e *High*.
  * [ ] **Stato Patch & EDR:** dashboard centralizzata (WSUS/Intune per i sistemi operativi; Defender/CrowdStrike/SentinelOne per l'EDR) che mostra la percentuale di copertura (>95%) su client e server.
  * [ ] **Crittografia Dischi Portatili:** report dalla console MDM/Intune che attesta l'attivazione di **BitLocker** (Windows) o **FileVault** (macOS) su tutti i laptop aziendali (prova fondamentale anche per il **GDPR** in caso di furto PC).

### 📡 Area 3: Logging, Monitoraggio SOC & Risposta agli Incidenti
* **Perché viene controllata:** per dimostrare capacità di rilevamento tempestivo e rispetto delle scadenze di legge (**24h/72h** verso CSIRT Italia e Garante Privacy).
* **Evidenze esatte da preparare:**
  * [ ] **Centralizzazione Log e Sincronizzazione Oraria (NTP):** configurazione del **SIEM** (Sentinel, Splunk, Wazuh) che dimostra la raccolta dei log critici, la sincronizzazione oraria via **NTP** e l'immutabilità/protezione dei log stessi.
  * [ ] **Registro Incidenti & Ticket SOC:** elenco anonimizzato dei ticket gestiti negli ultimi mesi con tempi di presa in carico e chiusura.
  * [ ] **Verbale Simulazione Incidente (*Tabletop Exercise*):** report dell'ultima esercitazione annuale (es. simulazione attacco Phishing/Ransomware) in cui il team ha testato la catena di escalation e la compilazione delle notifiche verso **ACN/CSIRT Italia** e **DPO/Garante**.

### 💾 Area 4: Backup & Continuità Operativa (BCP / DRP)
* **Perché viene controllata:** garantisce che l'azienda possa ripartire anche dopo un attacco ransomware o un guasto grave (requisito cardine di NIS2 e ISO `A.8.13–A.8.14`).
* **Evidenze esatte da preparare:**
  * [ ] **Architettura Backup 3-2-1 e Immutabilità:** configurazione dalla console di backup (es. Veeam, Commvault) che mostra almeno una copia **immutabile / air-gapped** (non cancellabile né cifrabile nemmeno da un amministratore compromesso).
  * [ ] **Verbali di Restore Test:** prove reali (screenshot, log e verbale firmato) del ripristino periodico di macchine virtuali e database critici con misurazione dei tempi effettivi rispetto a **RTO** (*Recovery Time Objective*) e **RPO** (*Recovery Point Objective*).

### 🤝 Area 5: Supply Chain (Fornitori) & Formazione Personale
* **Perché viene controllata:** molti incidenti nascono da fornitori esterni o da errori umani interni.
* **Evidenze esatte da preparare:**
  * [ ] **Albo Fornitori & Questionari Sicurezza:** questionari di valutazione cyber compilati dai fornitori IT critici (requisito NIS2) e nomine a Responsabile del Trattamento (**DPA Art. 28 GDPR**).
  * [ ] **Registri Formazione & Simulazioni Phishing:** attestati dei corsi annuali obbligatori (GDPR, Security Awareness e formazione specifica per il CdA prevista dalla NIS2) e report statistici delle campagne di phishing simulato.

---

## 2. Come Presentare Questo Lavoro ai Colloqui (HR vs Tech Lead / CISO)

Ecco due esempi concreti di come valorizzare questo repository durante un colloquio in un'azienda italiana medio-grande:

### Scenario A: Colloquio Conoscitivo con Recruiter HR (Non Tecnico)
* **Domanda tipica:** *"Vedo nel tuo CV/GitHub un lavoro su NIS2, GDPR e ISO 27001: come mai ti sei interessato anche a questi aspetti oltre alla parte tecnica?"*
* **Risposta Modello:**
  > *"Perché in una media o grande azienda italiana la sicurezza informatica non è fatta solo di firewall e terminali: è un lavoro di squadra tra IT, Legal, HR e Direzione. Ho voluto approfondire NIS2, GDPR e ISO 27001 per capire come il lavoro quotidiano di un tecnico contribuisce a proteggere l'azienda anche sul piano normativo — ad esempio rispettando le finestre di 24 e 72 ore verso ACN e Garante Privacy o raccogliendo le prove corrette durante un audit."*

### Scenario B: Colloquio Tecnico con Tech Lead / CISO / Auditor
* **Domanda tipica:** *"Se domani avessimo un audit ISO 27001 o dovessimo dimostrare la conformità NIS2 sui sistemi IT/SOC, quali evidenze tecniche prepareresti per prime?"*
* **Risposta Modello:**
  > *"Partirei dalle quattro aree ad impatto immediato: primo, **gestione identità**, mostrando le policy MFA attive e i log di revoca tempestiva delle utenze cessate; secondo, **vulnerability management**, portando gli ultimi report di scansione e lo stato di patching/EDR; terzo, **monitoraggio e incident response**, dimostrando che i log critici confluiscono sul SIEM con sincronizzazione NTP e che abbiamo playbook testati con le tempistiche CSIRT Italia; quarto, **continuità operativa**, mostrando i backup immutabili e i verbali degli ultimi restore test."*

---

[⬅️ Torna alla Scheda 02: Come Eseguire un Audit Step-by-Step](02-processo-audit-step-by-step.md) | [🏠 Torna all'Indice Principale (README.md)](README.md)
