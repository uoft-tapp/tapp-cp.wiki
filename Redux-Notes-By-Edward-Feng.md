# Redux Notes by Edward Feng

## Why Redux
- **Predictable**: When the same state is given to render the view, the view will always be the same.
- **Consistent**: In a MVC model, there are times when you have to use bi-directional data flow => trouble with consistency. Using Redux that only updates the main store (AppState), it controls the consistency of the data across the whole application.
- **Easy to test**: Since it is predictable, it is also testable. Using Redux Dev Tool can even allow you to “time travel” (go back to previous state).

## Architecture
### Reducers
- Reducer(prevState, action) => new state
- a **pure** function that accepts an action and generate a new state accordingly.
- The only way to update the Store
- *Pure: Given the same input, the function will always return the same result without any side effect.*
 
### Store
- the "frontend database"
- the single source of the truth for the app. Any component state or any other data should be stored in the store
- contains info about what to render for the view

### Action
- Any action/method/feature/functionality that leads to an udpate in the Store
- create the action based on the feature => pass in to the reducer => update the Store 

### Thunk (or Saga)
- a series of actions that might be thrown in different orders based on the asynchronous call
- eg. a flow of fetching the backend database
- database loading => fetching => success or fail action

### Connect
- offers two functions `mapStateToProps` and `mapDispatchToProps`
- `mapStateToProps`: passing in the data from the store
- `mapDispatchToProps`: connecting to the dispatcher that can be used with thunk (or saga)

## TAPP
### Problem of our current AppState
- Using a quick hack with Immutable object as a main source of data (similar to the "flux" pattern, which is good)
- potential performance problem
- Very unorganized, it is a combination of data, setters/getters, and feature functions
- Most importantly it is hard to **test**

### Attempt to implement Redux
- Objectives: 
	- since the current appState object is using the "flux" design (a single source of truth), my plan was to design the Redux Store exactly the same as the current appState object, so I can reuse the existing React components 
	- then use Immutable.js to format Store object for better performance

- Roadblocks:
	- Splitting the reducer into smaller parts, then use CombineReducer to create the Store => "combineReducer" does not support Immutable.js
	- The existing React components are extremely hard to reuse. There are traces of current AppState everywhere in every component (from a simple getter to a gigantic feature function)
	
- Conclusion:
	- Implementing Redux directly to the application without tearing it down is nearly impossible
	- The original design of the appState was not the best for all the features it is supporting currently
	- A new design and a major change in architecture would require to implement Redux

