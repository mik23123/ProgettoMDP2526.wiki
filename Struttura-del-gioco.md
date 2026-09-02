# Architettura del progetto

### Questa pagina descrive le scelte architetturali e principali del progetto, contiene anche spiegazioni sulle decisioni strutturali del progetto.

## MVC 

Il progetto segue una struttura che segue il modello MVC.

* Model: package **"personaggio"** e **"StudioEsami"**, contengono le caratteristiche principali del gioco tra cui statistiche del personaggio, esami e quiz.
* View: i file .fxml contenuti in resources che definiscono il layout delle schermate.
* Controller: package gui.Controller, sono delle classi che fanno da ponte tra parte logica e grafica.

Il motore che orchestra tutto è la classe **GraphicEngine**.Qeusta classe permette di far comunicare la parte grafica con la parte operativa, grazie a dei metodi che gestiscono la parte di basso livello. 

Le classi e le interfacce sono state progettate cercando di rispettare i principi SOLID, prestando particolare attenzione alla separazione delle responsabilità.

##  Polimorfismo

Il progetto usa deliberatamente poche interfacce e classi astratte, ma con uno scopo concreto. Evitando astrazione di concetti non utili al progetto.

### Astrazione di Character

Charachter rappresenta l'astrazione comune dei personaggi presenti nel gioco e permette di definire le caratteristiche condivise tra i diversi personaggi.

I comportamenti che non sono necessariamente comuni a tutti i personaggi sono stati separati tramite interfacce specifiche, come SocializeAble e SleepAble. In questo modo ogni personaggio può implementare solamente le capacità che gli appartengono, evitando di imporre comportamenti non necessari.

Il protagonista del gioco è rappresentato dalla classe Hero, che estende Charachter. Sebbene Charachter rappresenti un'astrazione generale utile per i personaggi, GraphicEngine mantiene direttamente un riferimento a Hero, poiché nel gioco è presente un unico protagonista. Eventuali altri personaggi possono continuare a essere rappresentati tramite Charachter senza essere trattati come protagonisti.


### Engine

Engine definisce il contratto delle funzionalità che il motore del gioco deve offrire, mentre GraphicEngine ne rappresenta l'implementazione concreta.

In particolare, GraphicEngine gestisce il protagonista (Hero), gli esami e le operazioni necessarie ai controller per interagire con la logica del gioco. I controller non accedono direttamente alle classi del modello per eseguire queste operazioni, ma utilizzano i metodi esposti dall'Engine.

Questa separazione permette di mantenere i controller concentrati sulla gestione dell'interfaccia grafica e di centralizzare nella GraphicEngine la comunicazione tra la parte grafica e la logica del gioco. 

**JustPressedStateManager**: Per gestire le cose che non possono essere azionate più di una volta. E' servito molto per la gestione della perdita della vita del personaggio, ogni volta che si vuole studiare/fare l'esame con stress alto, il personaggio perde vita. Per non far perdere vita al personaggio ogni volta che si preme "studia"/"esame" si segna l'azione come "gia premuta".


### FxController

Implementata da tutti i controller (MenuController, QuizController, SubjectController, ecc.). Definisce un contratto comune:
```

void setEngine(Engine engine);
void setSceneManager(SceneManager sceneManager);
void updateState();
```
Questo è ciò che permette a _SceneManager.loadScene() _ di essere generico: non ha bisogno di sapere quale controller specifico sta caricando, gli basta sapere che implementa FxController. È un esempio diretto del principio di sostituzione di Liskov: qualunque FxController può essere trattato allo stesso modo dal codice che lo usa.

### ExamEvaluator

Interfaccia usata per far valutare gli esami, EnemyProfessor la implementa. In futuro quando il progetto si espanderà ci potranno essere altri  personaggi secondari che valuteranno gli esami del personaggio.

### Classe astratta Applicant
```
Applicant (astratta)`
├── StudyQuiz      → quiz di preparazione, nessun professore coinvolto`
└── EnemyProfessor → esame vero e proprio, gestito da un professore`
```
Applicant è una classe astratta pensata come un gestore di quiz.

_StudyQuiz e EnemyProfessor _ hanno in comune quasi tutta la logica operativa quindi si è pensato sia giusto usare una classe astratta per non avere codice duplicato inutile.

Applicant contiene tutta la logica comune: gestione delle domande (quests), avanzamento (nextQuest), verifica della risposta (checkAnswer), punteggio (quizScore). Le sottoclassi aggiungono solo ciò che è specifico.

EnemyProfessor, infatti contiene metodi come approvaExam e setVote metodi implementati dall'interfaccia ExamEvaluator.

### Perché non un metodo isPassed() polimorfico in Applicant ? 

Inizialmente si era considerato di spostare approveExam() in Applicant come metodo polimorfico. È stata una scelta deliberata non farlo: "approvare un esame" è concettualmente un'azione che solo un professore può compiere — forzarla anche su StudyQuiz (con un valore fittizio o un'eccezione) avrebbe violato il principio di sostituzione di Liskov, perché StudyQuiz non può onestamente rispettare quel contratto. Il codice chiamante (GraphicEngine.isExamPassed()) usa invece un controllo esplicito con instanceof:

```java
public boolean isExamPassed() {
    if (currentQuiz instanceof EnemyProfessor prof) {
        return prof.approveExam();
    }
    return false;
}
```
Questa soluzione introduce un controllo sul tipo concreto tramite instanceof, scelto intenzionalmente perché approveExam() è una responsabilità esclusiva di EnemyProfessor.

## Riferimento bidirezionale Exam ↔ EnemyProfessor

Exam conosce il proprio EnemyProfessor (per sapere chi lo esaminerà), e EnemyProfessor conosce il proprio Exam (per poter chiamare setTrueExamPassed() quando l'esame viene superato). Questo crea un riferimento circolare.

**Il problema**: la serializzazione JSON (usata per il salvataggio) non gestisce i cicli — un tentativo naive di serializzare questa struttura genera una stringa che si ripete all'infinito (exam.professor.exam.professor...), causando un crash al salvataggio/caricamento.

La soluzione adottata: il campo exam in Applicant/EnemyProfessor è marcato transient, così Gson lo ignora durante la serializzazione. Come conseguenza, il collegamento va ricostruito manualmente ogni volta che gli oggetti vengono creati sia per una nuova partita che dopo un caricamento da salvataggio. Questo avviene in un unico punto, nel costruttore di GraphicEngine.

## Gestione Statistiche personaggio

Per gestire le statistiche del personaggio è stata creata una classe State che rappresentano gli stati del personaggio. Il personaggio ha tre stati: stress,vita e energia… State permette di decremetare e incrementare queste stamine con dei controlli che non facciano sforare l’incremento e il decremento. 





