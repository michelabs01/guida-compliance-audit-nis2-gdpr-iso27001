# 🇮🇹 Scheda 01: Dettaglio Operativo in Italia — NIS2, GDPR e ISO/IEC 27001 (Con Casi Pratici)

> In una media o grande azienda italiana, **NIS2, GDPR e ISO 27001** non vivono in compartimenti stagni: spesso un singolo incidente informatico attiva contemporaneamente gli obblighi verso **ACN/CSIRT Italia**, verso il **Garante Privacy** e le procedure interne del **Sistema di Gestione ISO 27001**. Vediamo nel dettaglio come funzionano con esempi reali.

---

## 1. Direttiva NIS2 in Italia (`D.Lgs. 138/2024`) & ACN

La direttiva **NIS2** (recepita in Italia con il Decreto Legislativo 138/2024) ha ampliato enormemente la platea delle aziende obbligate, dividendole in **Soggetti Essenziali** (es. energia, trasporti, banche, sanità, PA centrale, infrastrutture digitali) e **Soggetti Importanti** (es. manifatturiero medio-grande, agroalimentare, chimica, corrieri/logistica, gestione rifiuti, fornitori ICT).

### Cosa deve fare concretamente un'azienda italiana?
1. **Censimento sul Portale ACN:** ogni anno l'azienda deve registrarsi o aggiornare i propri dati sulla piattaforma dell'**Agenzia per la Cybersicurezza Nazionale (ACN)**, indicando il **Punto di Contatto** (spesso il CISO o il Responsabile IT), l'elenco degli indirizzi IP pubblici e i domini gestiti.
2. **Governance e Responsabilità del CdA:** la NIS2 stabilisce che il Consiglio di Amministrazione (CdA) non può più dire *"se ne occupa il tecnico IT"*. Gli amministratori devono approvare formalmente l'analisi dei rischi cyber, stanziare il budget adeguato, seguire una formazione periodica obbligatoria e possono essere sanzionati personalmente (fino alla sospensione temporanea dagli incarichi dirigenziali nei casi più gravi).
3. **Sicurezza della Supply Chain (Catena di Fornitura):** un'azienda soggetta a NIS2 deve valutare anche la sicurezza dei propri fornitori critici (es. chi gestisce il software gestionale ERP, il cloud o la manutenzione remota degli impianti), inserendo clausole contrattuali di sicurezza e diritto di audit.

### Caso Pratico NIS2: Cronoprogramma Obbligatorio in Caso di Attacco
* **Scenario:** alle **02:00 di notte di martedì**, il SOC rileva un tentativo di cifratura ransomware su alcuni server di un'azienda manifatturiera italiana (Soggetto Importante NIS2) che blocca temporaneamente la logistica.
* **Entro le 02:00 di mercoledì (24 ore — Pre-notifica):** il Punto di Contatto invia la prima segnalazione tramite il portale del **CSIRT Italia (ACN)**, indicando che è in corso un incidente significativo probabilmente di natura malevola e se ha impatti su altri paesi UE.
* **Entro le 02:00 di venerdì (72 ore — Notifica di Incidente):** l'azienda invia l'aggiornamento tecnico con una prima stima dell'impatto (sistemi coinvolti, interruzione operativa), la gravità e gli **Indicatori di Compromissione (IOC)** rilevati dal SOC (IP attaccanti, hash malware) così che CSIRT Italia possa allertare altre aziende italiane.
* **Entro 1 mese (Relazione Finale):** l'azienda consegna il report completo con la **Root Cause Analysis** (come sono entrati, es. VPN senza MFA), le misure di contenimento/ripristino adottate e il piano per evitare che riaccada.

---

## 2. GDPR (`Reg. UE 2016/679`) & Garante Privacy: Applicazione Pratica

Il **GDPR** non riguarda solo i reparti legali: ha un impatto tecnico diretto su ogni database, file server, log e laptop aziendale. Il principio cardine è l'**Accountability**: l'azienda deve dimostrare con fatti e log di aver applicato misure tecniche e organizzative adeguate (*Art. 32 GDPR*).

