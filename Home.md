# Hydra-question-service
This service is responsible for managing screening questions. A question focuses on a particular topic within a bucket. For example, a question under OOP can be "What is inheritance?". The Question bean is as follows:

* SimpleQuestion
  * Integer questionId
  * Integer bucketId
  * Boolean isActive
  * String questionText
  * String sampleAnswer1
  * String sampleAnswer2
  * String sampleAnswer3
  * String sampleAnswer4
  * String sampleAnswer5

## Other beans managed by this service
* Tag: A tag is a label to easily search for a particular question. Many-to-many relationship with Question.
* QuestionTagLookup: Lookup bean between tags and questions.

## Issues
* Swagger has been removed to allow tests to pass since Swagger is interfering with loading ApplicationContext. Suggested solution is to mock the desired Swagger beans using Mockito or a similar mocking framework.

## For further iterations
* Adding working endpoint tests. REST-assured framework is suggested for this. In order for the tests to succeed, the Spring Boot application must be running. While available endpoint tests are functional, they automatically fail in Jenkins because the Spring Boot application is not actually running when Jenkins is running the tests.
* Adding integration testing between services. This requires both services to be running and adequate RabbitMQ configuration.
