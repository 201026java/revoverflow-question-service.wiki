# Tests
Runs Junit 5 Jupiter

## AllTests
The test suite is run from here

Tests are kept in 2 separate test classes:

### QuestionControllerTests
- #### testGetAllQuestions
tests the endpoint to see if all questions are returned

- #### testGetAllQuestionsByStatus
tests the endpoint to see if questions returned are properly filtered by status

- #### testGetAllQuestionsByUserId
tests the endpoint by checking against all question from a specific user

- #### testGetQuestionByQuestionId
tests the endpoint by checking against the given id


### QuestionServiceTests
- #### getAllQuestionsTest
tests the method to check if it returns all questions

- #### getAllQuestionsByUserID
tests the method to check if it returns questions based on userId

- #### getAllQuestionsByID
tests the method to check if it returns question based on a given question id

- #### updateQuestion
tests to see if a question can be updated in the database

- #### updateQuestionAcceptedAnswerId_will_return_question
tests the update accepted answer method, to see if it will update a question and return it


### Notes
- Tests for endpoints that use messaging have been disable, due to 
the tests requiring a messaging broker to be active while the tests 
are running, defeating the purpose of a unit test.  We looked into
internal test broker servers, but never set one up.  If at any point
one is needed I suggest looking into Curator for Zookeeper.