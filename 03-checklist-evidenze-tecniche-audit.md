# ✅ Scheda 03: Checklist Evidenze Tecniche dell'Auditor & Guida per Colloqui

> Questa scheda raccoglie le **evidenze concrete** che un auditor verifica durante i controlli operativi su IT, SOC, HR e Fornitori, più alcuni spunti pratici per raccontare questo lavoro sia a un selezionatore HR sia a un responsabile tecnico.

---

## 1. Checklist Operativa per l'Audit Integrato (NIS2 + GDPR + ISO 27001)

### 🔐 Controllo Accessi & Identità (IAM)
* [ ] **Autenticazione Multi-Fattore (MFA):** attiva obbligatoriamente su VPN, webmail/cloud (Microsoft 365 / Google Workspace) e tutti gli account amministrativi.
* [ ] **Joiner / Mover / Leaver (Onboarding & Offboarding):** ticket HR di autorizzazione all'assunzione, modifica permessi al cambio mansione e **revoca immediata** delle utenze il giorno delle dimissioni.
* [ ] **Revisione Periodica Privilegi (*Access Review*):** verbale semestrale/annuale di verifica degli appartenenti ai gruppi `Domain Admins` / `root` / amministratori cloud.

### 🛡️ Sicurezza Tecnica, Patch & Rete
* [ ] **Vulnerability Management:** report mensili/trimestrali di *Vulnerability Assessment* (es. Nessus, Qualys, OpenVAS) e rispetto degli SLA di patching per vulnerabilità critiche.
* [ ] **Hardening & Antimalware/EDR:** console EDR (Defender, CrowdStrike, SentinelOne) aggiornata su tutti gli endpoint e server.
* [ ] **Segmentazione di Rete & Crittografia:** separazione tra rete uffici, rete ospiti, server e ambienti industriali (OT), oltre a cifratura dischi portatili (**BitLocker / FileVault** — fondamentale anche per il GDPR in caso di furto laptop!).

### 📡 Logging, Monitoraggio SOC & Incident Response
* [ ] **Centralizzazione e Integrità dei Log:** invio dei log critici (Active Directory, Firewall, VPN, Cloud) a un **SIEM**, con sincronizzazione oraria (**NTP**) e protezione contro la cancellazione (requisito chiave sia ISO/NIS2 sia Provvedimento Amministratori di Sistema del Garante).
* [ ] **Playbook & Simulazioni (*Tabletop Exercise*):** registro degli incidenti gestiti e verbale di almeno un test annuale di simulazione attacco (es. simulazione Ransomware o Data Breach con verifica dei tempi **24h / 72h** verso CSIRT Italia e Garante).

### 💾 Backup & Continuità Operativa (BCP / DRP)
* [ ] **Strategia Backup 3-2-1 e Immutabilità:** copie di sicurezza isolate/immutabili per resistere ad attacchi ransomware.
* [ ] **Evidenza di Restore Test:** report periodico (non solo il log del backup riuscito, ma la **prova reale di aver ripristinato un server/database** verificando che i dati siano integri).

### 🤝 Supply Chain & Formazione Personale
* [ ] **Qualifica Fornitori IT:** questionari di sicurezza pre-contrattuali per i fornitori critici (obbligatorio per NIS2) e nomine a Responsabile del Trattamento (**DPA Art. 28 GDPR**).
* [ ] **Security Awareness & Simulazioni Phishing:** registri presenze dei corsi annuali obbligatori (GDPR + NIS2 anche per il CdA) e report delle campagne di phishing simulato.

---

## 2. Come Raccontare Questo Repository ai Recruiter (HR vs Tech Lead)

* **Al Recruiter HR (Non Tecnico):**
  > *"Oltre alla parte tecnica, ho creato una guida visiva su NIS2, GDPR e ISO 27001 perché in un'azienda medio-grande la sicurezza non è solo tecnologia: significa rispettare le scadenze di legge italiane (come le 24/72 ore verso ACN e Garante Privacy), proteggere i dati delle persone e collaborare con tutti i reparti durante gli audit."*
* **Al Tech Lead / CISO / Auditor (Tecnico):**
  > *"Ho mappato il collegamento pratico tra i requisiti normativi (NIS2, GDPR, Annex A ISO 27001) e le evidenze tecniche reali che il team IT e il SOC devono produrre: centralizzazione log con NTP, MFA, gestione vulnerabilità, backup immutabili con restore test e playbook di escalation allineati alle tempistiche CSIRT Italia."*

---

[⬅️ Torna alla Scheda 02: Come Eseguire un Audit Step-by-Step](02-processo-audit-step-by-step.md) | [🏠 Torna all'Indice Principale (README.md)](README.md)
