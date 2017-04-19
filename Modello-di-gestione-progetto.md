* Per questo progetto abbiamo usato un modello di gestione linerare (le fasi avvengono una dopo l'altra e la fase precednte deve essere completata prima di iniziare la seguente)
* Ogni fase e' solitamente composta da piu' sotto-fasi
* generalmente ogni fase/sotto-fase genera uno o piu' documenti come risultato

## Convenzioni
* Le fasi sono numerate (N.), le sotto-fasi sono numerate e contengono la numerazione della fase genitore (N.m.)
* Ogni fase e' identificata da un titolo a finaco del titolo il simbolo "-->" indica che genera uno o + documenti 
* A destra del simbolo "-->" e' la lista dei documenti che generara con il simbolo "+" tra i vari documenti

## FASI

1. ANALISI ESIGENZE --> P.I.D. + OFFERTA CLIENTE + verifica MILE STONE

1.1. compilazione esigenze cliente --> SPECIFICHE ESTERNE --> Obiettivo per chi realizza

1.2. Brain Storming --> Proposte di realizzazione (discussione su Pull Request)

1.3. Decisione di realizazione --> SPECIFICHE INTERNE

1.3.1 ARCHITETTURA di ALTO LIVELLO

1.4. Studio Fattibilita' --> stima tempi & costi per le varie proposte di realizzazione

1.4.1. WBS

1.4.2. PERT

1.4.3. RBS

1.4.4. GANTT --> MILE STONEs

1.4.5. Matrice delle Responsabilita'

2. PROGETTAZIONE di dettaglio --> Documeto di Progettazione Esecutiva + verifica MILE STONE

2.1. scomposizione in moduli elementari (Archittettura di dettaglio [funzioni e interfaccie tra moduli])

2.2. integrazione di sistema (intgrazione dei singoli moduli)

3. REALIZZAZIONE/IMPLEMENTAZIONE --> CODICE + verifica MILE STONE

4. COLLAUDO & TEST --> Documento risultato dei test + verifica MILE STONE

4.1. Piano di collaudo (elenco tests di verifica per ogni specifica esterna)

4.2. esecuzione test e documentazione risultati

5. Rilascio --> Istruzioni + verifica MILE STONE

5.1. Generazione Istruzioni di installazione 

5.2. Generazione Manuale Uso

5.2.1 Esempio di funzionamento

6. Manutenzione (non applicabile a questo progetto)