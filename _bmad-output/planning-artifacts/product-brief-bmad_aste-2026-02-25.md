---
stepsCompleted: [1, 2, 3, 4, 5]
inputDocuments: ["_bmad-output/brainstorming/brainstorming-session-2026-02-24.md"]
date: 2026-02-25
author: Adelmo
---

# Product Brief: bmad_aste

## Executive Summary

bmad_aste è un motore di aste configurabile progettato per modernizzare e standardizzare la gestione di sistemi di asta legacy. Anziché riscrivere integralmente ogni sistema quando raggiunge fine vita (fantacalcio, eBay-style, venditore di auto online, ecc.), bmad_aste offre un'infrastruttura universale dove le REGOLE diventano configurazione, non codice. Il valore è nella velocità: deployment in giorni, non mesi, mantenendo l'esperienza unica di ogni contesto di asta.

Il modello di business combina open source (network effects), consulenza ricorrente per configurazioni, e la capacità di modernizzare sistemi legacy senza riscritture.

---

## Core Vision

### Problem Statement

Ogni piattaforma di aste (fantacalcio, marketplace, vendita di auto online) è costruita come un'isola isolata con regole cablate nel codice. Quando questi sistemi legacy raggiungono fine vita (framework obsoleti, scalabilità insufficiente, technical debt insostenibile), devono essere completamente riscritti da zero. Questo crea un ciclo infinito di sviluppo costoso e lento, dove ogni nuovo sistema ripete gli stessi errori architetturali dei precedenti.

Esempi concreti:
- **Asta fantacalcio a busta chiusa:** ogni giocatore fa 1 sola offerta, risultati alla fine
- **Asta fantacalcio online dinamica:** un giocatore alla volta, rilanci competitivi in tempo reale
- **Asta fantacalcio a mercato aperto:** tutti i giocatori disponibili, strategia di spesa con giochi di rilancio
- **eBay-style:** regole per marketplace tradizionali
- **venditore di auto online-style:** regole specifiche per noleggi e aste industriali

Oggi? Ogni sistema è separato, scritto da capo, con le stesse regole cablate nel codice.

### Problem Impact

- **Per gli organizzatori/venditori:** Non possono adattare le regole senza risorse di sviluppo significative
- **Per i business:** Ogni modernizzazione = mesi di sviluppo e downtime
- **Per i developer:** Riscrivono continuamente la stessa logica di asta con variazioni minime
- **Per il mercato:** Sistemi legacy rimangono in vita oltre il loro valore, oppure muoiono perché non vale il costo di riscrittura

### Why Existing Solutions Fall Short

- **eBay, fantacalcio, venditore di auto online** sono ottimizzati per IL LORO CASO SPECIFICO, non per altri
- **Framework generici di e-commerce** non catturano la complessità unica di ogni meccanismo d'asta
- **Custom development** è l'unica opzione oggi, il che significa alto costo, tempo lungo, rischio alto
- Nessuno ha creato un "motore di aste" veramente universale perché il problema sembra troppo vario - ma il vero insight è che la STRUTTURA è identica, cambiano solo le REGOLE

### Proposed Solution

bmad_aste è un **motore di asta universale configurabile** che separa l'infrastruttura dalle regole:

- **Un'architettura immutabile** che gestisce: partecipanti, offerte, sequenze, timing, comunicazioni
- **Un engine di regole** che consente di configurare: tipologia di asta (busta chiusa, dinamica, mercato aperto), limiti di offerta, criteri di assegnazione, visibilità dei dati, giochi di rilancio permessi
- **Deployment rapido:** Una nuova configurazione settimane, non mesi
- **Modernizzazione senza riscrittura:** Porti un sistema legacy da obsoleto a moderno in giorni, non anni

### Key Differentiators

1. **Universalità attraverso configurazione:** Non è un'asta di fantacalcio che potrebbe fare altro. È un motore che DIVENTA l'asta che ti serve tramite configurazione.

2. **Velocità di market:** Quando un sistema legacy muore, non lo riscrivi - lo resurreziona in una settimana con una nuova configurazione.

3. **Preservation dell'esperienza:** Ogni asta mantiene la sua identità e le sue regole uniche - il sistema non le forza a uniformarsi.

4. **Scalabilità moderna:** Infrastructure cloud-ready, stateless engine, configurazione-driven. Scalabilità a livello di aste gestite, non di componenti singoli.

