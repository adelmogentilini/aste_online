---
stepsCompleted: ["step-01-init", "step-02-discovery", "step-02b-vision", "step-02c-executive-summary"]
productVision:
  vision: "Primo motore universale di aste che separa infrastruttura da regole"
  differentiator: "Mentre competitor risolvono UN tipo di asta, noi creiamo UN sistema che DIVENTA qualsiasi tipo di asta tramite configurazione"
  momentOfDelight: "Realizzare che le regole sono completamente flessibili per adattarsi al loro sistema, mantenendo l'esperienza che amano"
  valueProposition: ["Preserva comunità storica", "Guadagna modernità", "Flessibilità per innovare"]
inputDocuments: ["_bmad-output/planning-artifacts/product-brief-bmad_aste-2026-02-25.md", "_bmad-output/brainstorming/brainstorming-session-2026-02-24.md"]
documentCounts:
  briefs: 1
  research: 0
  brainstorming: 1
  projectDocs: 0
  projectContext: 0
classification:
  projectType: "Web Application SaaS"
  domain: "Fantasy Sports / E-commerce Marketplace"
  complexity: "Medium-High"
  projectContext: "Greenfield"
  primaryUseCase: "Fantacalcio con meccanica probabilistica + grace period"
  mvpInclude: ["Grace period", "Probabilistica", "Real-time communication", "Dashboard player"]
  keyDesignPrinciple: "Grace period è tuning parameter dell'organizzatore, non del sistema"
workflowType: 'prd'
date: 2026-02-25
author: Adelmo
---

# Product Requirements Document (PRD) - bmad_aste

**Author:** Adelmo
**Date:** 2026-02-25
**Status:** In Development - Step 3 of 13

---

## Executive Summary

bmad_aste è un motore universale di aste configurabile che separa completamente l'infrastruttura (partecipanti, offerte, timing, comunicazioni) dalle regole di business (tipologia asta, assegnazione, finestre di mercato, visibilità dati).

Il primo case study è un'asta di fantacalcio online moderna (proof-of-concept del motore universale) con mechanic evoluta: grace period (finestra senza rilanci prima di assegnare) combinato con assegnazione probabilistica (probabilità crescente verso chiusura).

**Target Users Primari:**
- Organizzatori di aste legacy che vogliono modernizzare senza perdere comunità storica
- Imprenditori che lanciano nuove piattaforme di aste (fantacalcio, marketplace, vendita di auto online)
- Consulenti che implementano aste configurabili per clienti diversi

**Value Proposition:**
Preserva l'esperienza unica della comunità storica (regole familiari, meccanica nota) mentre fornisce modernità (real-time notifications, dashboard responsive, infrastruttura cloud-ready) e flessibilità per innovare (grace period e probabilistica configurabili).

---

### What Makes This Special

**Il Differentiatore Fondamentale:**
Mentre ogni competitor risolve UN tipo di asta perfettamente per il LORO contesto specifico (eBay per eBay-style, piattaforme fantacalcio per fantacalcio, venditore di auto online per rental), bmad_aste risolve il problema di creare UN motore universale che DIVENTA qualsiasi tipo di asta tramite semplice configurazione.

**Il Core Insight:**
La struttura di OGNI sistema di aste è identica (partecipanti, offerte, timing, assegnazione, comunicazioni). Cambiano solo i PARAMETRI e le REGOLE. Quando questa semplicità architetturale viene compresa, il problema non è "come costruire il miglior fantacalcio", ma "come costruire il motore che supporta fantacalcio, eBay-style, vendita di auto online, e qualsiasi altro tipo di asta".

**Il Momento di Delight:**
Quando organizzatori e imprenditori realizzano che le regole di assegnazione, apertura di asta, finestre di mercato sono **completamente flessibili** per adattarsi al LORO sistema familiare, mantenendo l'esperienza che amano, ma con tecnologia moderna e performance online.

**Grace Period Come Design Pattern:**
Il grace period (finestra senza rilanci) non è una "safety feature" del sistema, ma un **tuning parameter** che l'organizzatore configura in base ai vincoli di latenza della propria piattaforma. A 0 = gestite race condition a livello DB. A 2 minuti = garantite no-relanch prima di assegnare. Questo trasferisce responsabilità all'organizzatore ed elimina politiche universali rigide.

---

## Project Classification

| Aspetto | Valore |
|---------|--------|
| **Project Type** | Web Application SaaS |
| **Domain** | Fantasy Sports / E-commerce Marketplace |
| **Complexity Level** | Medium-High (configurability engine + real-time + timing logic) |
| **Project Context** | Greenfield (nuovo prodotto da zero) |
| **Primary Use Case** | Fantacalcio online con grace period + probabilistica (proof-of-concept del motore universale) |
| **Target Timeline** | MVP launch luglio 2026 |
| **Key Design Principle** | Grace period è tuning parameter dell'organizzatore, non del sistema |

---
