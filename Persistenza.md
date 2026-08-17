# GSON
La persistebza è stata gestita con file json. 

All'inizio del progetto si voleva provare a usare database relazionali per gestire la parte di persistenza, dopo alcune ricerche si è capito che usare un database per un progetto così è solo uno spreco. 

Il database poteva essere usato se si cominciava ad istanziare più personaggi diversi con diverse caratteristiche nomi e "stati". 

### GameState

Una classe che permette di incapsulare stato del personaggio e lo stato degli esami, per ora si è scelto di salvare solo questo, in futuro ci saranno sicuramente altre cose di cui tener conto. 

### StateOgGameSaver

Permette di salvare lo stato del gioco

### StateOfGamerLoader

Permette di caricare il salvataggio del gioco
