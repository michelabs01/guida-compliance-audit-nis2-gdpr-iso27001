# 🇮🇹 Scheda 01: Dettaglio Operativo in Italia — NIS2, GDPR e ISO/IEC 27001

> Per lavorare nella sicurezza informatica di una media o grande azienda italiana bisogna conoscere non solo i tools tecnici, ma anche **chi vigila, quali documenti sono obbligatori e quali scadenze scattano quando avviene un incidente**.

---

## 1. Direttiva NIS2 in Italia (`D.Lgs. 138/2024`) & ACN

La NIS2 innalza drasticamente il livello di sicurezza richiesto alle aziende italiane medio-grandi (energia, trasporti, banche, sanità, PA, infrastrutture digitali, agroalimentare, chimica, manifatturiero critico) e a tutta la loro **catena di fornitura (Supply Chain)**.

* **Registrazione e Censimento su Portale ACN:** le organizzazioni rientranti nel perimetro devono registrarsi sulla piattaforma dell'**Agenzia per la Cybersicurezza Nazionale (ACN)**, nominare un **Punto di Contatto** e aggiornare l'elenco dei propri asset/IP pubblici.
* **Responsabilità degli Organi di Amministrazione (CdA):** la sicurezza cyber non è più delegabile solo al reparto IT. Il Consiglio di Amministrazione deve approvare le misure di gestione del rischio, seguire formazione specifica e risponde personalmente in caso di grave inadempienza.
* **Le 3 Scadenze Obbligatorie verso CSIRT Italia in caso di Incidente Significativo:**
  1. **Entro 24 ore (Pre-notifica):** prima allerta rapida al CSIRT Italia indicando se l'incidente è sospettato di essere causato da atti illeciti/malevoli o se può avere impatto transfrontaliero.
  2. **Entro 72 ore (Notifica di Incidente):** aggiornamento con valutazione iniziale della gravità, impatto e primi Indicatori di Compromissione (**IOC**).
  3. **Entro 1 mese (Relazione Finale):** descrizione dettagliata dell'incidente, causa radice (*Root Cause Analysis*), misure di mitigazione applicate e azioni correttive.

---

## 2. GDPR (`Reg. UE 2016/679`) & Garante Privacy

Il GDPR tutela qualsiasi informazione che identifichi una persona fisica (dipendenti, clienti, pazienti, fornitori) e impone all'azienda il principio di **Accountability (Responsabilizzazione)**: non basta proteggere i dati, bisogna **poter dimostrare** con documenti e log come li si protegge.

* **Figure Chiave:** il **Titolare del Trattamento** (l'azienda), il **Responsabile del Trattamento** (fornitori esterni nominati tramite *DPA - Data Processing Agreement*) e il **DPO (*Data Protection Officer*)**, figura indipendente obbligatoria nelle PA e nelle aziende che trattano dati su larga scala o categorie particolari.
* **Documenti Fondamentali Controllati negli Audit:**
  * **Registro dei Trattamenti (Art. 30):** mappa completa di tutti i flussi di dati personali dell'azienda (chi li tratta, dove sono salvati, per quanto tempo e con quali misure di sicurezza).
  * **DPIA (*Data Protection Impact Assessment*):** valutazione d'impatto obbligatoria prima di avviare trattamenti ad alto rischio (es. videosorveglianza, biometria, nuovi sistemi di monitoraggio).
  * **Registro dei Data Breach (Art. 33–34):** ogni violazione di dati personali va annotata; se comporta un rischio per i diritti delle persone, va notificata al **Garante Privacy entro 72 ore** dalla scoperta.

---

## 3. ISO/IEC 27001:2022 (Sistema di Gestione Sicurezza Informazioni - SGSI)

La **ISO 27001** è lo standard internazionale più diffuso al mondo per governare la sicurezza delle informazioni secondo il ciclo di miglioramento continuo **PDCA (*Plan - Do - Check - Act*)**.

* **Perimetro (Scope) e Analisi dei Rischi:** l'azienda definisce quali processi/sedi certificare, identifica gli asset informativi, valuta minacce e vulnerabilità e decide come trattare ogni rischio (mitigare, accettare, trasferire o evitare).
* **Statement of Applicability (SoA — Dichiarazione di Applicabilità):** è il documento "cuore" dell'audit ISO 27001. Elenca tutti i **93 controlli dell'Annex A** (divisi in 4 temi: **37 Organizzativi, 8 Persone, 14 Fisici, 34 Tecnologici**) e spiega per ciascuno se è applicabile, come è implementato o perché è stato escluso.

---

[⬅️ Torna all'Indice Principale (README.md)](README.md) | [Vai alla Scheda 02: Come Eseguire un Audit Step-by-Step ➡️](02-processo-audit-step-by-step.md)
