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

### I pacchetti echanincInterfaceManager e GraphicmechanichManager

Per separare le responsabilità e quindi non violare il principio SRP dei principi SOLID,si è scelto di creare un interfaccia per ogni singola responsabilità, implementate da singole classi. Sono state create delle interfacce implementabili perchè ci si aspetta che in futuro ci siano altri modi di gestione, non solo quella grafica.


### Astrazione di Character

Charachter rappresenta l'astrazione comune dei personaggi presenti nel gioco e permette di definire le caratteristiche condivise tra i diversi personaggi.

I comportamenti che non sono necessariamente comuni a tutti i personaggi sono stati separati tramite interfacce specifiche, come SocializeAble e SleepAble. In questo modo ogni personaggio può implementare solamente le capacità che gli appartengono, evitando di imporre comportamenti non necessari.
Questo per non violare principi L e I dei principi solid.

Il protagonista del gioco è rappresentato dalla classe Hero, che estende Charachter. Sebbene Charachter rappresenti un'astrazione generale utile per i personaggi, GraphicEngine mantiene direttamente un riferimento a Hero, poiché nel gioco è presente un unico protagonista. Eventuali altri personaggi possono continuare a essere rappresentati tramite Charachter senza essere trattati come protagonisti.

### Applicant
Applicant è la classe astratta che rappresenta "chiunque sostenga un quiz" nel  gioco, sia che si tratti dello studio (il giocatore che ripassa da solo) sia dell'esame vero e proprio (il giocatore messo alla prova da un professore). Questa classe permette di non dipendere dagli oggetti concreti. 
Questa astrazione è molto utile per non violare vari principi solid, in particolare L'open closed principle. Nell'esempio sottostante verrà chiarito come è stata gestita questa astrazione:

```

 public Applicant currentQuizSelector(int indexOfExam, GameMode mode) {
       Applicant selectedApplicant = this.exams.get(indexOfExam).getApplicant(mode);
        if(selectedApplicant== null) throw new IllegalArgumentException();
        selectedApplicant.clearQuiz();
return selectedApplicant;

    }

```
questo selettore implementato in "QuizManager" permette di usare a pieno l'astrazione di Applicant, in pratica dando l'indice dell'esame e la modalità ritorna l'applicant chiesto. 
come funziona: nella classe Exam è stato implementato un metodo "getApplicant" che riesce a capire data la modalità che tipo di applicant restituire.
Come le distingue: nella classe exam è stata instanziata una Map di Enum, una mappa specifica che si utilizza quando le chiavi sono degli enumeratori.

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

### Risoluzione problemi di serializzazione/deserializzazione di oggetti astratti
Deserializzando dei tipi astratti, in particolare Applicant mi sono accorto che Gson, non riuscisse a risalire ai tipi concreto.
Per far capire meglio il contesto, in questo progetto vengono serializzati gli stati del personaggio e gli applicant che contengono lista di esami,domande eccetera... Quindi in fase di deserializzazione si dovrebbe riuscire a distinguere gli oggetti come  "professore" e "StudyQuiz". 

Per risolvere il problema ho copiato una classe scritta dagli sviluppatori di GSON:"RuntimeTypeAdapterFactory" che permette  di assegnare un TypeField per ogni tipo concreto che ci serve. Questi tipi devono poi essere specificati in una classe a parte, nel mio caso è "GsonFactory". In questa classe è presente un metodo "create" che ritorna un gson che deve essere utilizzato in fase di serializzazione/deserializzazione. 

## Gestione Statistiche personaggio

Per gestire le statistiche del personaggio è stata creata una classe State che rappresentano gli stati del personaggio. Il personaggio ha tre stati: stress,vita e energia… State permette di decremetare e incrementare queste stamine con dei controlli che non facciano sforare l’incremento e il decremento. 