### Documenti e Ruoli Chiave in una Media/Grande Azienda
* **Registro dei Trattamenti (Art. 30):** è la mappa censuaria di tutti i dati personali trattati (es. *Gestione Paghe HR*, *CRM Clienti*, *Videosorveglianza*, *Log di navigazione dipendenti*). Per ogni voce indica: finalità, categorie di dati, dove risiedono, tempi di conservazione (*Data Retention*) e misure di sicurezza adottate.
* **DPO (*Data Protection Officer*):** consulente o manager indipendente che sorveglia la conformità, funge da punto di contatto con il **Garante Privacy** e viene consultato in caso di nuovi progetti o Data Breach.
* **DPIA (*Valutazione d'Impatto*):** documento tecnico-legale obbligatorio prima di introdurre tecnologie ad alto rischio per i diritti delle persone (es. geolocalizzazione mezzi aziendali, sistemi di controllo accessi biometrici, software di monitoraggio DLP).

### Caso Pratico GDPR: Furto di un Laptop Aziendale (Data Breach)
* **Scenario:** venerdì sera a un commerciale viene rubato lo zaino in stazione con dentro il PC portatile aziendale contenente i contratti e i dati anagrafici di 2.500 clienti.
* **Caso A — Il disco è cifrato (BitLocker / FileVault attivo) e il PC è spento/bloccato:** l'IT/SOC verifica sui log che il disco aveva la cifratura attiva con chiave robusta. I dati risultano **inaccessibili** a terzi: il Data Breach viene annotato nel **Registro interno dei Data Breach**, ma **non serve notificarlo al Garante né ai clienti** perché non c'è rischio reale di divulgazione.
* **Caso B — Il disco NON era cifrato:** i dati personali sono esposti. Scatta l'obbligo di **notifica al Garante Privacy entro 72 ore** dalla scoperta (Art. 33) e, se il rischio per i clienti è elevato (es. dati bancari o sanitari), anche la **comunicazione diretta a tutti i 2.500 interessati** (Art. 34).

---

## 3. ISO/IEC 27001:2022 (SGSI) & Esempio di SoA

La **ISO/IEC 27001:2022** è lo standard internazionale per costruire un **Sistema di Gestione per la Sicurezza delle Informazioni (SGSI)**. A differenza di NIS2 e GDPR che dicono *cosa* raggiungere, la ISO 27001 fornisce il **metodo operativo** (*Plan-Do-Check-Act*) e **93 controlli concreti (Annex A)** suddivisi in 4 aree:
* **37 Controlli Organizzativi** (es. policy, ruoli, gestione fornitori, classificazione informazioni, gestione incidenti).
* **8 Controlli sulle Persone** (es. controlli pre-assunzione, formazione awareness, accordi di riservatezza).
* **14 Controlli Fisici** (es. badge di accesso, allarmi, sicurezza sala server, smaltimento sicuro dischi).
* **34 Controlli Tecnologici** (es. autenticazione MFA, crittografia, backup, logging, filtro web, gestione vulnerabilità).

### Esempio Concreto: Come si Compila una Riga della SoA (*Statement of Applicability*)

| ID Controllo Annex A | Titolo Controllo | Applicabile? | Giustificazione / Modalità di Implementazione in Azienda | Evidenza per l'Auditor |
| :--- | :--- | :--- | :--- | :--- |
| **A.8.5** | Autenticazione Sicura | **SÌ** | Accesso a VPN, Microsoft 365 e sistemi amministrativi protetto da **MFA obbligatoria** e password policy minima 14 caratteri. | Screenshot policy Conditional Access Entra ID + log accessi MFA. |
| **A.8.13** | Backup delle Informazioni | **SÌ** | Backup giornalieri incrementali e settimanali completi secondo regola **3-2-1** con copia immutabile off-site. | Log console Veeam + verbale semestrale di Restore Test. |
| **A.8.28** | Sviluppo Sicuro (*Secure Coding*) | **NO** | L'azienda non sviluppa software internamente; utilizza esclusivamente piattaforme SaaS e pacchetti commerciali standard. | Elenco asset software e organigramma aziendale (assenza team Dev). |

---

[⬅️ Torna all'Indice Principale (README.md)](README.md) | [Vai alla Scheda 02: Come Eseguire un Audit Step-by-Step ➡️](02-processo-audit-step-by-step.md)
