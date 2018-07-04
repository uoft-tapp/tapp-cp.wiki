# TAPP Login Process Overview

1. You go to the app and are redirected to a login page
2. After entering your utorid and password, Shibboleth sends the user data (i.e. utorid) to our app
3. The backend looks to see if the route you tried to access exists and if it does, the authorization to access the page is checked in `app/controller/authorizer.rb`. All the routes will go through this `authorizer.rb` because this module is set as a `before_action` sort of function. The type of authorization is specified on the top of every controller.
4. In `authorizer.rb`, the route will render the data if you are allowed access. Otherwise, you get a `403` error.
5. If you're trying to access TAPP/CP, then skeletal React components will load the user dropdown in the navbar specified in the `ViewTabs` component of `app/javascript/tapp/components/navbar.js`. The shorthand for the route configuration within the React app is specified in `app/javascript/tapp/routeConfig.js`. The `render` method of the `App` class in `app/javascript/pack/tapp.js` is responsible for the choosing which skeletal React component to render.
6. The `app/javascript/tapp/fetch.js` has a `fetchAll()` function (line 45-56) where the type of fetch is determined by the currently selected role.