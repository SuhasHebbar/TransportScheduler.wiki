The tests for the Station module are expressed in the Arrange, Act, Assert and Tear down format

## 4. Receive an itinerary search query

**Arrange:** Create a station process with the required station state and define the mocked modules 
  
**Act:** Send a query to the station process.  
  
**Assert:** Assert that the mocked function calls are invoked. (The mock function sends a message to test process on invocation)  
  
**Tear down:** Kill The Station process.

## 5. Send completed search query to neighbours

**Arrange:** Create a station and a neighbour station process with the required station states and define the mocked modules 
  
**Act:** Send a partially processed query to the station process.  
  
**Assert:** Assert that the neighbour station queries the mocked modules. (The mock function sends a message to test process on invocation)  
  
**Tear down:** Kill The Station and neighbour station process.

## 6. Does not forward itineraries with potential self-loops
**Arrange:** Create a station and a neighbour station process with the required station states and define the mocked modules 
  
**Act:** Send a partially processed query (that will lead to a self loop) to the station process.  
  
**Assert:** Assert that the neighbour station does not query the mocked modules. ( If the query is not passed to the neighbour then the neighbour will not query the Mock modules. )  
  
**Tear down:** Kill The Station and neighbour station process.

# 7. Does not forward stale queries
**Arrange:** Create a station and a neighbour station process with the required station states and define the mocked modules 
  
**Act:** Send a partially processed query (that has gone stale) to the station process.  
  
**Assert:** Assert that the neighbour station does not query the mocked modules.
  
**Tear down:** Kill The Station and neighbour station process.

# 8. Does not forward incorrect queries
**Arrange:** Create a station and a neighbour station process with the required station states and define the mocked modules 
  
**Act:** Send an incorrect partially processed query (eg: query that should've been forwarded to station x arriving at station y) to the station process.  
  
**Assert:** Assert that the neighbour station does not query the mocked modules.
  
**Tear down:** Kill The Station and neighbour station process.

# 9. The correct itinerary is forwarded to the next station
**Arrange:** Create a station and a Mock neighbour station process with the required station states and define the mocked modules 
  
**Act:** Send a partially processed query to the station process.  
  
**Assert:** Assert that the Mock neighbour station receives the correct itinerary
  
**Tear down:** Kill The Station and Mock neighbour station process.

# 10. Does not forward incorrect queries
**Arrange:** Create a station process with the required station states and define the mocked modules 
  
**Act:** Send a terminal partially processed query (eg: query is sent to the destination station) to the station process.  
  
**Assert:** Assert that the Mock Query Collector receives the correct itinerary.
  
**Tear down:** Kill The station process.



