# Architettura di dettaglio

![](https://github.com/antoniogia/progetto/blob/master/architettura%201.PNG)


![](https://github.com/antoniogia/progetto/blob/master/architettura%202.PNG)

Architettura relativa alla memorizzazione dei dati:

*	 Il tinydb è un archivio persistente locale per l’applicazione, i dati memorizzati saranno disponibili ogni volta che l’applicazione viene avviata, è utilizzata per memorizzare il testo della chat. 

*	 Il tinywebdb archivio persistente è un altro componente non visibile che comunica con un servizio web per memorizzare e recuperare informazioni, viene utilizzato per memorizzare il testo inviato e renderlo disponibile agli altri utenti della chat.


![](https://github.com/antoniogia/progetto/blob/master/DOCUMENTI_PIANIFICAZIONE/chatAppInventorBlockDiagram.png)
