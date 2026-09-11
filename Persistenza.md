### Persistenza (GSON)

La persistenza è stata gestita tramite file JSON.

Questa soluzione è stata preferita rispetto all'utilizzo di un database relazionale perché, in questo caso, era necessario salvare lo stato di una singola partita relativa a un singolo personaggio. Un database avrebbe quindi introdotto complessità aggiuntiva senza un reale beneficio.

L'uso di un database sarebbe stato invece giustificato nel caso in cui il gioco dovesse gestire più personaggi diversi, con nomi, caratteristiche e stati distinti da salvare contemporaneamente.


###Persistenza di una classe astratta

Per risolvere il problema che la libreria Gson ha con la serializzazione/deserializzazione di classi astratte, è stato importato nel progetto il file RuntimeTypeAdapterFactory.java.
Questa classe in fase di serializzazione permette di dare un etichetta (Typefiedl) ad ogni oggetto concreto che estende l'oggetto astratto. 
Questo permette in fase di deserializzazione di determinare quale classe concreta istanziare, evitando l'errore che si otterrebbe provando a istanziare direttamente la classe astratta.
Le etichette date respettivamente ad ogni classe concreta vengono registrate tramite il metodo "registerSubtype(...)", invocato nel metodo"crete()" della classe GsonFactory.Questo metodo restituisce un istanza Gson configurata per gestire questo problema. 
E' quindi fondamentale che si usi l'istanza Gson data dal metodo "create" e non un semplice "new Gson()" sennò si andrebbe a perdere la configurazione.



GameState

La classe GameState incapsula le informazioni della partita necessarie a poterla ricostruire. Attualmente le informazioni salvate sono hero e la lista di exam.

StateOfGameSaver

Si occupa della serializzazione dello stato di gioco in formato JSON.

StateOfGameLoader

Si occupa della deserializzazione del file JSON e della conseguente ricostruzione dello stato di gioco.

GraphicEngine coordina queste operazioni: all'avvio verifica la presenza di un salvataggio esistente e, se disponibile, carica lo stato precedente; in caso contrario, utilizza gli oggetti iniziali forniti al costruttore. Quando viene richiesto un salvataggio, raccoglie lo stato corrente in un GameState e lo affida al componente responsabile della persistenza.

Il modificatore transient

`private transient Exam exam;`

Durante la serializzazione è inoltre necessario gestire il riferimento circolare tra Exam e EnemyProfessor. Per evitare una ricorsione infinita durante la conversione in JSON, il riferimento all'esame contenuto in Applicant è marcato come transient — così Gson lo ignora sia in scrittura che in lettura — e viene poi ricostruito da GraphicEngine dopo il caricamento dello stato.