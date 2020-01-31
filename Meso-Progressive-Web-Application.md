## **Meso Progressive Web Application (PWA) **

Updated 9.23.19

## **Introduction **

### The web app is utilizing a progressive web application (PWA) to support offline functionality for certain pages of the site. The three core functional advantages that a PWA offers the site are:

1. Loading the core pages without needing to hit the server

2. Storing data, such as diagnosis lists, that is necessary in order to interact with offline capable pages

3. Storing records, such as prepared claims, that are created in offline workflows until they can be synced to the server

### These functions **allow the web app to support offline-first workflows** that enable users to work seamlessly through poor quality or intermittent network conditions.

### **Overview **

### Using the PWA, the site supports offline submission of claims, both in cases of linkage to cached identifications and in cases of manual claims preparation. This is the **_only_** workflow that has been built and tested to ensure it works fully offline.

### Since the 'frame' of the website is loaded and persisted, other 'online-only' pages will be able to load. However, while the site remains offline, no actions will be able to be taken on these pages and data that is loaded will become stale or may be incomplete.

### The first time the site is loaded, the billables and diagnosis will be synced and stored for offline use. At this point, offline claims submission will be available to the user. The offline workflow is identical to the online flow up to the point where the data would normally be saved to the backend server. From here, it is simply stored locally and the user is free to continue working. The site will then sync any unsynced claims to the backend once it is online again.

### After claims have been submitted through the offline flow and before they have synced with the backend they are available for export. Two different exports of the claims will download. First is a human readable JSON blob containing the unsynced data that has been stored locally. Second is a computer readable JSON blob meant for direct import into the backend.

### **Redux-persist**

### Redux-persist ([https://github.com/rt2zz/redux-persist](https://github.com/rt2zz/redux-persist)) is an add-on to our redux store that allows us to persist data across sessions (a requirement for offline approach). Each reducer we wish to persist has a definition of the data that we would like to store and rehydrates (loads back into the redux store) at the beginning of the next session. Additionally, we can 'blacklist' certain models so that they will never be persisted. A good example of something that should be blacklisted ([https://github.com/rt2zz/redux-persist#blacklist--whitelist](https://github.com/rt2zz/redux-persist#blacklist--whitelist)) is a loading state since this is specific to when we are fetching / loading data from the backend.

### Because data for different users and especially different providers should be kept separate, we make sure to purge any persisted data when a user logs out. This means a persisted store is only relevant for a new session of the same authenticated user. At the time of logout, we warn a user if there is unsynced data (which would be lost) and give them the option to export it before logging out.

### If at any point there is an update to how data is stored in the redux store, a migration ([https://github.com/rt2zz/redux-persist#migrations](https://github.com/rt2zz/redux-persist#migrations)) will need to be written so that any data persisted can still be rehydrated into the new structure of the store.

### The following redux stores are being persisted for use offline: 

* diagnoses 

* deltas 

* billables 

* priceSchedules 

* encounters 

* members 

* identificationEvents 

* providers

### redux-persist only defines how / what we are persisting, but it still requires a location for that data to be stored. For this we are using localforage ([https://localforage.github.io/localForage/](https://localforage.github.io/localForage/))

### **Service Worker**

### A service worker is what handles caching the assets needed to load the site offline. This is all static assets from images, icons, and also the frame of the website (html + css). The service worker has its own lifecycle management to update the site when changes have occurred (and there is connection) and deprecate the old version of the site. In react, the service worker is 'opt-in' so it is not available by default and needs to be registered within the app code for the site to function offline.

### **More information about PWAs and Service workers: **

### General PWA: ([https://developers.google.com/web/progressive-web-apps/](https://developers.google.com/web/progressive-web-apps/)) 

### React-specific PWA: ([https://create-react-app.dev/docs/making-a-progressive-web-app](https://create-react-app.dev/docs/making-a-progressive-web-app))

### **Offline Workflow Status Page **

### For users that have access to an offline workflow there is a *status page* ([status-view.js](https://github.com/clintonhealthaccess/etnhis-frontend/blob/master/src/views/status-view.js)) which shows the current status of the data that must be downloaded in order to submit a claim offline (diagnosis, billables). It also shows the status of any of the data that has been created while offline (claims, price schedule, members, id events) and when the app was last successful in syncing back to the server.