5. **ROI immediato:** Il costo di "riscrivere" si riduce da mesi di dev a giorni di configurazione.

6. **Open Source + Consulenza Ricorrente:** La combinazione di motore open source e consulenza per configurazioni crea network effects - più persone lo configurano, più configurazioni esistono, più aste diventano possibili. Revenue ricorrente stabile, non ticket licensing.

7. **Libertà operativa per anchor customers:** eBay oggi è LOCKED in un singolo modello di asta. Se gli dai la libertà di lanciare 5 tipi di aste diverse senza riscrivere codice? È come avergli dato una nuova arma competitiva.

---

## Target Users

### Primary Users

#### 1. Marco - Il Creator Liberato
**Chi è:**
Un creatore che ha costruito un sistema unico e complesso 20 anni fa, ma è rimasto intrappolato nella tecnologia legacy (Lotus Notes). Ha una comunità fedele che dipende dal sistema, ma la piattaforma attuale non è mai potuta scalare oltre il gruppo storico.

**Il Contesto:**
- Sistema di asta fantacalcio on-premise con meccanica dinamica e intraday
- 2 sessioni di aste al giorno (13-14 e 17-18) da 20 anni
- Una decina di partecipanti fedeli
- Nessuna modifica al codice negli ultimi 15 anni (too risky - "se lo tocco, si rompe")
- Ultimo aggiornamento rilevante: introduzione del grace period ("ultimi 2 minuti non rilanciato = assegnato")
- Impossibilità di scalare online a causa dei vincoli legacy

**Il Dolore:**
- Sistema in via di dismissione (Lotus Notes stop del supporto)
- Comunità rischia di perdere l'asta storica che le appartiene
- Ha voluto per anni proporlo online ma la tecnologia glielo impediva
- Non può innovare perché il codice è fragile

**Come scopre bmad_aste:**
Adelmo (il creator stesso evoluto in imprenditore) propone: "Vedi, posso libera il tuo sistema dal legacy trasformandolo in configurazione. Rimane ESATTAMENTE la tua meccanica, ma su una piattaforma moderna."

**L'aha moment:**
"Posso finalmente portare online il sistema che ho creato. La comunità storica rimane felice, e il sistema non muore quando dismettono Lotus."

**User Journey:**
1. **Scoperta:** Accanto a Adelmo, vede il proof-of-concept di bmad_aste
2. **Onboarding:** Una sessione di mappatura delle regole attuali → configurazione
3. **Migrazione:** Trasporto della comunità storica dalla piattaforma legacy a bmad_aste
4. **Success:** Prima asta online con le stesse regole, identica esperienza
5. **Long-term:** Sistema rimane suo, riceve updates, comunità cresce (finalmente online)

**Value per lui:**
- Liberazione: Il sistema finalmente scala
- Preservazione: La meccanica unica rimane intatta
- Legacy to Modern: Passa da Lotus Notes a cloud-ready in settimane
- Community: La comunità storica rimane e può crescere

---

#### 2. Adelmo - L'Imprenditore Creator Urgente
**Chi è:**
Il creatore stesso, evolvuto: vede l'opportunità di modernizzare il sistema legacy E lanciarlo come piattaforma online moderna prima della prossima stagione di fantacalcio.

**Il Contesto:**
- Deve dismettere la piattaforma Lotus Notes precedente
- Ha urgency stagionale: DEVE lanciare prima della prossima stagione
- Vuole evoluzione meccanica: assegnazione probabilistica (non deterministica) + grace period
- Comunità storica 10 persone + nuovi utenti online
- Timeline stretta = impossibile riscrivere da zero

**Il Dolore:**
- Deadline stagionale è vincolo reale
- Impossibile riscrivere in 6-12 mesi
- Vuole evolvere le meccaniche (probabilistica) senza perdere strategia (grace period rimane critica)
- Rischio: se non lancia in tempo, perde la stagione

**Come scopre bmad_aste:**
È il creatore stesso che lo costruisce - sa che il motore universale è la soluzione al suo problema specifico.

**L'aha moment:**
"Con bmad_aste posso configurare la nuova meccanica in poche settimane. Lancio prima della stagione. La componente probabilistica rende eccitante senza togliere strategia."

