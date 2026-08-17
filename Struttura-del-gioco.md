# Architettura del progetto

## Questa pagina descrive le scelte architetturali e principali del progetto, contiene anche spiegazioni sulle decisioni strutturali del progetto.

### Panoramica Generale

Il progetto segue una struttura che segue il modello MVC.

* Model: package **"personaggio"** e **"StudioEsami"**, contengono le caratteristiche principali del gioco tra cui statistiche del personaggio, esami e quiz.
* View: i file .fxml contenuti in resources che definiscono il layout delle schermate.
* Controller: package gui.Controller, sono delle classi che fanno da ponte tra parte logica e grafica.

Il motore che orchestra tutto è la classe **GraphicEngine**. 
Implementa l'interfaccia engine e rappresenta il punto di accesso unico a tutta la logica di gioco per i controller._ Si è scelto di usare forzatamente GraphinEngine nei controller fx per una questione di logica_, si è pensato che un controller grafico, non debba accettare motori diversi dal motore grafico.

##  Interfacce usate

Il progetto usa deliberatamente poche interfacce, ma con uno scopo concreto. Evitando astrazione di concetti non utili al progetto.

### Engine

Implementata da GraphicEngine. Si è scelto di creare un'interfaccia engine per questioni di debug. Il progetto è stato sviluppato partendo da una versione console, una volta accurata la parte strutturale, si è partiti con la versione grafica.

### FxController

Implementata da tutti i controller (MenuController, QuizController, SubjectController, ecc.). Definisce un contratto comune:


void setEngine(Engine engine);
void setSceneManager(SceneManager sceneManager);
void updateState();

Questo è ciò che permette a _SceneManager.loadScene() _ di essere generico: non ha bisogno di sapere quale controller specifico sta caricando, gli basta sapere che implementa FxController. È un esempio diretto del principio di sostituzione di Liskov: qualunque FxController può essere trattato allo stesso modo dal codice che lo usa.

### ExamEvaluator

Interfaccia usata per far valutare gli esami, EnemyProfessor la implementa. In futuro quando il progetto si espanderà ci potranno essere altri  personaggi secondari che valuteranno gli esami del personaggio.

### Classe astratta Applicant

Applicant (astratta)
├── StudyQuiz      → quiz di preparazione, nessun professore coinvolto
└── EnemyProfessor → esame vero e proprio, gestito da un professore

Applicant è una classe astratta pensata come un gestore di quiz.

_StudyQuiz e EnemyProfessor _ hanno in comune quasi tutta la logica operativa quindi si è pensato sia giusto usare una classe astratta per non avere codice duplicato inutile.

Applicant contiene tutta la logica comune: gestione delle domande (quests), avanzamento (nextQuest), verifica della risposta (checkAnswer), punteggio (quizScore). Le sottoclassi aggiungono solo ciò che è specifico.

EnemyProfessor, infatti contiene metodi come approvaExam e setVote metodi implementati dall'interfaccia ExamEvaluator.

Perché non un metodo isPassed() polimorfico in Applicant ? 

Inizialmente si era considerato di spostare approveExam() in Applicant come metodo polimorfico. È stata una scelta deliberata non farlo: "approvare un esame" è concettualmente un'azione che solo un professore può compiere — forzarla anche su StudyQuiz (con un valore fittizio o un'eccezione) avrebbe violato il principio di sostituzione di Liskov, perché StudyQuiz non può onestamente rispettare quel contratto. Il codice chiamante (GraphicEngine.isExamPassed()) usa invece un controllo esplicito con instanceof:

java
public boolean isExamPassed() {
    if (currentQuiz instanceof EnemyProfessor prof) {
        return prof.approveExam();
    }
    return false;
}

Questa soluzione introduce un controllo sul tipo concreto tramite instanceof, scelto intenzionalmente perché approveExam() è una responsabilità esclusiva di EnemyProfessor.

Riferimento bidirezionale Exam ↔ EnemyProfessor

Exam conosce il proprio EnemyProfessor (per sapere chi lo esaminerà), e EnemyProfessor conosce il proprio Exam (per poter chiamare setTrueExamPassed() quando l'esame viene superato). Questo crea un riferimento circolare.

Il problema: la serializzazione JSON (usata per il salvataggio) non gestisce i cicli — un tentativo naive di serializzare questa struttura genera una stringa che si ripete all'infinito (exam.professor.exam.professor...), causando un crash al salvataggio/caricamento.

La soluzione adottata: il campo exam in Applicant/EnemyProfessor è marcato transient, così Gson lo ignora durante la serializzazione. Come conseguenza, il collegamento va ricostruito manualmente ogni volta che gli oggetti vengono creati — sia per una nuova partita che dopo un caricamento da salvataggio. Questo avviene in un unico punto, nel costruttore di GraphicEngine.

Gestione dello stato del personaggio

Per gestire le statistiche del personaggio è stata creata una classe State che rappresenta gli stati del personaggio. Il personaggio ha tre stati: stress, vita e energia. State permette di decrementare e incrementare queste stamine con dei controlli che non facciano sforare l'incremento e il decremento.

Separazione tra logica di gioco e controller

La parte principale più difficile è stata la separazione tra logica di gioco e controller.

GraphicEngine è stato pensato per separare tutta la logica dai controller, infatti ogni metodo è stato pensato per dare delle risposte secche grazie a valori boolean che facciano capire ai controller se il personaggio è in grado di fare una cosa o no, un esempio lampante è la possibilità di studiare o fare un esame in base allo stress.
