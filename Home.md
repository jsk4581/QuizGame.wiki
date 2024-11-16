# Quiz Game Over the Cloud
*  Developing a simple quiz game application using Java sockets, where the client can connect to the serverto play a text-based quiz.


### Overview
* Create a client-server quiz game where the server hosts a set of questions, and the client answers each question in real-time.
* The server evaluates responses and keeps track of the score.


### Architecture
![image](https://github.com/user-attachments/assets/d0e2434d-7876-474a-a993-dffd62003730)


### Protocol for Command/Response Interaction
서버 -> 클라이언트 메시지   
[QUESTION, 질문전송]   
QUESTIONX:<question_text>   
-	X는 1부터 시작하는 질문번호이며, :<question_text>에 퀴즈구문이 포함된다.

[RESULT, 답변처리 형식]    
RESULT:CORRECT    
-	응답이 정답인 경우   
RESULT:WRONG:<correct_answer>   
-	응답이 오답인경우, <correct_answer>에 올바른 답안을 제시
RESULT:INVALID:<error_message>   
-	예외처리: 클라이언트가 ANSWER: 만 보내고 실제 응답이 비어있는 경우, 에러메시지 전송 (Answer cannot be empty)
-	예외처리: 클라이언트가 ANSWER:로 시작하지 않는 메시지를 전송한 경우, 에러메시지 전송
(Invalid answer format. Please use 'ANSWER:<your answer>')  
RESULT:ERROR:<error_message>   
-	예외처리: 서버의 정답데이터가 NULL인 경우, 에러메시지를 전송 (ERROR:Server-side issue. Skipping this question.)

[QUIZ_END, 퀴즈종료를 나타냄]     
QUIZ_END:Your total score: X/Y     
-	최종점수를 전송, X는 맞힌 수, Y는 문제의 수  

클라이언트 -> 서버 메시지    
[ANSWER, 답변전송]  
ANSWER:<user_answer>    
-	<user_answer>: 클라이언트가 제출한 답변의 내용.   



### SERVER
![image](https://github.com/user-attachments/assets/3830b0eb-fe5d-4de4-8ea8-0ce3e3786957)

### CLIENT
![image](https://github.com/user-attachments/assets/76ae59de-a4c0-4cab-91d2-f6981c740731)
