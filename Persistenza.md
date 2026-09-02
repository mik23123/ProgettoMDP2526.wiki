# GSON
La persistebza è stata gestita con file json. 

La persistenza di questo gioco è stata gestita con un file json. 
Questa soluzione è stata preferita rispetto all'utilizzo di un database relazionale perchè in questo caso avevo bisogno di salvare solo una singola partita di un singolo personaggio. Il database quindi, avrebbe aggiunto complessità senza motivo. 


Il database poteva essere usato se si cominciava ad istanziare più personaggi diversi con diverse caratteristiche nomi e "stati". 



### GameState
La classe GameState incapsula le informazioni della partita per poi ricosruirla. Attualmente le informazioni sono `hero` e la lista degli `exam`.
### StateOgGameSaver

si occupa della serializzazione dello stato in formato Json 

### StateOfGamerLoader
si occupa della deserializzazione del file e della ricostruzione dello stato del gioco

`GraphicEngine`coordina queste operazioni: all'avvio verifica la presenza di un salvataggio e, se disponibile, carica lo stato precedente; in caso contrario utilizza gli oggetti iniziali forniti al costruttore. Quando viene richiesto un salvataggio, raccoglie lo stato corrente in un GameState e lo affida al componente responsabile della persistenza.

