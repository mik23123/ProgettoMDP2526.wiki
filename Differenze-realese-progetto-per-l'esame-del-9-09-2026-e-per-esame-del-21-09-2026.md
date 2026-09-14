#  Cosa è migliorato nella realese 21/09/2026?

##  Violazione principio S
Nella versione precedente "GraphicEngine" violava il principio srp. Problema gestito creando delle classi per ogni responsabilità.
"CharacterManager"
"ExamManager"
"GameModeManager"
"GamePersistenceManager"
"JustPressedStateManager"
"QuizManager"
"VictoryChecker"
## violazione principio O 
Nella versione precedente era presente la classe astratta "Applicant", però non veniva sfruttata a pieno. Il progetto era pieno di istance of per capire se dovesse usare un tipo "enemyProfessor" o "StudyQuiz".
Risoluzione: Creazione di una mappa di tipo Enum che permette di capire il tipo da usare attraverso la key "gameMode". 
##serializzazione deserializzazione tipo Applicant
Per la serializzazione di Applicant ho copiato la classe "RuntimeTypeAdapterFactory" per associare ad ogni tipo un typeField. 
##Miglioramento della parte grafica 
Ho aggiunto un documento di stile css per rendere tutta la parte grafica più presentabile
## violazione principio D 
Per risolvere violazioni di principio d ho creato un'interfaccia per tutti gli oggetti in grado di valutare un esame. In questo modo non si deve dipendere dal tipo concreto. 

 