**User Journey:**
1. **Visione:** Definisce meccanica evoluta (grace period + probabilistica)
2. **Configurazione:** Mappa la nuova logica di assegnazione in bmad_aste
3. **Launch Prep:** Prepara UX, community engagement, onboarding
4. **Go-live:** Lancia piattaforma 2-3 settimane prima stagione
5. **Scale:** Comunità storica + nuovi utenti da network
6. **Iterate:** La configurazione gli permette di testare varianti rapidamente

**Value per lui:**
- Time-to-market: Settimane, non mesi
- Innovation: Meccanica evoluta testabile senza rischio architetturale
- Scalabilità: Da 10 persone on-premise a comunità online potenzialmente illimitata
- Urgency solved: Deadline stagionale rispettata

---

#### 3. Il Consulente - L'Implementer Consulenziale
**Chi è:**
Un implementer/consulente specializzato in piattaforme di aste online. Storicamente vende 6-12 mesi di custom development per ogni nuovo cliente. Scopre bmad_aste e il suo modello di business cambia completamente.

**Il Contesto:**
- Clienti lo contattano: "Voglio piattaforma di aste online"
- Oggi: propone 6-12 mesi custom dev, costo alto, rischio alto
- Con bmad_aste: propone configurazione + consulenza in 4-8 settimane
- Revenue model cambia da project-based a consulenza ricorrente

**Il Dolore:**
- Progetti lunghi = cash flow lento
- Cliente insoddisfatto se non esattamente quello che vuole
- Hard to differentiate: tutti fanno custom dev
- Scaling è limitato (una persona = una progetto)

**Come scopre bmad_aste:**
Network, progetto open source. Vede il repository, capisce il pattern, contatta la community.

**L'aha moment:**
"Se uso bmad_aste, posso fare il 70% del lavoro in configurazione (veloce) e il 30% in consulenza sulla UX e il business (alto margine). Lancio 3-4 progetti all'anno invece di 1-2. Margini migliori."

**User Journey:**
1. **Scoperta:** Repository open source, community, documentazione
2. **Learning:** Comprende come funziona il motore, test su caso di uso proprio
3. **First Client:** Lancia primo cliente con configurazione rapida
4. **Positioning:** Si posiziona come "consulente bmad_aste specialist"
5. **Scale:** Acquista più clienti, affinare metodologia
6. **Recurring Revenue:** Manutenzione configurazioni, upgrade, training

**Value per lui:**
- Velocità: 4-8 settimane invece di 6-12 mesi
- Margini: Consulenza + implementazione (alto valore, basso costo di delivery)
- Differentiation: Specialista di motore universale
- Scaling: Può prendere più clienti, leverage il motore
- Recurring: Clienti rimangono per evoluzione/manutenzione

---

### Secondary Users

#### L'Utente Finale dell'Asta
Non direttamente target del brief, ma importante per contexto: partecipanti all'asta (fantacalciatori, compratori online, ecc.). Loro vivono l'esperienza che il sistema crea, ma non scelgono la piattaforma - l'organizzatore sì.

---

### User Journey Consolidated

**La journée dell'ecosistema:**

1. **Per Marco (Creator Legacy):** Legacy → Modern
   - Scoperta → Mappatura regole → Migrazione → Launch preservato → Community scale

2. **Per Adelmo (Imprenditore Urgente):** Innovation + Urgency
   - Visione meccanica → Configurazione bmad_aste → Launch pre-season → Scale

3. **Per Il Consulente:** Business model shift
   - Scoperta open source → Learning → First client quick launch → Positioning specialist → Scale portfolio → Recurring revenue

---

## Success Metrics

### User Success Metrics

#### Per Adelmo (L'Imprenditore Creator Urgente)

**Metrica 1: Launch Deadline Rispettato**
- **Obiettivo:** Lanciare la piattaforma online PRIMA di agosto 2026
- **Misura:** Data di go-live vs data target (agosto 2026)
- **Successo:** Go-live entro fine luglio 2026
- **Criticità:** Questo è il vincolo primario - miss di 2-3 settimane = perdita della stagione

**Metrica 2: Partecipanti Prima Edizione**
- **Obiettivo:** Almeno 10 partecipanti nella prima edizione
- **Misura:** Numero di utenti attivi registrati e partecipanti alla prima asta
- **Successo:** 10+ partecipanti
- **Insight:** 10 è "ottimo", quindi tutto oltre è bonus. Questo include comunità storica + nuovi utenti online

