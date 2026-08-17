# Wiki di UniversityGame

USimulatore di vita universitaria sviluppato in JavaFX. Il giocatore gestisce le statistiche di un personaggio (vita, energia, stress) mentre studia e sostiene esami tramite quiz a risposta vero/falso, cercando di superarli tutti prima che la vita del personaggio arrivi a zero.
```
Main
  → avvia SceneManager

SceneManager
  → carica le scene FXML
  → inietta GraphicEngine e se stesso in ogni Controller

Controller (gui.Controller)
  → traduce le azioni dell'utente in chiamate a GraphicEngine
  → aggiorna la View in base al risultato

GraphicEngine
  → unico punto di accesso alla logica di gioco
  → coordina Personaggio, StudioEesami, Persistency
```
## Come eseguire il progetto

Istruzioni rapide per l'avvio nel README del repository. In breve:
```
bash
git clone https://github.com/mik23123/ProgettoMDP2526.git
cd ProgettoMDP2526
gradle run
```

## Autore

Michele — Corso di Laurea in Informatica, Università di Camerino
