## **Meso Offline-First Architecture**

Updated 9.23.19 

**Why offline first?**

* The platform works in places with frequent internet connectivity outages. 

* Better user experience - user interactions do not need to rely on a network request. This is especially useful in low resource settings. 

In the platform, there are three applications that have offline-first capabilities:

* Enrollment android application

* Member identification/claims submission android application

* Claims preparation web application

**Key Terms**

Offline-first

* This means that the user can do most of the functionality they need to do (i.e. check in members, prepare claims, enroll members, etc) without needing access to the internet at all times. 

* When connectivity is available, data is fetched, synced, and pushed between the server and the client.

Syncing / Uploading

* When data from a client is sent to the server.

Fetching / Downloading

* When a client fetches data from the server

**General mobile application architecture**

* Logging in:

    * For security reasons, we do not support offline authentication. A user must have internet in order to log in. Once they have done so, they stay logged in.

* When a claim is created, or a member is enrolled, that record persists locally in the database of the client (i.e. for android, it’s android room, for web it’s in the redux persist store)

    * In addition, a delta record is created in order to keep track of which records need to be uploaded to the server.

    * Once that record is uploaded, the delta record is marked as "synced", meaning no further action is needed.

* If there is internet, there are two services that run every 15 minutes. The user can also trigger these manually by clicking the "sync now" button.

    * FetchService: Fetch data from the server and save that locally in the phone’s database if internet is available.

        * For the enrollment app, this would be downloading:

            * enrollment periods, households, members, household/member enrollment records, administrative divisions, etc

        * For the clinic app, this would be downloading:

            * members, billables, diagnoses, photos, price schedules, etc

        * In order for fetching to not clobber locally unsynced changes, we are very careful with not upserting records that have an unsynced delta.

            * For example, if we made a local change to a member, and we fetch members from backend, we will not overwrite the member that’s local to the device if it has a delta showing it hasn’t been synced.

    * SyncService: Upload any data that was created locally on the phone if internet is available.

        * For the enrollment app, this would be uploaded if created locally:

            * members, households, membership payments, household/member enrollment records, photos, etc

        * For the clinic app, this would be uploaded if created locally:

            * members, identification_events, encounters, price schedules, photos, etc

* Deltas table

    * The purpose of the `deltas` table is to keep track of which records are synced and which records need syncing. Every time we save a new member or household to local DB on the android device, we will persist a `Delta` with action `ADD` pointing to that newly created record. Everytime we edit a member or a household, we will persist a `Delta` with action `EDIT` pointing to the edited record, as well as keep a list of fields that have been modified.

    * The SyncService uses this table in order to figure out for which records whether to make a POST or PATCH request. Once the POST or PATCH request is successful, the delta will be marked as "synced", meaning no further upload action needs to be done.

    * The deltas table has the following fields:

<table>
  <tr>
    <td>id</td>
    <td>primary key</td>
  </tr>
  <tr>
    <td>modelId</td>
    <td>ID of the record that needs to be synced.</td>
  </tr>
  <tr>
    <td>modelName</td>
    <td>Name of the model (i.e. ‘encounter’, ‘member’)</td>
  </tr>
  <tr>
    <td>synced</td>
    <td>true or false. 
True means the record has been synced. 
False means the record still needs to be synced.</td>
  </tr>
  <tr>
    <td>field</td>
    <td>This refers to which field has been edited on the record that needs to be synced. </td>
  </tr>
  <tr>
    <td>action</td>
    <td>ADD or EDIT.
EDIT means the sync service will make a PATCH request.
ADD means the sync service will make a POST request.</td>
  </tr>
</table>


**Example: Member Editing on the Enrollment Android App**

To make this clear, let’s go through an example. For the enrollment app, one use case is to enroll a member. 

<table>
  <tr>
    <td>What the user does</td>
    <td>What happens behind the scenes</td>
  </tr>
  <tr>
    <td>User logs in to the enrollment app</td>
    <td>POST /authentication_token
User token is stored on the device under shared preferences.