**Metrica 3: Engagement Durante Aste**
- **Obiettivo:** Alta percentuale di partecipanti attivi durante sessioni di asta
- **Misura:** % di partecipanti che effettuano almeno 1 azione (offerta, rilancio, visualizzazione) durante sessione
- **Successo:** ≥80% di active participation rate per sessione
- **Insight:** Indica che la nuova meccanica probabilistica + grace period funziona e mantiene l'eccitazione

**Metrica 4: Retention Sessionale**
- **Obiettivo:** Comunità storica rimane fedele attraverso sessioni multiple
- **Misura:** % di partecipanti che tornano dalla sessione N a sessione N+1
- **Successo:** ≥90% retention tra sessioni consecutive
- **Insight:** Dimostra che il sistema preserva la fedeltà della comunità storica anche online

---

#### Per Marco (Il Creator Liberato)

**Metrica 1: Migrazione Completata**
- **Obiettivo:** Comunità storica completamente migrata da Lotus Notes a bmad_aste
- **Misura:** Numero di utenti storici attivi su nuova piattaforma vs numero storici
- **Successo:** 100% della comunità storica (10 persone) migrata e attiva
- **Insight:** Legacy system completamente dismesso, nessuno rimasto su Lotus Notes

**Metrica 2: Esperienza Preservata**
- **Obiettivo:** La meccanica unica del sistema di Marco è fedele online
- **Misura:** Nessun "blocco" dovuto a regole mal configurate; zero bug critici nella logica di asta grace period + probabilistica
- **Successo:** Zero crash dovuti a logica di assegnazione nei primi 30 giorni
- **Insight:** La separazione infrastruttura-regole ha funzionato perfettamente

---

#### Per Il Consulente

**Metrica 1: Configurazione in Timeline**
- **Obiettivo:** Configurare un nuovo tipo di asta in ≤4 giorni di work
- **Misura:** Tempo di work dalla mappatura requisiti a go-live (non tempo calendario, ma ore di lavoro)
- **Successo:** Configurazione completata in ≤4 giorni di lavoro
- **Insight:** Baseline di velocità del motore - prova che il modello consulenziale è scalabile

**Metrica 2: Clienti Acquistati**
- **Obiettivo:** Crescita coerente di clienti che usano bmad_aste tramite consulente
- **Misura:** Numero di nuovi clienti onboarded al mese
- **Successo:** 1+ cliente nuovo al mese entro 6 mesi
- **Insight:** Business model di consulenza ricorrente è viable

---

### Business Objectives

#### Obbiettivo 1: Proof-of-Concept Vincente
Dimostrare che bmad_aste funziona come "motore universale" con il caso di uso di Adelmo (fantacalcio con meccanica probabilistica + grace period).

**Target:** Launch in produzione con 10+ utenti, funzionamento senza bug critici, retention ≥90%

**Timeline:** Agosto 2026

**Impatto:** Caso di studio perfetto per acquisire: altri creator, altri imprenditori, consulenti

---

#### Obbiettivo 2: Validare il Modello di Business
Provare che il modello "open source + consulenza ricorrente" crea valore per gli implementer.

**Target:** Almeno 1 consulente strutturi attorno a bmad_aste un modello di business da 4-8 settimane di consulting per cliente

**Timeline:** Entro fine 2026

**Impatto:** Dimostrazione che il "leverage effect" del motore funziona economicamente

---

#### Obbiettivo 3: Validare Network Effects
Mostrare che una configurazione (fantacalcio) facilita l'adozione di altre configurazioni (eBay-style, marketplace, ecc.).

**Target:** Almeno 2 diversi tipi di aste configurati su bmad_aste (fantacalcio primario + 1 altro)

**Timeline:** Entro fine 2026

**Impatto:** Prova che il motore è veramente universale, non un one-trick pony

---

### Key Performance Indicators (KPI)

