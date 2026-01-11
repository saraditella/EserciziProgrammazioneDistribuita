Cognome e nome: Di Tella Sara

Breve descrizione riassuntiva delle modifiche: 
-Persistenza: Sostituzione di LocalDate con due campi int (mese e anno) per compatibilità JPA/Derby;
-Messaging JMS: Implementazione ascolto attivo del client mediante ciclo infinito mancante;
-Web Service: Esclusione dei metodi CRUD dall'interfaccia pubblica tramite @WebMethod(exclude = true), esponendo solo la logica di business necessaria;
Client: Aggiunta di output formattati, gestione dei valori null.

------------------------------
PROGETTO: SARADITELLA_BiciBean

FILE: Bici.java
Linea 10: Rimossa l'annotazione NamedQueries tenendo solo @NamedQuery poiché non necessitavo di nessun'altro statement

Linea 21: Sostituito il tipo LocalDate del campo annoDiProduzione con due variabili di tipo int rappresentanti meseProduzione e annoProduzione per la compatibilità con il provider di persistenza e con l'ambiente di esecuzione

Linea 33: Rimosso dal costruttore il parametro 'eta', che viene inizializzato attraverso il metodo calcolaEtaBici()

Linea 101: Aggiunto metodo per ottenere la data formattata come stringa

Linea 106: Rimosso dal costruttore il parametro 'eta', che viene inizializzato attraverso il metodo calcolaEtaBici()



FILE: BiciEJB.java
Linea 12: Aggiunto l'attributo serviceName per specificare esplicitamente il nome del servizio WSDL generato

Linea 20: Aggiunta annotazione @WebMethod(exclude = true)su metodi CRUD e ricerca interna per nasconderli dall'interfaccia pubblica del servizio web, poiché il client necessitava solo della logica di business esposta dal metodo trovaBicicletta();

Linea 56: Aggiunto parametro operationName per mappare correttamente l'operazione nel contratto WSDL

Linea 58: Implementata la logica per recuperare la bicicletta (accennato come commento nella bozza cartacea)



FILE: BiciMDB.java
Linea 27: Modificata la logica della condizione per intercettare correttamente la transizione di stato da 'in vendita' a 'venduta' 

Linea 32: Introdotto il Logger di sistema (accennati nella bozza cartacea) per la gestione dei messaggi JMS



FILE: DatabasePopulator.java
Linea 11: Aggiunti i parametri 'className' e 'properties' (con attributo create=true) per assicurare la corretta creazione e connessione al database Derby all'interno dell'ambiente NetBeans/GlassFish locale

------------------------------
PROGETTO: SARADITELLA_BiciStdClient

FILE: biciStdClient.java
Linea 16: Aggiunta di output testuali per migliorare l'esperienza utente e la leggibilità dei risultati

------------------------------
PROGETTO: SARADITELLA_BiciJMSClient
FILE: biciJMSClient.java
Linea 21: Aggiunta di istruzioni testuali per guidare l'utente nell'inserimento dei parametri necessari all'aggiornamento

Linea 25: Inserita chiamata a nextLine()

------------------------------
PROGETTO: SARADITELLA_BiciJMSClient2
FILE: biciJMSClient2.java
Linea 20: Sostituito il tipo generico Destination con il tipo Topic per consentire la creazione di un Durable Consumer

Linea 27: Inserito ciclo infinito per mantenere il client in ascolto dei messaggi

Linea 31: Inserito all'interno del metodo getBody() il parametro "MessageWrapper.class"

------------------------------
PROGETTO: SARADITELLA_BiciWebClient
FILE: biciWebClient.java
Linea 12: Esplicitata la stampa su console e gestita la possibilità che l'oggetto sia null
