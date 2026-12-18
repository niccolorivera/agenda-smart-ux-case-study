# Agenda Smart

La progettazione di un sistema che aiuta a decidere come usare il proprio tempo, senza sostituirsi alla persona.

## Contesto

Progetto individuale per Interaction Design e Recommendation System. È un concept: descrive il modello e l'interazione. Il punteggio di raccomandazione è stato poi realizzato in un prototipo funzionante, [SideQuest](https://github.com/niccolorivera/sidequest-adaptive-wellbeing-app), che è un progetto a parte.

Il punto di partenza è la difficoltà di scegliere cosa fare in un dato momento, tenendo insieme studio o lavoro, benessere e riposo.

## Cosa è stato fatto

- Analisi del problema secondo lo User-Centred Design.
- Ricerca utente con interviste semi-strutturate e un questionario online.
- Tre personas, da cui ho derivato requisiti funzionali, di usabilità e di esperienza d'uso.
- Scenari d'uso e prototipi a bassa fedeltà: schizzi, poi wireframe riprodotti con l'aiuto dell'AI.
- Un modello di raccomandazione ibrido: knowledge-based come motore principale, con collaborative filtering item-based di supporto basato su valutazioni da 0 a 5.

Le attività vengono ordinate con un punteggio di importanza:

```text
I = (S * w1) + (H * w2) - (T * w3)
```

- `S`: quanto l'attività è coerente con gli obiettivi dell'utente.
- `H`: quanto fa bene alla salute.
- `T`: quanto costa in tempo ed energie.
- `w1`, `w2`, `w3`: pesi che bilanciano obiettivi, riposo e svago.

`S`, `H` e `T` sono valori tra 0 e 1. I pesi sono pensati per cambiare anche in base al gradimento e alla frequenza con cui un'attività viene svolta.

## Tecnologie e metodi

User-Centred Design, interaction design, personas, wireframe, recommendation system (knowledge-based e collaborative filtering).

## Risultati

Dalla ricerca emergono bisogni ricorrenti: gli strumenti di pianificazione aiutano con gli impegni fissi ma poco con le scelte flessibili, stanchezza e stress rendono più difficile decidere e il riposo è spesso associato a senso di colpa.

## Limiti

- Campione della ricerca limitato e non rappresentativo.
- Il concept è a bassa fedeltà. Nel prototipo di SideQuest il punteggio ha qualche termine in più rispetto alla formula (la percentuale di energia e ciò che si è fatto da poco) e sono ipotesi da verificare; la parte di collaborative filtering non è realizzata.
- Nessuna valutazione con utenti.
- Il modello non può tenere conto di scelte che l'utente non dichiara; senza valutazioni sul gradimento rischia l'overfitting.

---

Scheda del progetto: https://niccolorivera.github.io/progetti/agenda-smart