| KPI | Target | Timeline | Owner | Misura |
|-----|--------|----------|-------|--------|
| **Launch Deadline** | Go-live luglio 2026 | Agosto 2026 | Adelmo | Data go-live vs target |
| **First Edition Participants** | 10+ utenti | Prima sessione agosto 2026 | Adelmo | # registrati + attivi |
| **Active Participation Rate** | ≥80% per sessione | Ongoing da agosto | Adelmo | % che fa almeno 1 azione |
| **Session Retention** | ≥90% tra sessioni | Ongoing da agosto | Adelmo | % utenti che tornano |
| **Legacy Migration Complete** | 100% comunità storica | Go-live | Adelmo + Marco | # utenti storici attivi |
| **Rule Logic Fidelity** | Zero bug critici | Primi 30 giorni | Adelmo | Zero crash logica assegnazione |
| **Configuration Speed** | ≤4 giorni di work | Repeatable | Consulente | Giorni di lavoro per setup |
| **New Clients Monthly** | 1+ cliente/mese | Entro 6 mesi | Consulente | # nuovi clienti onboarded |
| **Auction Type Diversity** | 2+ tipi di aste | Entro fine 2026 | Adelmo | # configurazioni diverse live |
| **Organic Growth** | Crescita naturale | Ongoing | Adelmo | % crescita partecipanti vs baseline |

---

## MVP Scope

### Core Features (MVP Must-Have)

#### 1. Partecipanti & Offerte Management
- **Registrazione partecipanti:** Aggiunta/rimozione partecipanti per asta
- **Sistema di offerte:** Partecipanti possono sottomettere offerte durante asta
- **Tracking offerte:** Sistema traccia tutte le offerte con timestamp
- **Assegnazione:** Logica di assegnazione eseguita automaticamente

#### 2. Regole di Asta Personalizzabili (Non obbligatorie)
- **Grace Period configurabile:** Possibilità di settare una finestra di tempo senza rilanci prima di assegnare (es: "ultimi 2 minuti no-relanch")
- **Assegnazione probabilistica configurabile:** Probabilità crescente verso chiusura della finestra (es: +1% probabilità ogni 10 secondi) - OPZIONALE
- **Combinazione grace + probabilistica:** Possibilità di usare entrambe o solo una
- **Configurazione manuale:** Via file di configurazione, niente UI (per MVP)

#### 3. Comunicazione Real-Time
- **Notifiche offerte:** Tutti i partecipanti vedono offerte degli altri in tempo reale
- **Notifiche rilanci:** Alert quando un calciatore è rilanciato
- **Notifiche assegnazione:** Notifica automatica quando calciatore è assegnato
- **WebSocket/Push:** Real-time updates (non polling)

#### 4. Dashboard Player (Partecipante)
- **Visualizzazione calciatori disponibili:** Lista calciatori liberi vs già assegnati
- **Cronologia offerte:** Le mie offerte, offerte degli altri, stato
- **Crediti rimanenti:** Visualizzazione budget residuo
- **Countdown asta:** Timer che mostra quanto manca alla fine della finestra di assegnazione
- **Azione rapida offerta:** Form semplice per fare un'offerta

#### 5. Single Asta per Volta
- **Una sessione di asta:** Sistema gestisce UNA asta alla volta (non multiple simultanee)
- **Inizio/fine manuale:** Admin avvia e termina asta (via CLI o manuale)
- **Durata flessibile:** Asta dura finché non sono tutti i calciatori assegnati o tempo massimo raggiunto

---

### Out of Scope for MVP

#### Infrastructure
- ❌ **Multiple aste simultanee:** Una sola asta live per volta
- ❌ **Scalabilità a migliaia di utenti:** Ottimizzato per decine di partecipanti, non migliaia
- ❌ **Database replicato/HA:** Simple database è sufficiente per MVP

#### Payments & Transactions
- ❌ **Integrazione pagamenti reali:** Niente payment gateway (Stripe, PayPal, ecc.)
- ❌ **Transazioni finanziarie:** Crediti sono virtuali per MVP (possono diventare reali in futuro)
- ❌ **Audit trail finanziario:** Tracking base dei crediti, non compliance-grade

