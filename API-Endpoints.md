List of current application endpoints:

GetAllQuestions
```
/question

The API endpoint searches and returns all questions available in the database.
Returned as a page.
```

GetAllQuestionsByStatus
```
/question/status/{status}  

This returns all questions defined by their status.  Status defines if a 
question has been confirmed or not. Status=false returns all unconfirmed
questions.  Returned as a page.
```

GetAllQuestionsByUserId
```
/question/user/{id}  

Retrieves all questions for specific users.
Returned as a page.
```

SaveQuestion
```
/question

This method is able to create new question posts. Requires an http POST method.
It can also update an existing question post when a user is attempting to update it.
Spring automatically searches for a matching existing ID first to determine which method to use.
The ID does not need to be explicitly provided in the url, only in the JSON data.
Also will send a message to any duplicates of this service to update its database.
Returns a question
```

UpdateQuestionAcceptedAnswerId
```
/question

This endpoint updates the AcceptedId on the Questions table. Requires an http PUT method
This indicates that the user who posted the question has accepted an answer as the best one.
Also will send a message to any duplicates of this service to update its database.
Returns a question.
```

UpdateQuestionStatus
```
/question/status

This endpoint updates the Status on the question from 'false' to 'true'. Requires an
http PUT method.  Indicating an admin finds the answer chosen for the question 
acceptable. After doing a null check on the acceptedId, there is a check to make 
sure that a user is not updating the question maliciously, (ie, updating other 
parts of the question such as the acceptedId). Then there is a check to 
see if the status isn't already true, and if not, the method sets the status 
to true. Then the method grabs the answer id on the Answer table associated 
with the acceptedId, and adds the points to the user who posted that answer.
Also will send a message to any duplicates of this service to update its database.
Returns a question
```

GetQuestionByQuestionId
```
/question/id/{id}

For this particular endpoint the Question Repository will find the Question by it's 
Question ID. If the Question exists it will return the question. If the question
does not exist, a 404 NOT_FOUND HTTP Status will be returned.
```

GetAllQuestionsByFilter
```
/question/filter

This endpoint returns questions based on filters.  Given a question type, location, 
and a user id, the endpoint will return data matching the filters.  The data should
be passed as a query, and for any portion that need be non-specific, leave blank.
This will pass in the empty string to the query. Here is an example of a non-specific
filter call:

/question/filter?questionType=&location=&userId=

The data is returned as a page.
```

GetAllUnconfirmedQuestionsByFilter
```
/question/unconfirmed/filter

This endpoint mimics /filter, however it will only return questions with
status=false.  Returns a page.
```

GetAllNonPagedQuestionsByFilter
```
/question/non-paged/filter

This endpoint mimics /filter, however instead of returning a page it returns
a list of questions.  This is a work around for OpenFeign, which has trouble
communicating via page/pageable objects.
```
