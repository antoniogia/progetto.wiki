* Per questo progetto abbiamo usato un modello di gestione linerare (le fasi avvengono una dopo l'altra e la fase precednte deve essere completata prima di iniziare la seguente)
* Ogni fase e' solitamente composta da piu' sotto-fasi
* generalmente ogni fase/sotto-fase genera uno o piu' documenti come risultato

## Convenzioni
* Le fasi sono numerate (N.), le sotto-fasi sono numerate e contengono la numerazione della fase genitore (N.m.)
* Ogni fase e' identificata da un titolo a finaco del titolo il simbolo "-->" indica che genera uno o + documenti 
* A destra del simbolo "-->" e' la lista dei documenti che generara con il simbolo "+" tra i vari documenti

## FASI

1.1. ANALISI  --> P.I.D. + OFFERTA CLIENTE + verifica MILE STONE

1.1.1. compilazione esigenze cliente --> SPECIFICHE ESTERNE --> Obiettivo per chi realizza

1.1.2. Analisi esigenze

1.1.3. Brain Storming --> Proposte di realizzazione (discussione su Pull Request)

1.1.4. Decisione di realizazione --> SPECIFICHE INTERNE

1.1.4.1 ARCHITETTURA di ALTO LIVELLO

1.1.5. Studio Fattibilita' --> stima tempi & costi per le varie proposte di realizzazione

1.1.5.1. WBS

1.1.5.2. PERT

1.1.5.3. RBS

1.1.5.4. GANTT --> MILE STONEs

1.1.5.5. Matrice delle Responsabilita'

1.2. PROGETTAZIONE di dettaglio --> Documento di Progettazione Esecutiva + verifica MILE STONE

1.2.1. scomposizione in moduli elementari (Archittettura di dettaglio [funzioni e interfaccie tra moduli])

1.2.2. integrazione di sistema (intgrazione dei singoli moduli)

1.3. REALIZZAZIONE/IMPLEMENTAZIONE --> CODICE + verifica MILE STONE
1.3.1 realizzazione (codice)

1.4. COLLAUDO & TEST --> Documento risultato dei test + verifica MILE STONE

1.4.1. Piano di collaudo (elenco tests di verifica per ogni specifica esterna)

1.4.2. esecuzione test e documentazione risultati

1.5. Rilascio --> Istruzioni + verifica MILE STONE

1.5.1. Generazione Istruzioni di installazione 

1.5.2. Generazione Manuale Uso

1.5.3 Esempio di funzionamento

1.6. Manutenzione (non applicabile a questo progetto)