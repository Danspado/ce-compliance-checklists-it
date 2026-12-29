# Checklist Tecniche CE, EMC, Safety, Macchine 2023/1230 e CRA (IT)

Raccolta open-source di **checklist operative in italiano** per uffici R&D, progettisti hardware/firmware, EMS, costruttori di macchine e PMI manifatturiere che sviluppano prodotti destinati al mercato dell'Unione Europea.

Mantenuto da **[Tech Compliance Italia](https://www.techcomplianceitalia.it)** — consulenza ingegneristica B2B su tutto il territorio nazionale.

> **Avvertenza:** queste checklist sono strumenti tecnici di autovalutazione e preparazione alla Design Review. Non sostituiscono l'analisi normativa puntuale sulla Gazzetta Ufficiale UE, le prove presso laboratori accreditati né la Dichiarazione di Conformità UE. **Tech Compliance Italia non è un laboratorio accreditato né un Organismo Notificato.**

---

## Strumenti online gratuiti collegati

- **[Wizard interattivo Verifica Direttive CE e Scadenze 2027](https://www.techcomplianceitalia.it/strumenti/verifica-direttive-ce/)** — scopri in 6 domande quali direttive/regolamenti UE si applicano al tuo prodotto.
- **[Generatore gratuito bozza Dichiarazione di Conformità UE](https://www.techcomplianceitalia.it/strumenti/generatore-dichiarazione-conformita-ue/)** — crea bozze IT/EN/bilingui con controlli di coerenza su RED, Macchine 2023/1230 e quasi-macchine.
- **[Checklist Pre-Compliance CE & CRA (PDF 1 pagina)](https://www.techcomplianceitalia.it/risorse/checklist-precompliance-ce-cra/)** — versione pronta da stampare in ufficio tecnico.
- **[Guide Tecniche complete](https://www.techcomplianceitalia.it/guide/)** — approfondimenti operativi su EMC, Fascicolo Tecnico, RED, CRA e Regolamento Macchine.

---

## Indice delle checklist

| File | Ambito normativo | Utilizzo consigliato |
| :--- | :--- | :--- |
| [`checklists/01_design_review_emc_pcb.md`](checklists/01_design_review_emc_pcb.md) | **EMC 2014/30/UE** | Revisione schematico, stackup PCB, masse, filtraggio cavi e piano prove |
| [`checklists/01_design_review_emc_pcb.csv`](checklists/01_design_review_emc_pcb.csv) | **EMC 2014/30/UE** | Versione importabile su Excel / Notion / Jira / Issue tracker |
| [`checklists/02_safety_elettrica_lvd.md`](checklists/02_safety_elettrica_lvd.md) | **LVD 2014/35/UE** | Clearance/creepage, OVC/PD, guasto singolo, terra PE e componenti critici |
| [`checklists/03_regolamento_macchine_2023_1230_gap_check.md`](checklists/03_regolamento_macchine_2023_1230_gap_check.md) | **Reg. (UE) 2023/1230** | Gap analysis dalla Direttiva 2006/42/CE (scadenza **20 gennaio 2027**) |
| [`checklists/04_cybersecurity_red_3_3_cra_2027.md`](checklists/04_cybersecurity_red_3_3_cra_2027.md) | **RED art. 3.3 / CRA (UE) 2024/2847** | Hardening firmware, porte debug, SBOM, aggiornamenti firmati, vulnerability handling |
| [`checklists/05_modulo_radio_host_integration_red.md`](checklists/05_modulo_radio_host_integration_red.md) | **RED 2014/53/UE & ETSI EG 203 367** | Verifica integrazione moduli Wi-Fi, BLE, ESP32, LoRa e cellulari precertificati |
| [`checklists/06_fascicolo_tecnico_ce.md`](checklists/06_fascicolo_tecnico_ce.md) | **Fascicolo Tecnico CE** | Struttura dossier, valutazione rischi, CCL, manuale, targhetta e DoC UE |

---

## Principali scadenze UE 2026–2027

| Normativa | Data chiave | Impatto pratico principale |
| :--- | :--- | :--- |
| **Direttiva RED art. 3.3 (d, e, f)** | Attiva | Requisiti cybersecurity (EN 18031) sui dispositivi radio connessi |
| **Cyber Resilience Act — art. 14** | Attiva da set 2026 | Obblighi di notifica vulnerabilità attivamente sfruttate e incidenti gravi |
| **Regolamento Macchine (UE) 2023/1230** | **20 gennaio 2027** | Sostituisce la 2006/42/CE: RESS 1.1.9 corruzione dati, AI, istruzioni digitali |
| **Cyber Resilience Act (UE) 2024/2847** | **Dicembre 2027** | Piena applicazione per tutti i prodotti con elementi digitali (anche cablati) |

---

## Guide di approfondimento

- [Regolamento Macchine 2023/1230: cosa cambia nel 2027](https://www.techcomplianceitalia.it/guide/regolamento-macchine-2023-1230-cosa-cambia-2027/)
- [Errori EMC sul PCB: come superare la camera anecoica](https://www.techcomplianceitalia.it/guide/errori-emc-pcb-come-superare-camera-anecoica/)
- [Modulo radio certificato CE: devo rifare i test EMC e RED?](https://www.techcomplianceitalia.it/guide/modulo-radio-certificato-ce-test-emc-red/)
- [Prova EMC bocciata in camera anecoica: guida al troubleshooting](https://www.techcomplianceitalia.it/guide/prova-emc-bocciata-troubleshooting-emissioni-esd/)
- [Norme EN per Marcatura CE: EN 55032, 62368-1, 60204-1, 18031 e ISO 13849-1](https://www.techcomplianceitalia.it/guide/norme-en-marcatura-ce-elettronica-macchine/)
- [Cyber Resilience Act e RED 3.3: guida per PMI](https://www.techcomplianceitalia.it/guide/cyber-resilience-act-red-3-3-guida-pmi/)
- [Fascicolo Tecnico Marcatura CE: guida completa](https://www.techcomplianceitalia.it/guide/fascicolo-tecnico-marcatura-ce-guida-completa/)

## Licenza e contatti

Rilasciato con licenza **CC BY 4.0** (vedi [`LICENSE`](LICENSE)) — riutilizzabile liberamente citando **Tech Compliance Italia** (`https://www.techcomplianceitalia.it`).

- **Email:** `info@techcomplianceitalia.it`
- **Telefono:** `+39 392 890 6731`
- **LinkedIn:** [Tech Compliance Italia](https://www.linkedin.com/company/tech-compliance-italia/)