#### Admin & Management
- ❌ **Admin panel UI:** Niente interfaccia admin, solo CLI/config files
- ❌ **User management:** Niente ruoli, niente permessi granulari (un admin = Adelmo)
- ❌ **Analytics dashboard:** Solo metriche base (# offerte, # assegnazioni)
- ❌ **Reportistica:** Niente export, niente compliance reports

#### Client Experience
- ❌ **Mobile app nativa:** Solo web (responsive ok, ma non app iOS/Android)
- ❌ **Offline support:** Applicazione richiede connessione real-time
- ❌ **Email notifications:** Solo notifiche in-app (no email)
- ❌ **Customizzazione UI per asta:** Tema unico per MVP

#### Future Extensibility
- ❌ **Marketplace multi-seller:** Single organizer per asta
- ❌ **Tipi di asta diversi:** Solo fantacalcio per MVP (eBay-style, vendita di auto online, ecc. → future)
- ❌ **Configurazione via UI:** Config file text-based only
- ❌ **API pubblica:** Solo per internal use

---

### MVP Success Criteria

**L'MVP è un successo se:**

1. ✅ **Launch Deadline Rispettato:** Go-live entro luglio 2026 (almeno 2 settimane prima stagione fantacalcio)
2. ✅ **10+ Partecipanti Attivi:** Almeno 10 persone registrate e attive nella prima asta
3. ✅ **Zero Crash Critici:** Nessun bug nella logica di grace period + probabilistica nei primi 30 giorni
4. ✅ **≥80% Active Participation:** Almeno 80% dei partecipanti fanno almeno 1 azione durante sessione di asta
5. ✅ **Real-Time Funzionante:** Offerte si propagano con latenza <2 secondi a tutti i partecipanti
6. ✅ **≥90% Retention:** 90%+ dei partecipanti dalla sessione 1 ritornano per sessione 2
7. ✅ **Configurazione in 4 giorni:** Tempo totale di setup e prima asta < 4 giorni di lavoro

**Decisione di scaling:**
- Se tutti i 7 criteri sopra sono Met → Procediamo a fase 2 (multiple aste, altre configurazioni)
- Se anche uno fallisce → Debug + iterate su MVP prima di scalare

---

### Future Vision (Post-MVP)

#### Phase 2: Expand Auction Types (Mesi 6-9 post-launch)
- ✨ **Multiple aste simultanee:** Parallelizzare aste diverse
- ✨ **eBay-style auction engine:** Configurazione per asta all'inglese (incremento prezzo)
- ✨ **Vendita di auto online/Marketplace aste:** Configurazione per modelli di vendita online
- ✨ **UI configurazione:** Dashboard per mappare nuove tipologie senza file manuali

#### Phase 2b: Admin Capabilities (Mesi 6-9)
- ✨ **Admin panel:** UI per gestire aste, partecipanti, configurazioni
- ✨ **Role-based access:** Admin, organizer, participant roles
- ✨ **Analytics dashboard:** Report su engagement, revenue, retention
- ✨ **Rollback configurazioni:** Versioning della regole di asta

#### Phase 3: Payment & Business (Mesi 9-12)
- 💳 **Integrazione pagamenti reali:** Stripe/PayPal per crediti reali
- 💳 **Revenue sharing:** Commissione su aste con soldi veri
- 💳 **Audit & compliance:** PCI-DSS, KYC, AML compliance
- 💳 **Withdrawal:** Partecipanti possono estrarre crediti

#### Phase 4: Scale & Platform (Mesi 12+)
- 📱 **Mobile app nativa:** iOS/Android con push notifications
- 📱 **Offline support:** Cache locale, sync quando online
- 🌐 **Multi-organizer platform:** Tanti organizzatori lanciavano aste diverse
- 🌐 **Marketplace di configurazioni:** Consulenti pubblicano configurazioni riusabili
- 🌐 **Community:** Forum, guides, showcase di aste creative

---

### MVP Roadmap Timeline

| Phase | Obiettivo | Timeline | Key Deliverable |
|-------|-----------|----------|-----------------|
| **MVP** | Launch asta fantacalcio | Luglio 2026 | Platform operativa con 10+ utenti |
| **Phase 2** | Multi-auction + admin | Ott 2026 | 2+ tipi di aste live, UI configurazione |
| **Phase 2b** | Admin panel completo | Ott 2026 | Dashboard admin, analytics, roles |
| **Phase 3** | Payments reali | Gen 2027 | Stripe integration, real transactions |
| **Phase 4** | Platform scale | Mag 2027 | Mobile app, multi-organizer, marketplace |

---

### Strategic Alignment

Questi KPI rispondono direttamente agli obiettivi di bmad_aste:

1. **Universalità della Configurazione** ← validata da "2+ tipi di aste" + "configurazione in 4 giorni"
2. **Velocità di Deployment** ← validata da "launch deadline" + "configuration speed"
3. **Preservazione dell'Esperienza** ← validata da "rule logic fidelity" + "session retention ≥90%"
4. **Network Effects & Open Source** ← validata da "organic growth" + "new clients monthly"
5. **Legacy Modernization** ← validata da "legacy migration complete" + "active participation rate"
