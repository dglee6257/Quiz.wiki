Welcome to the Quiz wiki!

Architecture Diagram
+------------------+                       +------------------+
|                  |                       |                  |
|   QuizServer     |                       |    QuizClient    |
|                  |                       |                  |
+--------+---------+                       +---------+--------+
         |                                           |
         |                                           |
         |        +------------------------+         |
         |        |      ServerSocket      |         |
         |        |      (Port 8888)       |         |
         |        +-----------+------------+         |
         |                    |                      |
         |                    | accept()             |
         |                    |                      |
         |        +-----------v------------+         |
         |        |     ExecutorService    |         |
         |        |    (Thread Pool)       |         |
         |        +-----------+------------+         |
         |                    |                      |
         |        +-----------v------------+         |
         |        |    Multithread (Runnable)       |
         |        | - Sends questions                 |
         |        | - Receives answers                |
         |        | - Evaluates and sends feedback    |
         |        | - Maintains score                 |
         |        +-----------+------------+         |
         |                    |                      |
         |                    | Communicates via      |
         |                    | Input/Output Streams  |
         |                    |                      |
         |                    |                      |
+--------v---------+          |                      |
|                  |          |                      |
|   Client Socket  |<---------+                      |
|   (Connected to   |                                 |
|    Server)        |                                 |
|                  |                                 |
+--------+---------+                                 |
         |                                           |
         |                                           |
         |        +------------------------+         |
         |        |      User Interface    |         |
         |        | - Displays questions   |         |
         |        | - Captures user input  |         |
         |        | - Shows feedback & score|        |
         |        +------------------------+         |
         |                                           |
         +-------------------------------------------+


Protocol:
Client: Read the IP address and port number from the server_info.dat file and connect to the server.
(Server: send question to client
Client: Receives questions from the server and displays them on the screen
Client: Receives the user's answer and sends it to the server
Server: Receives the user's answer from the client, checks it with the correct answer, and sends feedback to the client. If the answer is correct, 10 points are added.
Client: Displays the feedback received from the server on the screen)-> Repeat until all questions are sent
Server: Send calculated final score to client
Client: Print final score to screen
Server: Send “end” message to client
Client: When receiving the “end” message from the server, the message “Thank you for participating in the quiz!” is displayed on the screen and the program ends.