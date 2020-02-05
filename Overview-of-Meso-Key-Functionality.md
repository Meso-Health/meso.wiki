### **Overview of Meso Key Functionality**

Updated 9.27.19

This document is organized into sections based on the key functionalities provided by the Meso software platform. Each section contains relevant information to help the reader navigate and understand the codebase as it pertains to the functionality being described. The goal of this document is to help developers maintain and improve the Meso software platform as they are tasked with maintaining and expanding the existing functionality

**Identification**

Occurs in: Web App, Claims Submission Android App

Identification involves searching for a *member* record and creating an *identification_event* record associated with that *member*. If the *member* is not found, for example during a network outage, the user enters a manual flow and a placeholder *member* record will be created to hold the relevant member information. This placeholder will not have a *household* record or enrollment information, and will not appear in any future searches.

Hospitals collect additional fields during the *identification* workflow that we actually store on an *encounter *instead. As a result, if a user is using the React Web App (hospital identification is assumed) or Claims Submission Android App as a hospital user, then an *encounter* record is also created when a member is checked in to store this additional info. The *encounter* has a *submission_state* value of *started*. The *started* state indicates that this record has not yet been fully prepared and contains only partial claim data. The React Web App uses and sets *submission_state *on *encounters*, but the Claims Submission Android App doesn’t yet use *submission_state*, so any *encounters* it submits will have *submission_state* set in the backend. (Improvement: include the *submission_state* in the Android App to make both paths work the same).

