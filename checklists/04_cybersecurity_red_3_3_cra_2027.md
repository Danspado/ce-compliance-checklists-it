# Checklist 04 — Cybersecurity di Prodotto: RED art. 3.3 e Cyber Resilience Act (CRA)

Riferimenti: **Direttiva RED art. 3.3 (d/e/f, serie EN 18031)** e **Regolamento (UE) 2024/2847 (CRA)** — obblighi di segnalazione vulnerabilità art. 14 già attivi, piena applicazione **dicembre 2027**.  
Guida completa: https://www.techcomplianceitalia.it/guide/cyber-resilience-act-red-3-3-guida-pmi/

## Inquadramento Prodotto e Classificazione
- [ ] Censite tutte le interfacce di comunicazione del prodotto (Wi-Fi, BLE, LTE, Ethernet, USB, seriali/bus industriali).
- [ ] Verificata l'applicabilità di RED art. 3.3 (d rete, e privacy/dati personali, f frodi) se presente radio.
- [ ] Identificata la categoria CRA (prodotto standard, importante Classe I/II o critico) e il **periodo di supporto di sicurezza** dichiarato.

## Hardening Hardware e Interfacce di Produzione
- [ ] Nessuna password di default condivisa o credenziale hard-coded nel firmware.
- [ ] Porte di debug (**JTAG, SWD, UART**, console bootloader) disabilitate logicamente o protette negli esemplari di produzione.
- [ ] Servizi di rete, porte TCP/UDP e protocolli legacy non necessari disattivati *by default*.
- [ ] Capacità di lettura dump firmware dalla Flash protetta (readout protection / security fuses).

## Crittografia, Aggiornamenti e SBOM
- [ ] Comunicazioni sensibili protette con protocolli cifrati standard aggiornati (es. TLS) senza algoritmi obsoleti.
- [ ] Aggiornamenti firmware (OTA o locali) **firmati crittograficamente**, autenticati e protetti da downgrade non autorizzati.
- [ ] Gestione sicura in caso di interruzione alimentazione durante update (rollback / dual-bank).
- [ ] Prima versione della **SBOM** (*Software Bill of Materials*, es. CycloneDX o SPDX) generata e collegata alla release firmware.

## Processo Post-Vendita e Fascicolo Tecnico
- [ ] Definito un canale pubblico per segnalare vulnerabilità (es. pagina web o indirizzo email dedicato).
- [ ] Formalizzata una procedura interna di **vulnerability handling**, valutazione CVE, rilascio patch e notifica agli utenti.
- [ ] Predisposto il flusso di gestione per gli obblighi di segnalazione art. 14 CRA (vulnerabilità attivamente sfruttate / incidenti gravi).
- [ ] Evidenze di cybersecurity integrate dentro il Fascicolo Tecnico CE e richiamate nel manuale d'uso.