Fetch service is automatically kicked off to fetch any dependent data. 
GET /enrollment_records
GET /administrative_divisions
...etc</td>
  </tr>
  <tr>
    <td>User adds a new beneficiary to an existing household</td>
    <td>The following records are persisted in the android DB:
Member
Delta (which has a modelId pointing to that member)</td>
  </tr>
  <tr>
    <td>User edits a member’s full name</td>
    <td>The following records are persisted in the android DB:
Member model is updated
Delta
action: EDIT
field: fullName</td>
  </tr>
  <tr>
    <td>User manually presses the button "sync now" (or automatically every 15 minutes for android)

For claims preparation on the web, syncing will happen everytime a claims preparer loads the /submission tab.</td>
    <td>For the newly enrolled member:
POST /member
If the POST request is successful, the delta is marked as synced = true.

For the edited member:
PATCH /member { id: id, fullName: “new full name” }
If the PATCH request is successful, the delta is marked as synced = true.</td>
  </tr>
</table>


Benefits of this architecture:

* In the first version of our clinic app, we initially put synced fields in the models themselves, i.e. synced was a field that lived in Member and Encounter models. However, that caused the model to handle too many different layers. As a result, we decided to pull out that information to a different table, allowing any record to be created/edited and queued up for syncing without changing the fields on Member / Encounter / etc.

**Reference to files   **                                                                                                               

For web:

* [https://github.com/meso-health/meso-web/blob/master/src/store/upload/upload-actions.js](https://github.com/meso-health/meso-web/blob/master/src/store/upload/upload-actions.js)

For enrollment app:

* [https://github.com/meso-health/meso-enrollment/blob/master/app/src/main/java/org/watsi/enrollment/services/SyncDataService.kt](https://github.com/meso-health/meso-enrollment/blob/master/app/src/main/java/org/watsi/enrollment/services/SyncDataService.kt)

* [https://github.com/meso-health/meso-enrollment/blob/master/app/src/main/java/org/watsi/enrollment/services/SyncPhotosService.kt](https://github.com/meso-health/meso-enrollment/blob/master/app/src/main/java/org/watsi/enrollment/services/SyncPhotosService.kt)

For clinic app:

* [https://github.com/meso-health/meso-enrollment/blob/master/app/src/demo/java/org/watsi/uhp/services/SyncDataService.kt](https://github.com/meso-health/meso-enrollment/blob/master/app/src/ethiopia/java/org/watsi/uhp/services/SyncDataService.kt)

* [https://github.com/meso-health/meso-enrollment/blob/master/app/src/demo/java/org/watsi/uhp/services/SyncPhotosService.kt](https://github.com/meso-health/meso-enrollment/blob/master/app/src/ethiopia/java/org/watsi/uhp/services/SyncPhotosService.kt)

Schema for deltas table:

* [https://github.com/meso-health/meso-enrollment/blob/master/device/src/main/java/org/watsi/enrollment/device/db/models/DeltaModel.kt](https://github.com/meso-health/meso-enrollment/blob/master/device/src/main/java/org/watsi/enrollment/device/db/models/DeltaModel.kt)

* [https://github.com/meso-health/meso-enrollment/blob/master/device/src/main/java/org/watsi/device/db/models/DeltaModel.kt](https://github.com/meso-health/meso-enrollment/blob/master/device/src/main/java/org/watsi/device/db/models/DeltaModel.kt)

This architecture is mostly inspired from a series of blog posts by trello 

* [https://tech.trello.com/sync-architecture/](https://tech.trello.com/sync-architecture/)

* [http://tech.trello.com/syncing-changes/](http://tech.trello.com/syncing-changes/)

* [http://tech.trello.com/sync-failure-handling/](http://tech.trello.com/sync-failure-handling/)

* [http://tech.trello.com/sync-offline-attachments/](http://tech.trello.com/sync-offline-attachments/)

* [http://tech.trello.com/sync-downloads/](http://tech.trello.com/sync-downloads/)

* [http://tech.trello.com/sync-indicators/](http://tech.trello.com/sync-indicators/)

