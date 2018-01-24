# TAPPCP
## TAPPCP Main Components
> app/javascript/packs/tapp.js

> app/javascript/packs/cp.js

Contains the main components for TAPPCP application.
The constructor of the component makes a call to fetch all the data which is then stored in their designated **appState**, and then renders the RouterInst component.

At the bottom of each main component, this piece of code renders the app under the id of "root".

![renderRoot](https://imageshack.com/a/img922/3521/sWORWQ.png)
## Table of Contents
TAPP
- tapp.js
- appState
- fetching

## TAPP.js
On render, there is a condition that checks if the user has been authenticated and if the role of the user is a tapp administrator, in which the application will then render a "Router" .

![tappRenderMethod])()

The router handles displaying the Navbar (`app/javascript/tapp/components/navbar.js`), displaying applicants on any page where an applicant can be selected (`app/javascript/tapp/components/applicantModal.js`),and also renders 5 main components:
- Courses
> app/javascript/tapp/components/courses.js

- ABC
> app/javascript/tapp/components/abc.js

- Assigned
> app/javascript/tapp/components/assigned.js

- Unassigned
> app/javascript/tapp/components/unassigned.js

- Summary
> app/javascript/tapp/components/summary.js

By default, the homepage of TAPP is the summary page.

## TAPP - appState.js
> app/javascript/tapp/appState.js

A class with an immutable object (_data) and methods to manipulate that object.

>Why use Immutable?

The reason TAPP uses Immutable is because the TAPP aplication has an assortment of functions/components that access the data from appState, and that data needs to be protected. One solution was to deep copy the contents of appState however the magnitude of data in TAPP is too large to deep copy efficiently.

### Variables & Functions

**initialState** is an object literal containing fields that manage the state of different components in the application.
**_data** is Immutable container that contains initialState.

**parsePath** is a function that takes a path in **initialState** as an argument and parses it such that it returns a list that Immutable can understand for methods [setIn](https://facebook.github.io/immutable-js/docs/#/setIn) and [getIn](https://facebook.github.io/immutable-js/docs/#/getIn).

![parsePath](https://imageshack.com/a/img922/3637/HAeBlk.png)

**set** is the main setter function used in AppState, it takes a key (property/path) and value as arguments, calls Immutables' inSet method and then notifies listeners for changes in the state.

**tbd: withMutations ... not sure what that does yet**

![setFunction](https://imageshack.com/a/img922/3906/q9ZDIu.png)

**add** is a method to update existing fields in **_data** the notifies listeners for change

**remove** is a method to remove an element in a list in **_data**

### Important Wrapper

This wrapper ties all of appState together and is crucial for getting the data from component to component.

- [getOwnPropertyNames](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames) 
- [getPrototypeOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getPrototypeOf)
- [spreadOperator (...)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_operator)

Basically, a new instance of AppState is created (appStateInst) and getPrototypeOf returns _"the prototype"_ of that instance. getOwnPropertyNames then retrieves the names of all the methods of that prototype and then the magic happens!
For each function (that is not the constructor), the name of the function is stored as a key in an object called _appState_. 

Now the tricky part, each AppState function is wrapped in a function that checks if the return value of the AppState function is Immutable. If the return value is Immutable, it converts that value to a JS Object.
Therefore, the components work with JS objects but AppState works with Immutable objects.


![magicCode](https://imageshack.com/a/img924/1609/RV1vBX.png)


## TD: Fetching Logic (How database is saved in appstate)
> app/javascript/tapp/fetch.js

### fetchAll

This method is called when the application is first initialising. It fetches all applicants, applications, courses, assignments, instructors for all rounds.

When fetchAll is called appState, for each data-type (applicant, application, courses, etc) **setFetchingDataList** is called in appState. **setFetchingDataList** retrieves a flag called "fetching" for the appropriate data-type as depending on if the application is fetching or not will increment or decrement the flag. This function also changes the state of the notifications in the navbar (successfully fetched data vs currently fetching data)

[Picture of setFetchingDataList]

> Minor Q: In setFetchingDataList if fetching is false and success isn't defined, then won't the function throw an error? In fetchAll, the catch case can lead to that error. 

_Probably will never happen unless for some reason onFetch_Success functions are ... broken._


Once the flag is set, fetchAll calls the resource getters (getApplicants(), getApplications(), getAssignments etc). These getters default to fetching ALL their data (so older applications can be pulled up if they weren't flushed from the db). 
The resources getters call **getHelper**, which in turn call **fetchHelper**.

The results of fetchHelper determine how the json response is handled, but assuming a successful fetch the data goes back down the chain:

`fetchHelper returns a promise > getHelper which then triggers a callback > onFetch___Success which then returns data > fetchAll`

**getHelper**: an intermediate step to add config of the kind of method being used (GET PUT POST etc)

**fetchHelper**: makes the call using the "fetch" js method. Returns a promise. 

**onFetch____Success**: these functions return the data in a model that the front-end can use "efficiently" (or we hope it's efficiently).

The data is then saved in appState, **set__List**.

_NOTES:_
_This fetching behavior can be improved ... fetch only what you need ... by rounds? By recently submitted applications? By backing up and flushing tables?_


POSTING DATA QUICK NOTES
- I noticed in postAssignment, after setting data in the database, we pull the entire set of assignments again
- The same thing applies when adding/updating notes for applicants or updating courses
- These are large tables ... potentially really dangerous to do that.


## Database Model vs Front end Model
