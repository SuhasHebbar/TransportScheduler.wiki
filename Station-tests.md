The tests for the Station module are expressed in the Arrange, Act, Assert and Tear down format

## 4. Receive a itinerary search query

### Arrange:   
Create a station process with the required station state and define the mocked modules 
  
### Act:  
Send a query to the station process.  
  
### Assert:  
Assert that the mocked functional calls are invoked. (The mock function sends a message to test process on invocation)  
  
### Tear down:  
Kill The Station process.

## 5. Send completed search query to neighbours