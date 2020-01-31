## **Meso Web Architecture **

Updated 9.23.19

## **Introduction **

The web app is built with React js. and Redux. React js. is a component based library for building user interfaces. Redux is a layer on top of React that keeps track of a web application's state. It is highly recommended that you read over their documentation as the web app code follows many of their paradigms.

React js main concepts:[ https://reactjs.org/docs/hello-world.html](https://reactjs.org/docs/hello-world.html)

Redux core concepts:[ https://redux.js.org/introduction/core-concepts](https://redux.js.org/introduction/core-concepts)

Recommended tutorials:[ here](https://reactjs.org/tutorial/tutorial.html) and[ here](https://redux.js.org/introduction/getting-started#learn-redux).

## **File structure**

In general, our file structure is following a re-ducks pattern of **_grouping code based on feature_**. If you want to learn more about the re-ducks paradigm and the reasoning behind it, you can do so[ here](https://medium.freecodecamp.org/scaling-your-redux-app-with-ducks-6115955638be).

Our src folder is where we keep the meat of the app. Our top level folders within it are as follows:

* **assets:** General media storage. Where we keep any font, image, icon files.

* **lib:** Non-UI app code. Helper functions, utilities and external libraries. Authentication, configuration, and API code is stored in here

* **store:** Redux code. Any manipulation or pulling from the application's global state should live here (reducers, actions, selectors etc). We have folders within the store folder for each model object in our code. The following is nested within:

    * **reducer:** contains our reducer function, see[ here](https://redux.js.org/basics/reducers) for more.

    * **action:** contains all our defined actions that will be passed into the reducer function, see[ here](https://redux.js.org/basics/actions) for more.

    * **selector:** contains all our selectors for grabbing data out of the store, see Selectors section below for more.

* **styles:** Utilities for UI styles. We use SCSS variables and mixins.

The remaining folders are where the re-ducks structure of grouping code comes into play:

* **components:** "Building-block" UI components for the site. These components should be "dumb", reusable, and not tightly coupled to any specific use-case. Eg: our button component and our table components are reused throughout the app.

* **views:** The high level pages of our app. Each of the top high level pages in our app (the ones you see have links in the top nav bar of our app) have a view that contains routes to different container components nested within it.

* **containers:** Components tied to a specific view and contain logic that is tied to data. These are the larger components that will be calling redux[ actions](https://redux.js.org/basics/actions) and making requests. See[ this article on the distinction between presentational and container components](https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.d3mqkdwk4) for more details. 

    * Within our containers folder, are folders for each view with the containers pertaining to each of those views within them. They also include a nested components folder where we keep our "dumb" presentational components that are *not* reusable anywhere else outside that view.

    * Given that, when building a feature, the nesting of your components should be as follows: **view → containers → components**

    * You can also check out our[ super-cool-app](https://github.com/gelo592/super-cool-app), an example we created to display the basic outline of views/containers/components the file structure described here.

Aside from the folders, a few important top-level files in our src folder are:

* **app.js:** top-level app component, used for passing data around

* **router.js:** app routing

* **index.js:** app initialization script

## **Writing code**

Our codebase follows a few conventions to keep things standardized and simple.

### **React components**

To keep our react components organized, we have added a linter rule that enforces the ordering of render, lifecycle methods, static methods, etc. within our component files. It is further defined here:[ sort-comp](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/sort-comp.md)

- order: [

- 'static-methods',

- 'lifecycle',

- 'everything-else',

- 'render'

- ],

**Component naming**

We follow some conventions around certain words that can help with naming your component, container, or view.

* **detail:** used for a page that displays the specifics of a single thing. eg: reimbursements-detail-container displays the specifics of a single reimbursement.

* **index:** used for a page that displays a list (usually in table format) of something. eg: reimbursements-index-container displays a table list of all reimbursements.

* **overview:** used for a page that displays an overview or summary of various stats or information. eg: reimbursements-overview-container displays some high level reimbursements stats and a summary of where each provider is at in terms of being reimbursed.

Another note around naming containers is that for containers under a feature, we prefix their names with the feature name (in plural). Eg:

- src/containers/reimbursements/

- ├── reimbursements-index-container.js

- ├── reimbursements-overview-container.js

- ├── reimbursements-<...>.js

### **Selectors**

We use[ reselect](https://github.com/reduxjs/reselect) to create most of our selectors. They are kept in their own selector file within each of the store folders. They are called directly within a[ connected](https://react-redux.js.org/api/connect) component and are used to grab data from our redux global state and feed them to the component through its props. This happens in the [mapStateToProps](<https://react-redux.js.org/api/connect#mapstatetoprops-state-ownprops-object>) redux function.

**Example**: in member-container.js you can see within the mapStateToProps function, there are several props like user where we grab the user with a userSelector.

**Selector naming**

Since it is important to know what format our selectors are returning data in, we use the following rules to make them easier to use:

* <model>sArraySelector: returns array of the objects (eg: reimbursementsArraySelector)

* <model>sKeyedByIdSelector: returns object of objects keyed by Id (eg: reimbursementsKeyedByIdSelector)

* <model>ByIdSelector: returns single specific object when passed its ID (eg: reimbursementByIdSelector)

However, since these selector names are quite long, we name the props that they're passed into like so:

* <model>sArraySelector ⟶ <model>s (eg: reimbursements)

* <model>sKeyedByIdSelector ⟶ <model>sById (eg: reimbursementsById)

* <model>ByIdSelector ⟶ <model> (eg: reimbursement)

Note that we haven't followed this naming very consistently in our codebase as it's a convention that we implemented more recently, but is something that could be improved with future work.

**Curried selectors**

You may also see some selectors named like curried<model>SelectorCreator. These are selectors that repurpose other selectors and 'curry' them. Currying is something you can do with javascript and is a functional programming paradigm. Read more about it[ here](https://blog.benestudio.co/currying-in-javascript-es6-540d2ad09400). For a function where there are multiple parameters being passed in, currying basically gives us the ability to pass these parameters in at different places (meaning we don't have to pass them in at the same time).

**Example:** In our member-selectors.js file we have a curriedMemberAdministrativeDivisionSelectorCreator. This selector is a curried version of our memberAdministrativeDivisionSelector, a selector that takes the state and the memberId as parameters and returns the member's administrative division. The currying comes into play in our IdentificationsContainerComponent (file identifications-container.js) where we initially pass the state into the selector in our mapStateToProps function, and then later pass the memberId in in the render function.

The currying here is very useful because the two parameters we need to pass into the selector are only accessible in two different functions, so there's nowhere we could call something like memberAdministrativeDivisionSelector(state, memberId). Instead, we call curriedMemberAdministrativeDivisionSelector(state) and then curriedMemberAdministrativeDivisionSelector(memberId).

### **Normalizing data from requests**

In some requests, the data that is returned can contain data models nested within other data models. In order to keep our data normalized in our redux global state, we use[ normalizr](https://github.com/paularmstrong/normalizr). We keep our normalizr schemas in the schemas folder under our store folder.

### **Feature flags**

We have many features and not all are accessible to all of our different types of users or all our different implementations. Because of this, we need a way to toggle features on and off. Feature flags are our way to do this. Each feature has a feature flag defined in src/lib/config/index.js which references an environment variable in .env.  You should have this variable with a value of true in your .env file for the features you want turned on.

## **Navigating through the codebase while building a feature**

Say you want to build a new feature, the reimbursements user flows for example. How do you navigate through the codebase to build it?

**Create a feature flag**

Define a feature flag named ENABLE_REIMBURSEMENTS in featureFlags in our src/lib/config/index.js file. Then go into your .env file and add REACT_APP_ENABLE_REIMBURSEMENTS=true as an environment variable.

**Add your feature's base URL to the routes**

Go into our routes.js file and add '/reimbursements' as a base URL. Then go into router.js and add an AuthenticatedRoute. This defines the permissions (users who have access to it), and the view that should be rendered when visiting that URL.

**Creating the view**

Create a reimbursement-view.js file in the view folder. This will be your component that outlines all the different nested pages that you'll need for the feature. For each page under the /reimbursements URL, you should have a Route. See[ React Router docs](https://reacttraining.com/react-router/) for more about Routes. For our reimbursements feature, we want the following pages:

* a page with an overview of our reimbursements → /reimbursements

* a page with all our created reimbursements → /reimbursements/created

* a page with all our reimbursements for a specific provider → /reimbursements/overview/:providerId

* a page for all the details of a specific reimbursement → /reimbursements/created/:reimbursementId

For each of these we define a Route and define the container that should be rendered when each URL is visited.

**Creating the containers**

As an example, we will delve further into the ReimbursementsOverviewContainer. For this page, we want to display an overview of stats around claims and reimbursements.

First we create a reimbursement-overview-container.js file under a reimbursements folder in our containers folder. Then we set up our basic outline of a react component, see the[ React docs](https://reactjs.org/docs/components-and-props.html) first for more on how to do that.

We also want to set up the basic outline of what we want to display in our render() function. To do this, we'll make use of our reusable LargeStatsDisplay component defined in our src/components folder to show the large numbers on top. We'll also need to make a new component for our overview balance table on the page. This table will be a "dumb" component.  See our description of our components vs. containers folders above in file structure for more on "dumb" or “presentational” components.

Now, because we want stats in our page, we need to pull data from our backend. To do this, we need to set up our app to make a fetch request.

**Setting up our API request**

Say we want to fetch all of our reimbursements for our container. In our api.js file we first want to define the URL of the backend endpoint we want to hit inside a fetchReimbursements(providerId) function. This function defines our request and also passes it our authentication token.

**Setting up what we want our app to do with the request response**

In our store folder, we're going to create a folder called reimbursements and create two files reimbursements-actions.js and reimbursements-reducers.js within it.

Now that we have a function that makes the request from our previous step, we need to define an action that actually calls it. In our actions file, we define an action called fetchReimbursements and give it request, success and failure constants: FETCH_REIMBURSEMENTS_REQUEST, FETCH_REIMBURSEMENTS_SUCCESS, FETCH_REIMBURSEMENTS_FAILURE. These are the constants that will be passed into our reducer, the function that defines what we want to do with the data from our request's response.

In this case, we simply store the reimbursements in our global state. See the api-middleware.js file to see how our request, success and failure actions work.

