List of current application endpoints:


GetQuestionsByUserId
```
getAllQuestionsByUserId()
http://localhost:8080/questions/user/1   gets all the questions for user 1
```
GetRecentQuestions
```
getAllQuestions()
http://localhost:8080/questions returns a list of all questions
```
GetAnswersByUserId
```
getAllAnswersByUserId()
http://localhost:8080/answers/user/1 this gets all the answers posted by a user with id = 1
```
GetUnconfirmedQuestions
```
getAllQuestionsByStatus()
http://localhost:8080/questions/status/false  this returns a list of all questions that have not been confirmed
```
GetUserInformationByUserId
```
Full description here
```
GetQuestionByQuestionId
```
getQuestionById()
http://localhost:8080/questions/id/1 returns question where id=1

To utilize the JPA Repository and all it has to offer this endpoint 
was modified to be named - GetQuestionById. 
For this particular endpoint the Question Repository will find the Question by it's 
Question ID. If the Question exists it will return the question. If the question
does not exist, a 404 NOT_FOUND HTTP Status will be returned.
```
GetAnswersByQuestionId
```
getAnswerByQuestionId()
http://localhost:8080/answers/{questionId} returns answer with specified question id

For this endpoint the Answer Repository will retrieve the Answer associated 
with a particular Question ID.
```
GetAnswerByAnswerId
```
getAnswerById()
http://localhost:8080/answers/id/1 returns answer where id=1

To utilize the JPA Repository and all it has to offer this endpoint 
was modified to be named - GetAnswerById. 
For this particular endpoint the Answer Repository will find the Answer by it's 
Answer ID. If the Answer exists it will return the answer. If the answer
does not exist, a 404 NOT_FOUND HTTP Status will be returned. 
```
GetUserById
```
For this API Endpoint, the User Repository will find the User by their ID. 
The Optional object takes the User Entity as a cast to search if there is a user
by that ID. If the User is present, then it will return the user and retrieve the 
RSS points as well. If the User is not present, then null will be returned. 
```
PostQuestion
```
This method is able to create new question posts.
It can also update an existing question post when a user is attempting to update it.
Spring automatically searches for a matching existing ID first to determine which method to use.
The ID does not need to be explicitly provided.
```
PostAnswer
```
This method is able to create new answer posts.
It can also update an existing answer post when a user is attempting to update it.
Spring automatically searches for a matching existing ID first to determine which method to use.
The ID does not need to be explicitly provided.
```
LoginUser
```
This API endpoint logins in the User from the (RSS) Revature Swag Shop Account Service
that would return the login user to the home page of the RSS. This will
also allow the user to be able to access the RevOverflow web application
as well. 
```
UpdateQuestionAcceptedAnswerId
```
http://localhost:8080/questions
This endpoint updates the AcceptedId on the Questions table. 
This indicates that the user who posted the question has accepted 
an answer as the best one.
```
UpdateQuestionStatus
```
http://localhost:8080/questions/status
This endpoint updates the Status on the question from 'false' to 'true'. 
Indicating an admin finds the answer chosen for the question acceptable. 
After doing a null check on the acceptedId, there is a check to make sure 
that a user is not updating the question maliciously, (ie, updating other 
parts of the question such as the acceptedId). Then there is a check to 
see if the status isn't already true, and if not, the method sets the status 
to true. Then the method grabs the answer id on the Answer table associated 
with the acceptedId, and adds the points to the user who posted that answer.
```