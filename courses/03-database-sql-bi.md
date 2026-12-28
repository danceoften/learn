# 3. Basi di Dati (SQL & NoSQL), Data Mining & Business Intelligence

[← Torna al Catalogo](../README.md)

Percorsi dedicati alla progettazione di basi dati relazionali e NoSQL, al linguaggio SQL, al data mining e ai moduli specifici per **Microsoft SQL Server**, **MySQL / MariaDB**, **Oracle**, **SQLite** e **MongoDB**, oltre all'analisi dei dati per Business Analyst.

---

## Percorso 3.1 — Progettazione di Basi di Dati Relazionali & SQL (Programma di massima)

**Target:** Sviluppatori, analisti dati, diplomati/neolaureati e chi gestisce basi di dati.  
**Obiettivo:** Acquisire basi solide di modellazione relazionale e interrogazione SQL trasversali ai principali DBMS.

### Moduli comuni
1. **Progettazione Concettuale e Logica**
   - Modello Entità-Relazione (ER), chiavi primarie ed esterne, integrità referenziale
   - Normalizzazione (1NF, 2NF, 3NF) e denormalizzazione per performance
2. **Linguaggio SQL (DQL, DML, DDL, DCL)**
   - `SELECT`, filtri `WHERE`, ordinamento `ORDER BY`, raggruppamento `GROUP BY` e `HAVING`
   - `JOIN` (`INNER`, `LEFT`, `RIGHT`, `FULL`), `UNION` e sottoquery
   - `INSERT`, `UPDATE`, `DELETE`, `CREATE / ALTER / DROP TABLE`
   - Viste (`VIEW`), transazioni e cenni a indici e piani di esecuzione

---

## Moduli Specifici per DBMS

### Microsoft SQL Server (T-SQL avanzato)
**Ambiente:** SQL Server & SQL Server Management Studio (SSMS).
- Conversione tipi di dato, funzioni su date e stringhe, viste (`VIEW`)
- **Stored Procedure** con parametri di `INPUT` e `OUTPUT`, gestione errori (`TRY...CATCH`) e transazioni
- **User-Defined Functions (UDF)** scalari e table-valued
- **Trigger** `AFTER INSERT / UPDATE / DELETE` (tabelle virtuali `inserted` e `deleted`) e `INSTEAD OF` su viste complesse
- Cenni a **Cursori** e alternative set-based

### MySQL / MariaDB
- Architettura, storage engine (InnoDB), tipi di dato e vincoli
- Query avanzate, viste, stored procedure e trigger in sintassi MySQL/MariaDB
- Gestione utenti, backup/ripristino e integrazione in applicazioni web (es. stack PHP / WordPress)

### Oracle Database
- Differenze principali nello standard SQL Oracle, sequence e gestione date/testo
- Introduzione a **PL/SQL** (blocchi, procedure, funzioni, trigger)
- Importazione/esportazione dati e integrazione con sistemi aziendali ed enterprise

### SQLite
- Database relazionale embedded/serverless: quando sceglierlo e quali limiti considerare
- Creazione rapida di archivi locali, query SQL per analisi e prototipazione
- Integrazione in utility desktop, applicazioni mobile/embedded e script di automazione

### MongoDB (NoSQL a documenti)
- Quando scegliere un database NoSQL a documenti rispetto a un modello relazionale
- Struttura di **database, collection e documenti JSON/BSON** e modellazione dello schema (embedding vs referencing)
- Operazioni CRUD, filtri, **Aggregation Pipeline** e indici
- Utilizzo per data mining, archiviazione di dati semi-strutturati e integrazione con applicazioni .NET / Python

---

## Percorso 3.2 — Dati, API & Business Intelligence per Business Analyst

**Target:** Business Analyst, Functional Analyst, referenti di business.  
**Obiettivo:** Leggere, modellare e interrogare i dati aziendali per supportare decisioni, integrazioni e requisiti IT.

### Moduli
1. **Sistemi Informativi e Dati Aziendali**
   - ERP, CRM, sistemi gestionali e ruolo del Business Analyst tra business e IT
   - Dati strutturati, semi-strutturati (JSON, XML, CSV) e non strutturati
   - Database relazionali vs NoSQL (panoramica) e dizionario dei dati
2. **Integrazioni, API e Letture JSON**
   - Come funziona una richiesta HTTP/HTTPS e cos'è un'API REST
   - Leggere la documentazione OpenAPI/Swagger e interpretare payload JSON per ricavare requisiti
3. **Data Warehouse, Data Lake & Business Intelligence**
   - Qualità del dato (completezza, accuratezza, coerenza, unicità) e gestione dei `NULL`
   - Fondamenti di Data Warehousing, KPI e reportistica direzionale
   - Esercitazioni pratiche SQL su database relazionale (clienti, ordini, prodotti)
