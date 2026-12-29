# Checklist 05 — Integrazione Modulo Radio Precertificato CE (Host Integration)

Riferimento: **Direttiva RED 2014/53/UE** e linee guida **ETSI EG 203 367**.  
Guida completa: https://www.techcomplianceitalia.it/guide/modulo-radio-certificato-ce-test-emc-red/

## Documentazione del Modulo Scelto
- [ ] Disponibile Dichiarazione di Conformità UE firmata dal produttore del modulo.
- [ ] Disponibili **report di prova ETSI/EN completi** (non semplici estratti FCC o brochure commerciali).
- [ ] Disponibile il manuale di integrazione del modulo con limiti di alimentazione, antenna e firmware.

## Coerenza RF e Layout Hardware Host
- [ ] Tipo, geometria e guadagno massimo dell'antenna finale rientrano nei parametri già testati sul modulo.
- [ ] *Keep-out zone* dell'antenna integrata libera da piani di massa, batterie, viti e parti metalliche.
- [ ] Eventuali piste RF verso connettori u.FL/SMA progettate a impedenza controllata **50 Ohm**.
- [ ] Regolatori DC/DC switching e clock veloci opportunamente filtrati e lontani dall'area RF.
- [ ] Verificata eventuale co-locazione con altri trasmettitori radio simultanei sul medesimo prodotto.

## Test Obbligatori e Preparazione Laboratorio
- [ ] Pianificati i test **EMC EN 301 489-x** completi sull'apparecchio host finito (con radio attiva e in idle).
- [ ] Pianificate le verifiche di **spurie radiate** (*radiated spurious emissions*) sull'host completo.
- [ ] Eseguita la valutazione di sicurezza elettrica **art. 3.1(a)** (ricordando che sotto RED non ci sono soglie minime di tensione).
- [ ] Verificata esposizione ai campi elettromagnetici **EMF / SAR** (EN 62311 / EN 50663) alla distanza d'uso reale.
- [ ] Verificati i requisiti **RED art. 3.3** (EN 18031) sull'applicazione finale del dispositivo.
- [ ] Preparato un firmware di prova per canali basso/medio/alto e modalità TX/RX continua.

## Documentazione Finale Prodotto Host
- [ ] Nota tecnica scritta secondo **ETSI EG 203 367** che giustifica i test condotti eventualmente riutilizzati.
- [ ] Emessa la **Dichiarazione di Conformità UE del prodotto finito** a nome del fabbricante host.
