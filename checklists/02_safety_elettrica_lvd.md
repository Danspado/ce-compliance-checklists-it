# Checklist 02 — Safety Elettrica e Design Review LVD

Riferimento: Direttiva **LVD 2014/35/UE** (e RED art. 3.1a per prodotti radio), norme tipiche EN IEC 62368-1, EN 61010-1, EN 60204-1.  
Servizio di riferimento: https://www.techcomplianceitalia.it/servizi/consulenza-emc-design-review/

## Isolamenti e Ambiente d'Uso
- [ ] Categoria di Sovratensione (**OVC II/III**) e Grado di Inquinamento (**PD2/PD3**) definiti nelle specifiche iniziali.
- [ ] Altitudine massima dichiarata (&le; 2000 m oppure fattore correttivo applicato per altitudini superiori).
- [ ] Distanze di **Clearance** (in aria) e **Creepage** (superficiale, in funzione del CTI) verificate tra primario e SELV/ES1.
- [ ] Controllato che viti, distanziali metallici, dissipatori e fascette non riducano le distanze di isolamento.
- [ ] Eventuali asole (slot) fresate sul PCB considerate solo per l'aumento del creepage, non del clearance.

## Guasto Singolo e Protezione Termica
- [ ] Verificate le condizioni di **Single Fault Condition** (ventola bloccata, corto su triac/MOSFET/opto, NTC scollegato).
- [ ] Fusibile primario adeguatamente dimensionato per corrente nominale e potere di interruzione.
- [ ] Protezioni termiche e limitazioni di corrente verificate anche indipendentemente dal firmware.
- [ ] Verificato derating termico dei componenti critici e temperature massime sulle superfici accessibili.

## Messa a Terra (PE) e Costruzione Meccanica
- [ ] Per apparecchi in Classe I, continuità PE assicurata verso tutte le parti metalliche accessibili.
- [ ] Fissaggio del conduttore PE meccanicamente dedicato (prigioniero/dado con rondella dentellata, assenza di vernice isolante).
- [ ] Test IP/accessibilità dita di prova (sonda IEC) verificati sulle aperture dell'involucro.
- [ ] Grado di infiammabilità delle plastiche (UL 94 V-0 / V-1 / HB secondo norma applicabile) verificato sul datasheet.

## Componenti Critici (CCL)
- [ ] Alimentatore AC/DC, trasformatori, condensatori X/Y, varistori, fusibili e connettori di rete tracciati in *Critical Components List*.
- [ ] Certificati aggiornati (ENEC/IEC/UL) raccolti per ogni componente critico e relativi limiti di temperatura/tensione.
- [ ] Procedura interna per impedire sostituzioni equivalenti non approvate da Acquisti o EMS.
