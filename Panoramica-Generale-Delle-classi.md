it.unicam.universita.mdp2526
│
├── Main.java
│       Punto di ingresso dell'applicazione (extends Application).
│       Costruisce personaggio, esami, professori e avvia SceneManager.
│
├── Meccaniche/
│   ├── Engine                          [interfaccia]
│   ├── GraphicEngine implements Engine
│   │       Motore di gioco, punto di accesso unico alla logica per i controller.
│   └── Scenary                         [enum]
│
├── Personaggio/
│   ├── Character
│   │       Rappresenta il personaggio giocante: nome, vita, energia, stress.
│   └── State
│           Classe di supporto per una singola statistica (valore corrente + massimo),
│           usata da Character per vita, energia e stress.
│
├── StudioEesami/
│   ├── ExamEvaluator                   [interfaccia]
│   │       Contratto per chi può valutare un esame (approveExam, setVote).
│   ├── Applicant                       [classe astratta]
│   │   ├── StudyQuiz extends Applicant
│   │   │       Quiz di preparazione/studio, nessun professore coinvolto.
│   │   └── EnemyProfessor extends Applicant implements ExamEvaluator
│   │           Esame vero e proprio, gestito da un professore.
│   │           Campi propri: tried (tentativi disponibili), exam (transient).
│   ├── Exam
│   │       Rappresenta una materia: nome, StudyQuiz associato, EnemyProfessor associato,
│   │       stato di superamento e voto.
│   └── Quest
│           Singola domanda vero/falso (testo + risposta corretta).
│
├── Persistency/
│   ├── GameState
│   │       Contenitore serializzabile dello stato di partita (Character + lista Exam).
│   ├── StateOfGameSaver
│   │       Scrive un GameState su file in formato JSON (Gson).
│   └── StateOfGameLoader
│           Legge e deserializza un GameState da file JSON.
│
└── gui/
    ├── SceneManager
    │       Carica le scene FXML e inietta Engine + se stesso in ogni FxController.
    │
    └── Controller/
        ├── FxController                [interfaccia]
        │       Contratto comune: setEngine, setSceneManager, updateState.
        ├── GameMode                    [enum]
        │       STUDY oppure EXAM.
        ├── MenuController implements FxController
        ├── QuizController implements FxController
        ├── SubjectController implements FxController
        ├── SleepController implements FxController
        ├── HangOutWithFriendsController implements FxController
        └── GameOverController implements FxController