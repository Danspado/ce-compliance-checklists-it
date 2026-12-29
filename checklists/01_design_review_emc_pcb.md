# Checklist 01 — Design Review EMC & Layout PCB

Riferimento: Direttiva **EMC 2014/30/UE** (EN 55032 / EN 55035, EN IEC 61000-6-2 / -6-4).  
Guida completa: https://www.techcomplianceitalia.it/guide/errori-emc-pcb-come-superare-camera-anecoica/

## Stackup e Piani di Massa
- [ ] È presente almeno un piano di massa continuo (solid GND plane) sotto segnali veloci, clock e bus differenziali.
- [ ] Nessun segnale ad alta velocità attraversa tagli o slot nel piano di massa di riferimento.
- [ ] Separazione tra masse analogiche/digitali gestita senza creare loop di ritorno incontrollati.
- [ ] Presenza di via stitching perimetrali e attorno ai cambi di layer dei segnali critici.

## Alimentazione e Convertitori DC/DC
- [ ] Loop ad alta `di/dt` dei regolatori switching (input cap, MOSFET, induttore, diodo) ridotto al minimo.
- [ ] Piano di massa e nodo SW schermati rispetto a connettori esterni e sezioni sensibili/RF.
- [ ] Condensatori di decoupling posizionati immediatamente adiacenti ai pin VCC/GND di MCU e IC veloci.
- [ ] Filtri di ingresso AC/DC (modo comune e differenziale) dimensionati e riferiti alla massa chassis se presente.

## Interfacce Esterne, Cavi ed ESD
- [ ] Tutti gli ingressi/uscite verso l'esterno dispongono di protezioni ESD/TVS posizionate subito vicino al connettore.
- [ ] Ferriti, filtri RC/LC o choke di modo comune previsti sulle linee I/O lunghe o esposte.
- [ ] Schermi dei cavi terminati a 360° sul connettore o sullo chassis metallico (niente pigtail lunghi).
- [ ] Segnali di clock/oscillatori instradati lontani da bordi PCB e fasci di cavi.

## Preparazione Laboratorio (Camera Anecoica)
- [ ] Ambiente d'uso dichiarato chiaramente (residenziale/commerciale vs industriale).
- [ ] Firmware/modalità di prova *worst-case* predisposti (tutte le interfacce attive e carichi nominali).
- [ ] Criteri di accettazione immunità (A/B/C) documentati prima dell'inizio delle prove.
- [ ] Compromesso tra filtraggi EMC (condensatori Y, distanze al bordo) e Safety elettrica verificato insieme.