Created *identification_events* are initially in an open state and will appear in the list. They can either be dismissed or have their associated *encounter* prepared. See the [Claim Preparation](#bookmark=kix.rc4rja5pc3ma) section for more details on preparing encounters.

Identification Workflow Summary

<table>
  <tr>
    <td></td>
    <td>Web App
(hospital identification assumed)</td>
    <td>Claims Submission Android App
(hospital user)</td>
    <td>Claims Submission Android App
(clinic user)</td>
  </tr>
  <tr>
    <td>identification created?</td>
    <td>yes</td>
    <td>yes</td>
    <td>yes</td>
  </tr>
  <tr>
    <td>encounter created?</td>
    <td>yes</td>
    <td>yes</td>
    <td>no</td>
  </tr>
  <tr>
    <td>encounter has submission_state: started?</td>
    <td>yes</td>
    <td>no, set in backend</td>
    <td>N/A</td>
  </tr>
</table>


**Claims Submission**

Occurs in: Web App, Claims Submission Android App

Claims submission is the act of facility users preparing a claim to be adjudicated by claims reviewers at a branch office. It includes [Claims Preparation](#bookmark=kix.rc4rja5pc3ma) and [Provider Admin Review](#bookmark=kix.20ddk7t8y4k). 

We currently use *encounter* records to represent claims. When claims are first submitted, they have a single *encounter* record. Each time a claim is revised, a new *encounter* is created with updated claim information. The old *encounter* is made to point at the new one, forming a chain. In this way an *encounter* record acts as a snapshot of the state of the claim at a point in time. Together the chain of *encounter* records show the full history of the claim, and the last record in the chain shows the current state.

An *encounter* has a *submission_state* field to track its submission progress. There are 4 possible states:

* *started*: This indicates that an encounter is incomplete and has yet to be fully prepared. In hospitals, this is the starting state for encounters; *started* encounters are automatically created with a few fields during *identification* by a card room user.

* *prepared*: This indicates that an encounter has been completed with all required details and is ready for a provider admin to review.

* *needs_revision*: This indicates that a provider admin has reviewed an encounter and decided that it requires edits before being submitted for adjudication. At this point it will go back to the claims preparer. Once the claims preparer makes the necessary edits, it will enter the *prepared* state again.

* *submitted*: This indicates that the claim has been approved by the provider admin and was submitted for adjudication. Marking an *encounter* as *submitted* automatically sets the *[adjudication_stat*e](#bookmark=kix.20ddk7t8y4k) to *pending* review (exception: if the encounter is for an out-of-pool member, it will be marked as *external* instead).

Currently, claims submission takes different paths in the Web App (designed for online-first hospital workflows) and Claims Submission Android Apps (designed for offline-first clinic workflows). Firstly, *started* encounters are never created for clinic workflows; encounters are always prepared at once, so they will always start with a state of *prepared*. Secondly, because the Claims Submission Android App is designed to be offline-first and switching users requires internet (due to constraints around offline authentication), facilities that use the Claims Submission Android App will likely have multiple users using a single login on a single device. As a result, if a provider admin decides that the *encounter* needs changes, they will edit it themselves instead of marking it as *needs_revision* to go back to the claims preparer. For the Web App on the other hand, facility users are expected to use different logins and potentially access the app across different devices. Therefore, this workflow can take full advantage of the different submission states.

Example claim submission lifecycle for a clinic:

1. A claim is prepared by a submission worker. A single *encounter* record is created in the *prepared* state.

2. The claim is reviewed by a provider admin. If there are changes that need to be made, the edits will occur in-place. The provider admin then approves the claim for submission, setting the *encounter* to be *submitted* and ready for adjudication.

Example claim submission lifecycle for a hospital:

1. Patient is checked-in, creating an *identification* and *encounter* in the *started* state.

2. The claim is prepared by a submission worker. The *started* *encounter* is updated with the necessary info and set to *prepared *for the provider admin to review.

3. The claim is reviewed by a provider admin. There are edits that need to be made, so they mark it as *needs_revision* for the submission worker to revise.

4. The claim is revised by the submission worker. This sets the *encounter* to *prepared* again for the payer admin to review.

5. The payer admin approves the claim for submission, setting the *encounter* to *submitted* and ready for adjudication.

**Claim Preparation**

Claim preparation begins with a user attempting to locate an open *identification_event* record (created in [Identification](#bookmark=kix.ysvpo8cv3ulk)). If one is not found, such as during a network outage, then the user enters a manual flow and creates a duplicate *identification_event* record and a placeholder *member *record to hold the relevant information. The duplicate *identification_event *functions the same as the original *identification_event*, but might be cleaned up through [reconciliation](https://github.com/Meso-Health/meso/wiki/Meso-Backend-Architecture). The placeholder *member* will not have a *household* record or enrollment information, and will not appear in any future searches.

After the user has entered the claim information, if the user is using the React Web App, the existing *started* *encounter* record is updated with that information and the *encounter* record’s *submission_state* value will be assigned to *prepared*. If the Web App is offline or is not showing an *identification*, the submission worker can manually re-identify the patient, which creates a duplicate *identification* and a new *prepared* *encounter* to be reconciled later. If the user is using the Claims Submission Android App, a new *prepared* *encounter* record is created with all the relevant claim information.

Claim Preparation Workflow Summary

<table>
  <tr>
    <td></td>
    <td>Web App
(online)</td>
    <td>Web App
(offline or can’t find)</td>
    <td>Claims Submission Android App
(clinic user)</td>
    <td>Claims Submission Android App
(hospital user)</td>
  </tr>
  <tr>
    <td>identification</td>
    <td>-</td>
    <td>duplicate identification created (to be reconciled)</td>
    <td>-</td>
    <td>N/A
(hospital user can’t access claims preparation workflow)</td>
  </tr>
  <tr>
    <td>encounter</td>
    <td>existing started encounter is filled in and marked as prepared</td>
    <td>new encounter is created with some submission_state: prepared (to be reconciled)</td>
    <td>new encounter is created, submission_state is set to prepared when it hits the backend</td>
    <td>N/A
(hospital user can’t access claims preparation workflow)</td>
  </tr>
</table>


In addition to the root *encounter* record, claim information is represented through associated *encounter_item*, *diagnosis*, and *billable* records. Changes to line item prices are modeled through *price_schedule* records.

For more information refer to the [Meso Progressive Web App](https://github.com/Meso-Health/meso/wiki/Meso-Progressive-Web-Application) and the [Meso Offline First Architecture](https://github.com/Meso-Health/meso/wiki/Meso-Offline-First-Architecture).  

**Provider Admin Review**

*Encounter* records that have been prepared will appear in the list of claims pending provider admin approval. 

As mentioned above, in the Claims Submission Android App, if the provider admin decides that the record needs changes then the record is selected and it enters the [Claim Preparation](#bookmark=kix.rc4rja5pc3ma) flow. The claim information is then updated directly. When the provider admin is satisfied with the claim they can submit it. This will assign the *adjudication_state* a value of *pending *and when it syncs, it will be assigned an *submission_state* of *submitted.*.

In the React Web App, a provider admin can return a started claim to be revised by the claims preparer. In this case the *submission_state* will be assigned a value of *needs_revision* and send it back to the [Claim Preparation](#bookmark=kix.rc4rja5pc3ma) flow. If the provider admin chooses to submit the claim, it will assign the *submission_state* a value of *submitted* and assign the *adjudication_state* a value of *pending*.

If the user is using the Claims Submission Android App, the *encounter* record will now be synced at the next opportunity. Since the app is offline-first it can store *encounters* that are not yet fully ready for adjudication locally until they are fully prepared. In the React Web App the *encounters* are synced to the backend at every step (except in cases of PWA caching), and must track their state using *submission_state*.

**Adjudication**

Occurs in: Web App

Adjudication is the act a claims reviewer takes to mark a claim after reviewing it. It is tracked by the *adjudication_state* field on *encounter*. There are six possible states:

* *pending*: This indicates that a claim is pending adjudication. Generally claims reach this state by being submitted or revised.

* *returned*: This indicates that a claim reviewer has found an issue with the claim and is returning it to the facility for edits. These claims cannot be edited in the adjudication workflows. They will go through the [Claim Preparation](#bookmark=kix.rc4rja5pc3ma) flow again after being selected from a returned claims list.

* *revised*: This indicates that a facility has updated the claim. An *encounter* with this state should always a point to a newer *encounter* record that reflects those updates. An *encounter* with this state should never be edited.

* *approved*: This indicates that the claim reviewer has approved this claim for [Reimbursement](#bookmark=kix.wp4d3lib1rjy). This indicates the end of an *encounter* chain. 

* *rejected*: This indicates that the claim reviewer has rejected this claim for reimbursement. Like *approved*, this also indicates the end of an *encounter* chain. 

* *external*: This indicates that the claim corresponds to a member outside the pool and should not be adjudicated through the Meso software platform.

Below is an example claim adjudication lifecycle:

1. A claim is submitted by a facility. There is a single *encounter* record in the *pending* state.

2. The claim is returned by an adjudicator. The *encounter* record is set to the *returned* state, which will allow it to be fetched by the facility for revision.

3. The claim is revised (this may involve multiple iterations through submission states) by the facility. There are now two *encounter* records with the same claim ID: the original which is now in the *revised* state, and the new record which is in the *pending* state.

4. The claim is returned and revised a second time. There are now three *encounter* records: two are in the *revised* state and one is in the *pending* state. Each one points to the next in the order it was made, and the last in the chain is the pending *encounter*.

5. The claim is approved by an adjudicator. There are three *encounter* records with the same claim ID: two are in the *revised* state and the final one in the chain is in the *approved* state.

Note that while the adjudication flow creates new encounters to track history, the submission flow does not. All submission state changes are performed directly on the relevant *encounter* record.

The adjudication flow also involves sophisticated searching and filtering logic to show the appropriate claims. Each time the filtering is changed the list must be updated from the backend. This is because the claims list is too large to be fetched and stored in the browser's memory. 

**Reimbursement**

Occurs in: Web App

The claims reimbursement workflow is located in the React Web App but it populates its statistics with calls to the Rails Backend. The statistics for creating new reimbursements are gathered by organizing approved claims by associated provider within a date range. Each change to these filter values will trigger a new call to the Rails Backend because the list of approved claims may be too large to transfer over challenging network conditions. 

When a new reimbursement is created this generates a new *reimbursement* record and updates the relevant approved *encounter* records to point to this record. Note that only the most recent, approved *encounter* in the chain is updated; earlier *encounters* in the chain will never have their *reimbursement_id* field updated.

When a reimbursement is completed, that *reimbursement* record is updated to include the relevant financial details.  A note that the actual payment happens outside of this app, but we do require tracking the payment information in order to complete the reimbursement.

**Enrolling a Household**

Occurs in: Enrollment Android App

In our data modelling, a *household* represents a group of *members*. A *member* is a single person and can be either the head of household or the beneficiaries. The head of household has *relationship_to_head* as "SELF".

When a *household* is enrolled, the following records are created locally on the enrollment android app, then uploaded to server when there is internet.

* 1 **Household**

* For each person in the household:

    * 1 **Member**

    * 1 **MemberEnrollmentRecord**

        * **enrollment_period** will be set to the current enrollment period

* 1 **HouseholdEnrollmentRecord**

    * The **renewed** field is **false**, indicating that this was an original enrollment, not a renewal.

    * **enrollment_period** will be set to the current enrollment period

* MembershipPayment if applicable

    * This contains payment info, such as breakdown of all the fees (enrollment, additional beneficiaries, card replacement, other, etc), and the receipt number.

For the exact logic, refer to these use cases on the enrollment app:

* domain/usecases/EnrollMemberUseCase.kt

* domain/usecases/EnrollHouseholdUseCase.kt

**Renewing a Household**

Occurs in: Enrollment Android App

When a household is renewed, the following records are created locally on the enrollment android app, then uploaded to server when there is internet.

* 1 HouseholdEnrollmentRecord

    * The **renewed** field is **true**, indicating that this was a renewal, not an original enrollment.

    * **enrollment_period** will be set to the current enrollment period

* MembershipPayment if applicable

    * This contains payment info, such as breakdown of all the fees (enrollment, additional beneficiaries, card replacement, other, etc), and the receipt number.

* For each additional beneficiary added during the renewal process:

    * 1 **Member**

    * 1 **MemberEnrollmentRecord**

        * **enrollment_period** will be set to the current enrollment period

When household is renewed and their paying status switched from either indigent to paying or paying to indigent, a new set of member / household / member enrollment record / household enrollment records will be created. The logic for this lives in the enrollment android application, specifically this use case: 

* domain/usecases/RenewHouseholdUseCase.kt

When those records are uploaded / synced to the backend, those members will be re-assigned new membership numbers based on their new status.

**Reporting**

Occurs in: Web App

Our platform supports generating a number of reports for each of the functional areas mentioned above. Because most reports require returning or analyzing a large quantity of data, they are generated by the backend server and returned to frontend clients in csv format. Currently, all exported reports are accessed through the web app. The data for various pages on the web app, such as claim tables and individual reimbursements, can be exported as reports. Summary statistics pages are also available throughout all three client apps.

**Admin Panel**

Occurs in: Admin Panel Web App

A system_admin role has access to the admin panel.


The admin panel provides a quick way to Create/Read/Update/Delete key records like the ones shown above. Important functions include creating users and enrollment periods and card batches, adjusting fees and adjudication limits, as well as bulk-importing records like billables and price schedules.

For more technical documentation, see the [Meso Backend Architecture](https://github.com/Meso-Health/meso/wiki/Meso-Backend-Architecture).

**Pilot Regions**

In the [Admin Panel](#bookmark=kix.5b5qo88liimh) pilot regions can be set. Whenever a claim is synced from a client to the backend, a service is run to check if that claim corresponds to a member within the current pilot regions or if it is external. The code for this service can be found in Rails Backend `app/services/encounter_pool_filter_service.rb`.

The logic checks that at least one geographic code in the membership number of the *member* record corresponds to an *administative_division* record in the *pilot_regions* table. We have to use the geography encoded into the membership number rather than the associated *administative_division *record for the member because an external member will, by definition, not exist in the system. The member would have been manually created as a placeholder member, which means it would not have an associated *administrative_division*. 

