# Agenda Smart — UX & Recommendation System Case Study

## Descrizione
Agenda Smart è un progetto di interaction design e progettazione concettuale di un sistema intelligente di supporto decisionale per la gestione del tempo quotidiano.

Il progetto nasce dall’analisi delle difficoltà che molte persone incontrano nel decidere come utilizzare il proprio tempo in modo equilibrato tra produttività, benessere e riposo.

L’obiettivo del sistema non è sostituire l’utente nelle decisioni, ma supportarlo attraverso suggerimenti contestuali, realistici e non giudicanti.

---

## Obiettivi del progetto
- Ridurre il carico cognitivo legato alle decisioni quotidiane
- Favorire equilibrio tra studio/lavoro e benessere personale
- Supportare l’utente nei momenti di stanchezza o indecisione
- Progettare un’interazione semplice, empatica e flessibile

---

## Componenti del progetto

### 🎨 Interaction Design & UX Research
Il progetto include:
- Analisi dello spazio del problema
- User research qualitativa e quantitativa
- Interviste e questionari
- Personas
- Definizione dei requisiti
- Scenari d’uso
- Prototipazione low-fidelity

Documento completo disponibile nel PDF:
- `Progetto Interaction Design.pdf`

---

### 🧠 Recommendation System Concept
Agenda Smart integra un sistema di raccomandazione ibrido progettato per suggerire attività coerenti con:
- obiettivi personali
- tempo disponibile
- livello di energia
- benessere dell’utente

Il modello combina:
- Recommendation System knowledge-based
- Collaborative filtering item-based
- Algoritmi di scoring dinamico

Documento tecnico disponibile nel PDF:
- `agenda smart.pdf`

---

## Tecnologie e concetti affrontati
- User-Centred Design (UCD)
- UX/UI Design
- Personas & User Research
- Recommendation Systems
- Collaborative Filtering
- Knowledge-Based Systems
- Decision Support Systems
- Interaction Design

---

## Algoritmo di scoring
Il sistema utilizza una funzione di scoring per classificare le attività:

```text
I = (S * w1) + (H * w2) - (T * w3)
