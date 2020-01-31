# **Meso API Documentation**

Updated 9.27.19

* * *


## Authentication

### **POST /authentication_token - Creating an authentication token**

You can create a token for any User. The only required data is a header with the username and password encoded in an HTTP Basic Authentication header (Authorization: Basic <base64_encode('username:password')>).

**Authorization:** Basic

**Response: 201 Created**, with JSON hash:

* token: the token to use in token authenticated endpoints

* expires_at: when the token expires; defaults to 2 weeks from creation

* user: hash with details about who you just logged in as

* * *


### **GET /authentication_token - Verifying an authentication token**

Use to verify if a token is still valid, and who the token was authenticated for.

**Authorization:** Token

**Response: 200 OK**, with JSON hash:

* expires_at: when the token expires; defaults to 2 weeks from creation

* user: hash with details about who you just logged in as

* * *


### **DELETE /authentication_token - Revokes an authentication token**

Revokes an authentication token so it can no longer be used; this request becomes the last time the token was used successfully.

**Authorization:** Token

**Response: 204 No content**, indicating a successful token revocation.

* * *


## **Encounters**

### **PATCH /encounters/:id - Update an encounter with images of forms**

Update an encounter. This endpoint only supports data as Content-Type: multipart/form-data.

**Authorization:** Token

**Path parameters:**

* id: UUID of the Encounter

**Request body**, encoded in multipart/form-data:

* forms: *(optional)* an array of images of the encounter forms; duplicate images will be ignored

**Response: 200 OK**, with JSON hash:

* id: UUID of the Encounter

* provider_id: ID of the Provider this encounter occurred at

* member_id: UUID of the Member that received the services

* identification_event_id: UUID of the IdentificationEvent that established who the member is

* claim_id: the ID of the first encounter model created for this claim. All subsequent resubmissions will have the same claim ID

* user_id: ID of the User that created this record

* occurred_at: the timestamp when the encounter was recorded

* backdated_occurred_at: whether the encounter was entered after the fact, so the occurred_at value was manually backdated to when the encounter was thought to have occurred

* prepared_at: the timestamp at which the claim was prepared (before submission to the branch)

* submitted_at: the timestamp at which the claim was submitted to the branch

* submission_state: submission state, one of:

    * started — has been started

    * prepared — has finished being prepared, waiting for facility head approval to be submitted

    * submitted — has been submitted to the branch

    * needs_revision — facility head has not approved for submission and needs to be revised

* adjudication_state: adjudication state, one of:

    * pending — has not been adjudicated yet

    * approved — has been approved by branch for reimbursal

    * returned — has been returned to provider for resubmission

    * revised — has been revised by provider and a new encounter has been submitted

    * rejected — has been rejected by branch

    * external — coming from outside coverage area, not to be adjudicated

* adjudicator_id: ID of the User that adjudicated the encounter

* adjudicated_at: the timestamp at which adjudication occurred

* adjudication_reason: if the encounter was adjudicated as returned/rejected, this field will contain reason why the branch returned/rejected it

* adjudication_reason_category: the higher level reason category of why encounter was returned/rejected, populated in app with dropdown selection

* adjudication_comment: if the encounter was adjudicated as returned/rejected and the provider would like to provide an additional comment as to why, the comment will be on this field

* revised_encounter_id: if a encounter was returned and then was resubmitted by the provider, this field will contain the ID of the new encounter that was resubmitted

* resubmitted: boolean that returns if true if a newer resubmitted encounter exists

* submitter_name: name of the User that submitted the encounter

* adjudicator_name: name of the User that adjudicated the encounter

* auditor_name: name of the Auditor that submitted the encounter

* visit_type: string field that describes the type of visit (eg: inpatient, outpatient etc.)

* discharge_date: date at which patient was discharged

* visit_reason: reason for visit

* inbound_referral_date: if the patient was a referral, this field contains the date at which referral occurred

* patient_outcome: the outcome of the patient's visit

* provider_comment: a comment that provider would like to send along with an encounter to the branch

* price: the cost of the total encounter

* member_unconfirmed: boolean that returns true if the member is not currently enrolled

* member_inactive_at_time_of_service: boolean that returns true if the member was inactive at the time of the visit

* inbound_referral_unlinked: boolean that returns true if the patient was a referral but there is no referral attached in our system

* lower_bypass_fee_override: boolean that returns true if the bypass fee is being overridden with a custom amount

* encounter_items: an array of JSON hashes detailing the individual drugs/labs/services the member received, with keys:

    * id: UUID of the EncounterItem

    * encounter_id: UUID of the Encounter this item is associated with

    * quantity: how many units of the billable was performed or used, e.g. number of pills given

    * price_schedule_id: UUID of the PriceSchedule — this contains the current price of the encounter item; the hydrated version is provided in the price_schedules key (see below)

    * price_schedule_issued: boolean that returns true if the price of the encounter item was updated to a new price schedule (the price of the drug/lab/service was updated)

    * stockout: boolean that returns true if encounter item was marked as a stockout

    * lab_result: attached lab result hash with keys:

        * id: UUID of lab result

        * result: result of lab result

* price_schedules: an array of JSON hashes containing the PriceSchedule objects referenced by encounter_items above, with keys:

    * id: UUID of price schedule

    * price: price of price schedule

    * issued_at: timestamp of when the price schedule was created

    * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

    * provider_id: UUID of the provider this price schedule is for

    * previous_price_schedule_id: UUID of the PriceSchedule object that was issued before this

* billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

    * id: UUID of the Billable

    * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

    * name: the name of the activity or product

    * composition: the form the product took, such as capsule or cream or fluid; Since activities, and not all products, have compositions, this value can be null.

    * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

    * requires_lab_result: boolean that returns true if the dispensing of this billable depends on a mandatory lab result

    * active: whether it is possible to submit an encounter with this billable

    * reviewed: whether this billable has been reviewed

    * accounting_group: accounting category that this billable falls under

* referrals: an array of JSON hashes detailing the referral(s), with keys:

    * id: UUID of the Referral

    * encounter_id: UUID of the encounter it is attached to

    * sending_facility: name of the facility that requested/created the referral

    * receiving_encounter_id: UUID of encounter that this referral led to

    * receiving_facility: facility that referral is referring patient to

    * reason: reason for referral

    * date: date of referral

* diagnosis_ids: array of IDs of diagnoses from encounter

* diagnoses: hydrated Diagnosis objects corresponding to the IDs above, with keys:

    * id: ID of diagnosis

    * description: description of diagnosis

    * search_aliases: optional aliases for the same diagnosis

    * active: boolean that returns true if diagnosis is active and selectable

* auditor_id: UUID of User that marked encounter for audit

* audited_at: timestamp at which the encounter was marked for audit

* reimbursement_id: UUID of Reimbursement object that contains details of reimbursement of claim

* reimbursement_created_at: timestamp at which Reimbursement was created

* reimbursement_completed_at: timestamp at which Reimbursement was completed (marked as paid)

* custom_reimbursal_amount: optional custom price of claim that overrides total price of all encounter items

* form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

### **GET /encounters - Get all encounters**

Dumps all the encounters created so far. Not an endpoint we use anymore. See GET claims instead

**Authorization:** Token

**Response: 200 OK**, with JSON array of hashes, each including:

* id: UUID of the Encounter

* provider_id: ID of the Provider this encounter occurred at

* member_id: UUID of the Member that received the services

* identification_event_id: UUID of the IdentificationEvent that established who the member is

* claim_id: the ID of the first encounter model created for this claim. All subsequent resubmissions will have the same claim ID

* user_id: ID of the User that created this record

* occurred_at: the timestamp when the encounter was recorded

* backdated_occurred_at: whether the encounter was entered after the fact, so the occurred_at value was manually backdated to when the encounter was thought to have occurred

* prepared_at: the timestamp at which the claim was prepared (before submission to the branch)

* submitted_at: the timestamp at which the claim was submitted to the branch

* submission_state: submission state, one of:

    * started — has been started

    * prepared — has finished being prepared, waiting for facility head approval to be submitted

    * submitted — has been submitted to the branch

    * needs_revision — facility head has not approved for submission and needs to be revised

* adjudication_state: adjudication state, one of:

    * pending — has not been adjudicated yet

    * approved — has been approved by branch for reimbursal

    * returned — has been returned to provider for resubmission

    * revised — has been revised by provider and a new encounter has been submitted

    * rejected — has been rejected by branch

    * external — coming from outside coverage area, not to be adjudicated

* adjudicator_id: ID of the User that adjudicated the encounter

* adjudicated_at: the timestamp at which adjudication occurred

* adjudication_reason: if the encounter was adjudicated as returned/rejected, this field will contain reason why the branch returned/rejected it

* adjudication_reason_category: the higher level reason category of why encounter was returned/rejected, populated in app with dropdown selection

* adjudication_comment: if the encounter was adjudicated as returned/rejected and the provider would like to provide an additional comment as to why, the comment will be on this field

* revised_encounter_id: if a encounter was returned and then was resubmitted by the provider, this field will contain the ID of the new encounter that was resubmitted

* resubmitted: boolean that returns if true if a newer resubmitted encounter exists

* submitter_name: name of the User that submitted the encounter

* adjudicator_name: name of the User that adjudicated the encounter

* auditor_name: name of the Auditor that submitted the encounter

* visit_type: string field that describes the type of visit (eg: inpatient, outpatient etc.)

* discharge_date: date at which patient was discharged

* visit_reason: reason for visit

* inbound_referral_date: if the patient was a referral, this field contains the date at which referral occurred

* patient_outcome: the outcome of the patient's visit

* provider_comment: a comment that provider would like to send along with an encounter to the branch

* price: the cost of the total encounter

* member_unconfirmed: boolean that returns true if the member is not currently enrolled

* member_inactive_at_time_of_service: boolean that returns true if the member was inactive at the time of the visit

* inbound_referral_unlinked: boolean that returns true if the patient was a referral but there is no referral attached in our system

* lower_bypass_fee_override: boolean that returns true if the bypass fee is being overridden with a custom amount

* encounter_items: an array of JSON hashes detailing the individual drugs/labs/services the member received, with keys:

    * id: UUID of the EncounterItem

    * encounter_id: UUID of the Encounter this item is associated with

    * quantity: how many units of the billable was performed or used, e.g. number of pills given

    * price_schedule_id: UUID of the PriceSchedule — this contains the current price of the encounter item; the hydrated version is provided in the price_schedules key (see below)

    * price_schedule_issued: boolean that returns true if the price of the encounter item was updated to a new price schedule (the price of the drug/lab/service was updated)

    * stockout: boolean that returns true if encounter item was marked as a stockout

    * lab_result: attached lab result hash with keys:

        * id: UUID of lab result

        * result: result of lab result

* price_schedules: an array of JSON hashes containing the PriceSchedule objects referenced by encounter_items above, with keys:

    * id: UUID of price schedule

    * price: price of price schedule

    * issued_at: timestamp of when the price schedule was created

    * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

    * provider_id: UUID of the provider this price schedule is for

    * previous_price_schedule_id: UUID of the PriceSchedule object that was issued before this

* billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

    * id: UUID of the Billable

    * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

    * name: the name of the activity or product

    * composition: the form the product took, such as capsule or cream or fluid; Since activities, and not all products, have compositions, this value can be null.

    * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

    * requires_lab_result: boolean that returns true if the dispensing of this billable depends on a mandatory lab result

    * active: whether it is possible to submit an encounter with this billable

    * reviewed: whether this billable has been reviewed

    * accounting_group: accounting category that this billable falls under

* referrals: an array of JSON hashes detailing the referral(s), with keys:

    * id: UUID of the Referral

    * encounter_id: UUID of the encounter it is attached to

    * sending_facility: name of the facility that requested/created the referral

    * receiving_encounter_id: UUID of encounter that this referral led to

    * receiving_facility: facility that referral is referring patient to

    * reason: reason for referral

    * date: date of referral

* diagnosis_ids: array of IDs of diagnoses from encounter

* diagnoses: hydrated Diagnosis objects corresponding to the IDs above, with keys:

    * id: ID of diagnosis

    * description: description of diagnosis

    * search_aliases: optional aliases for the same diagnosis

    * active: boolean that returns true if diagnosis is active and selectable

* auditor_id: UUID of User that marked encounter for audit

* audited_at: timestamp at which the encounter was marked for audit

* reimbursement_id: UUID of Reimbursement object that contains details of reimbursement of claim

* reimbursement_created_at: timestamp at which Reimbursement was created

* reimbursement_completed_at: timestamp at which Reimbursement was completed (marked as paid)

* custom_reimbursal_amount: optional custom price of claim that overrides total price of all encounter items

* form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* * *


## **Claims**

### **GET /claims - Get all claims**

### **Notes**

* unless otherwise specified, params are optional and default to nil

* parsable boolean values:

    * 't', 'true', true, '1', 1: true (case insensitive)

    * 'f', 'false', false, '0', 0: false (case insensitive)

    * nil: nil

### **Path params**

pagination params

* limit: how many records to include in a page. defaults to 25. max is 1000.

    * format: integer

* starting_after: which claim to start from (represented by an encoded claim id). will be automatically included in the next_url returned by the server, no need to generate manually)

    * format: encoded claim id

* ending_before: which claim to start before (represented by an encoded claim id). will be automatically included in the prev_url returned by the server, no need to generate manually)

    * format: encoded claim id

* sort: what field and order to sort the claims by. defaults to created_at and ascending order. to flip the sort order to descending , add a - in front (e.g. -created_at )

    * format: string in the following list: [created_at, updated_at, occurred_at, submitted_at, adjudicated_at, claim_id, provider_id, visit_type, reimbursal_amount]

search params

* search_field: field to search claim by

    * format: string in the following list: [claim_id, membership_number]

* search_query: query to search claim by

    * format: string

filter params

* provider_id: filters for claims for a specific provider

    * format: integer

* provider_type: filters for claims for a specific provider type

    * format: string in the list of provider types

* adjudication_state: filters for claims with a specific adjudication state

    * format: string in the following list: [pending, returned, approved, rejected]

* submission_state: filters for claims with a specific submission state. defaults to submitted.

    * format: string in the following list: [started, prepared, submitted, needs_revision]

* returned_to_preparer: special param that allows client to filter for both returned and needs_revision claims (adjudication_state=returned OR submission_state=needs_revision) since we don't otherwise support having "or" operations between filters.

    * format: parsable boolean

* member_admin_division: filters for claims for members under a specific admin division id

    * format: integer

* start_date: filters for claims submitted after a specified date (inclusive)

    * format: parsable date

* end_date: filters for claims submitted up to a specified date (inclusive)

    * format: parsable date

* min_amount: filters for claims with reimbursal amount ≥ specified value

    * format: integer

* max_amount: filters for claims with reimbursal amount ≤ specified value

    * format: integer

* resubmitted: filters for claims that have been resubmitted or not resubmitted

    * format: parsable boolean

* audited: filters for claims that have been audited or not audited

    * format: parsable boolean

* paid: filters for claims that have been resubmitted or not resubmitted

    * format: parsable boolean

* flag: filters for claims with a particular flag

    * format: string in following list: [all, no_flags, unconfirmed_member, inactive_member, unlinked_inbound_referral, bypass_fee_override]

### **Response**

* 200 OK with JSON hash:

    * total: total number of matching claims

    * claim_encounters: all *encounters* for the current page of matching claims

    * next_url: url to grab the next page of claims, if it exists. this includes:

        * all of the params passed for the current request (limit,

        * starting_after cursor pointing to the *last* claim of the current page

    * prev_url: url to grab the previous page of claims, if it exists. this includes:

        * the same limit, provider_id, adjudication_state, resubmitted_only from the current request

        * ending_before cursor pointing to the *first* claim of the current page

### **GET /claims/:encounter_id - Get all encounters that belong to a claim**

Gets all the encounters that belong to a claim including original encounter object and all subsequent resubmission encounter objects, if any.

**Authorization:** Token

**Response: 200 OK**, with JSON hash:

* id: claim ID (UUID of original/first Encounter object of claim)

* last_submitted_at: timestamp of submission of latest encounter in claim

* originally_submitted_at: timestamp of submission of first encounter in claim

* encounters: an array of JSON hashes, each including:

    * id: UUID of the Encounter

    * provider_id: ID of the Provider this encounter occurred at

    * member_id: UUID of the Member that received the services

    * identification_event_id: UUID of the IdentificationEvent that established who the member is

    * claim_id: the ID of the first encounter model created for this claim. All subsequent resubmissions will have the same claim ID

    * user_id: ID of the User that created this record

    * occurred_at: the timestamp when the encounter was recorded

    * backdated_occurred_at: whether the encounter was entered after the fact, so the occurred_at value was manually backdated to when the encounter was thought to have occurred

    * prepared_at: the timestamp at which the claim was prepared (before submission to the branch)

    * submitted_at: the timestamp at which the claim was submitted to the branch

    * submission_state: submission state, one of:

        * started — has been started

        * prepared — has finished being prepared, waiting for facility head approval to be submitted

        * submitted — has been submitted to the branch

        * needs_revision — facility head has not approved for submission and needs to be revised

    * adjudication_state: adjudication state, one of:

        * pending — has not been adjudicated yet

        * approved — has been approved by branch for reimbursal

        * returned — has been returned to provider for resubmission

        * revised — has been revised by provider and a new encounter has been submitted

        * rejected — has been rejected by branch

        * external — coming from outside coverage area, not to be adjudicated

    * adjudicator_id: ID of the User that adjudicated the encounter

    * adjudicated_at: the timestamp at which adjudication occurred

    * adjudication_comment: if the encounter was adjudicated as returned/rejected and the provider would like to provide an additional comment as to why, the comment will be on this field

    * adjudication_reason: if the encounter was adjudicated as returned/rejected, this field will contain reason why the branch returned/rejected it

    * adjudication_reason_category: the higher level reason category of why encounter was returned/rejected, populated in app with dropdown selection

    * revised_encounter_id: if a encounter was returned and then was resubmitted by the provider, this field will contain the ID of the new encounter that was resubmitted

    * resubmitted: boolean that returns if true if a newer resubmitted encounter exists

    * submitter_name: name of the User that submitted the encounter

    * adjudicator_name: name of the User that adjudicated the encounter

    * auditor_name: name of the Auditor that submitted the encounter

    * visit_type: string field that describes the type of visit (eg: inpatient, outpatient etc.)

    * discharge_date: date at which patient was discharged

    * visit_reason: reason for visit

    * inbound_referral_date: if the patient was a referral, this field contains the date at which referral occurred

    * patient_outcome: the outcome of the patient's visit

    * provider_comment: a comment that provider would like to send along with an encounter to the branch

    * price: the cost of the total encounter

    * member_unconfirmed: boolean that returns true if the member is not currently enrolled

    * member_inactive_at_time_of_service: boolean that returns true if the member was inactive at the time of the visit

    * inbound_referral_unlinked: boolean that returns true if the patient was a referral but there is no referral attached in our system

    * lower_bypass_fee_override: boolean that returns true if the bypass fee is being overridden with a custom amount

    * encounter_items: an array of JSON hashes detailing the individual drugs/labs/services the member received, with keys:

        * id: UUID of the EncounterItem

        * encounter_id: UUID of the Encounter this item is associated with

        * quantity: how many units of the billable was performed or used, e.g. number of pills given

        * price_schedule_id: UUID of the PriceSchedule — this contains the current price of the encounter item; the hydrated version is provided in the price_schedules key (see below)

        * price_schedule_issued: boolean that returns true if the price of the encounter item was updated to a new price schedule (the price of the drug/lab/service was updated)

        * stockout: boolean that returns true if encounter item was marked as a stockout

        * lab_result: attached lab result hash with keys:

            * id: UUID of lab result

            * result: result of lab result

    * price_schedules: an array of JSON hashes containing the PriceSchedule objects referenced by encounter_items above, with keys:

        * id: UUID of price schedule

        * price: price of price schedule

        * issued_at: timestamp of when the price schedule was created

        * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

        * provider_id: UUID of the provider this price schedule is for

        * previous_price_schedule_id: UUID of the PriceSchedule object that was issued before this

    * billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

        * id: UUID of the Billable

        * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

        * name: the name of the activity or product

        * composition: the form the product took, such as capsule or cream or fluid; Since activities, and not all products, have compositions, this value can be null.

        * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

        * requires_lab_result: boolean that returns true if the dispensing of this billable depends on a mandatory lab result

        * active: whether it is possible to submit an encounter with this billable

        * reviewed: whether this billable has been reviewed

        * accounting_group: accounting category that this billable falls under

    * referrals: an array of JSON hashes detailing the referral(s), with keys:

        * id: UUID of the Referral

        * encounter_id: UUID of the encounter it is attached to

        * sending_facility: name of the facility that requested/created the referral

        * receiving_encounter_id: UUID of encounter that this referral led to

        * receiving_facility: facility that referral is referring patient to

        * reason: reason for referral

        * date: date of referral

    * diagnosis_ids: array of IDs of diagnoses from encounter

    * diagnoses: hydrated Diagnosis objects corresponding to the IDs above, with keys:

        * id: ID of diagnosis

        * description: description of diagnosis

        * search_aliases: optional aliases for the same diagnosis

        * active: boolean that returns true if diagnosis is active and selectable

    * auditor_id: UUID of User that marked encounter for audit

    * audited_at: timestamp at which the encounter was marked for audit

    * reimbursement_id: UUID of Reimbursement object that contains details of reimbursement of claim

    * reimbursement_created_at: timestamp at which Reimbursement was created

    * reimbursement_completed_at: timestamp at which Reimbursement was completed (marked as paid)

    * custom_reimbursal_amount: optional custom price of claim that overrides total price of all encounter items

    * form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* * *


## **Enrollment Periods**

### **GET /enrollment_periods - Get all enrollment periods for the user’s admin division**

Enrollment periods are periods of time in which members for a specific administrative division can be enrolled.

**Authorization:** Token

**Response: 200 OK**, with JSON array of enrollment period hashes, each including:

* id: ID of enrollment period

* administrative_division_id: ID of administrative division that is being enrolled

* start_date: start date of enrollment

* end_date: end date of enrollment

* coverage_start_date: start date of enrolled members' coverage

* coverage_end_date: end date of enrolled members' coverage

* * *


## **Identification Events**

### **PATCH /identification_events/:id - Update an identification event**

Update whether an identification event is dismissed or not. 

**Authorization:** Token

**Path parameters:**

* id: UUID of the IdentificationEvent

**Request body JSON:**

* dismissed: either true or false; if an identification event is dismissed, that means it will not have a corresponding encounter

**Response: 200 OK**, with JSON hash:

* id: UUID of the IdentificationEvent

* occurred_at: the timestamp when the identification event happened

* provider_id: ID of the Provider this event occurred at

* member_id: UUID of the Member that was attempted to be identified

* user_id: ID of the User that created this record

* search_method: how the referenced member was looked up; valid values are scan_barcode, search_card_id, search_name, search_membership_number, manual entry and through_household

* through_member_id: can be null; if search_method is set to 'through_household', this is the Member's household through which was used to find the referenced member_id; this field is optional

* dismissed: as above

* * *


## **Members**

### **POST /members - Create a member**

Creates a new member on a household, including potentially enrolling them onto a provider. This endpoint supports requests in two formats:

* Content-Type: application/json, for sending just textual information about the member, and

* Content-Type: multipart/form-data, for sending photo, as well as textual fields.

If you want to send both regular text fields and photo fields in one request, use Content-Type: multipart/form-data.

**Note:** This endpoint uses the id, if sent, as an idempotency token for the request. If multiple POST requests are sent with the same UUID as id, it is assumed that the later requests are trying to create the same object again; the object create will be transparently dropped, and the existing object will be returned with a 201 Created status.

**Authorization:** Token

**Request body**, for both Content-Types; all attributes are required unless otherwise specified:

* id: *(optional)* UUID of the new Member; if sent, the new record will take this UUID; otherwise, the server will generate one

* household_id: (optional) UUID of the Household this member belongs to

* enrolled_at: the timestamp this member was enrolled at

* full_name: the full name of the member

* gender: the member's sex assigned at birth; use 'M' or 'F'

* card_id: *(optional)* letters must be in uppercase ("ETH123456", not "eth123456"); sets the membership card assigned to the member

* birthdate: the birthdate for the member; must be sent with birthdate_accuracy

* birthdate_accuracy: the accuracy of the birthdate field for this member; can be Y, M or D, indicating that you can trust the birthdate field down to the year part, the month part, or the day part (i.e. the whole date), respectively

* phone_number: *(optional)* the member's phone number

* preferred_language: *(optional)* the language the member prefers to be contacted in

* preferred_language_other: *(optional)* if preferred_language = other, this field is required, and is the language the member prefers to be contacted in, in free-form text

**Request body**, when Content-Type: multipart/form-data; additionally provide one or both of these parameters for the new member:

* photo: *(optional)* the member's photo

**Response: 201 Created**, with JSON hash:

* id: UUID of the Member

* created_at: the timestamp this record was persisted on the server

* updated_at: should be same as created_at

* enrolled_at: as above

* absentee: true if the member is missing a photo or, if over age 6 or older, has no fingerprints captured; false otherwise

* card_id: as above

* full_name: as above

* gender: as above

* age: most accurate calculation of the member's age; for some members we only have birthdates accurate to the year or month

* birthdate: as above

* birthdate_accuracy: as above

* phone_number: as above

* household_id: as above

* medical_record_number: medical record number of member at provider of User who is creating the member, if User does not belong to a provider, the primary medical_record_number is returned; ; this is an older field meant to support an incremental change towards provider-specific MRNs, so we are trying to move towards using the medical_record_numbers field now 

* medical_record_numbers: a JSON hash with the keys being provider IDs of all the providers the member has visited and the values being their medical record numbers at the corresponding providers

* profession: member's profession; eg: Labourer, Student, etc.

* relationship_to_head: member's relationship to head of household; self if the member is head of household

* archived_at: boolean that returns true if member has been archived (removed from household)

* archived_reason: reason for archiving member; eg: Passed away

* administrative_division_id: ID of administrative division that member was enrolled in

* coverage_end_date: member's household's last date for coverage

* renewed_at: timestamp of the last time at which the member's household was enrolled

* needs_renewal: boolean that returns true if member was not re-enrolled in current coverage period; this field is deprecated and can be removed once all clients are on updated code

* unpaid: boolean that returns true if member was archived because the household no longer wanted to pay for their coverage

* photo_url: hosted URL of the member photo; not guaranteed to be portrait or landscape; resized to fill 810x1080; otherwise, null 

* * *


### **PATCH /members/:id - Update a member's details**

Updates the details on a member. This endpoint supports requests in two formats:

* Content-Type: application/json, for updating textual information on the member, and

* Content-Type: multipart/form-data, for updating the photo and national_id_photo fields, as well as the textual fields.

If you want to update both regular text fields and the photo fields in one request, use Content-Type: multipart/form-data.

**Authorization:** Token

**Path parameters:**

* id: UUID of the Member

**Request body**, for both Content-Types, provide one or more of these parameters to update that attribute on the member:

* full_name: the full name of the member

* gender: the member's sex assigned at birth; use 'M' or 'F'

* card_id: *(optional)* letters must be in uppercase ("ETH123456", not "eth123456"); sets the membership card assigned to the member

* birthdate: the birthdate for the member; must be sent with birthdate_accuracy

* birthdate_accuracy: the accuracy of the birthdate field for this member; can be Y, M or D, indicating that you can trust the birthdate field down to the year part, the month part, or the day part (i.e. the whole date), respectively

* phone_number: *(optional)* the member's phone number

**Request body**, when Content-Type: multipart/form-data; provide one or both of these parameters to update that photo on the member:

* photo: updates the member's photo

* national_id_photo: updates the photo of the member's national id

**Response: 200 OK**, with JSON hash:

* id: UUID of the Member

* created_at: the timestamp this record was persisted on the server

* updated_at: should be same as created_at

* enrolled_at: the timestamp this member was enrolled at

* absentee: true if the member is missing a photo or, if over age 6 or older, has no fingerprints captured; false otherwise

* card_id: as above

* full_name: as above

* gender: as above

* age: most accurate calculation of the member's age; for some members we only have birthdates accurate to the year or month

* birthdate: as above

* birthdate_accuracy: as above

* phone_number: as above

* preferred_language: as above

* preferred_language_other: as above

* household_id: as above

* medical_record_number: medical record number of member at provider of User who is creating the member, if User does not belong to a provider, the primary medical_record_number is returned

* ~~medical_record_numbers: a JSON hash with the keys being provider IDs of all the providers the member has visited and the values being their medical record numbers at the corresponding providers; this is an older field meant to support an incremental change towards provider-specific MRNs ??~~

* profession: member's profession; eg: Labourer, Student, etc.

* relationship_to_head: member's relationship to head of household; self if the member is head of household

* archived_at: boolean that returns true if member has been archived (removed from household)

* archived_reason: reason for archiving member; eg: Passed away

* administrative_division_id: ID of administrative division that member was enrolled in

* coverage_end_date: member's household's last date for coverage

* renewed_at: timestamp of the last time at which the member's household was enrolled

* needs_renewal: boolean that returns true if member was not re-enrolled in current coverage period; this field is deprecated and can be removed once all clients are on updated code

* unpaid: boolean that returns true if member was archived because the household no longer wants to pay for their coverage

* photo_url: hosted backed URL to the member photo; not guaranteed to be portrait or landscape; resized to fill 810x1080; otherwise, null

* * *


### **GET /members/search - Search for a member**

* * *


### **GET /members/:id/claims - Get a member's claims**

Gets a member's claims

**Authorization:** Token

**Path parameters:**

* id: UUID of the Member

* start_date: start date of time range that you want to get the claims in 

* end_date: end date of the time range that you want to get the claims in

**Response: 200 OK**, with JSON array of hashes, each including:

* id: claim ID (UUID of original/first Encounter object of claim)

* last_submitted_at: timestamp of submission of latest encounter in claim

* originally_submitted_at: timestamp of submission of first encounter in claim

* encounters: an array of JSON hashes, each including:

    * id: UUID of the Encounter

    * provider_id: ID of the Provider this encounter occurred at

    * member_id: UUID of the Member that received the services

    * identification_event_id: UUID of the IdentificationEvent that established who the member is

    * claim_id: the ID of the first encounter model created for this claim. All subsequent resubmissions will have the same claim ID

    * user_id: ID of the User that created this record

    * occurred_at: the timestamp when the encounter was recorded

    * backdated_occurred_at: whether the encounter was entered after the fact, so the occurred_at value was manually backdated to when the encounter was thought to have occurred

    * prepared_at: the timestamp at which the claim was prepared (before submission to the branch)

    * submitted_at: the timestamp at which the claim was submitted to the branch

    * submission_state: submission state, one of:

        * started — has been started

        * prepared — has finished being prepared, waiting for facility head approval to be submitted

        * submitted — has been submitted to the branch

        * needs_revision — facility head has not approved for submission and needs to be revised

    * adjudication_state: adjudication state, one of:

        * pending — has not been adjudicated yet

        * approved — has been approved by branch for reimbursal

        * returned — has been returned to provider for resubmission

        * revised — has been revised by provider and a new encounter has been submitted

        * rejected — has been rejected by branch

        * external — coming from outside coverage area, not to be adjudicated

    * adjudicator_id: ID of the User that adjudicated the encounter

    * adjudicated_at: the timestamp at which adjudication occurred

    * adjudication_reason: if the encounter was adjudicated as returned/rejected, this field will contain reason why the branch returned/rejected it

    * adjudication_reason_category: the higher level reason category of why encounter was returned/rejected, populated in app with dropdown selection

    * adjudication_comment: if the encounter was adjudicated as returned/rejected and the provider would like to provide an additional comment as to why, the comment will be on this field

    * revised_encounter_id: if a encounter was returned and then was resubmitted by the provider, this field will contain the ID of the new encounter that was resubmitted

    * resubmitted: boolean that returns if true if a newer resubmitted encounter exists

    * submitter_name: name of the User that submitted the encounter

    * adjudicator_name: name of the User that adjudicated the encounter

    * auditor_name: name of the Auditor that submitted the encounter

    * visit_type: string field that describes the type of visit (eg: inpatient, outpatient etc.)

    * discharge_date: date at which patient was discharged

    * visit_reason: reason for visit

    * inbound_referral_date: if the patient was a referral, this field contains the date at which referral occurred

    * patient_outcome: the outcome of the patient's visit

    * provider_comment: a comment that provider would like to send along with an encounter to the branch

    * price: the cost of the total encounter

    * member_unconfirmed: boolean that returns true if the member is not currently enrolled

    * member_inactive_at_time_of_service: boolean that returns true if the member was inactive at the time of the visit

    * inbound_referral_unlinked: boolean that returns true if the patient was a referral but there is no referral attached in our system

    * lower_bypass_fee_override: boolean that returns true if the bypass fee is being overridden with a custom amount

    * encounter_items: an array of JSON hashes detailing the individual drugs/labs/services the member received, with keys:

        * id: UUID of the EncounterItem

        * encounter_id: UUID of the Encounter this item is associated with

        * quantity: how many units of the billable was performed or used, e.g. number of pills given

        * price_schedule_id: UUID of the PriceSchedule — this contains the current price of the encounter item; the hydrated version is provided in the price_schedules key (see below)

        * price_schedule_issued: boolean that returns true if the price of the encounter item was updated to a new price schedule (the price of the drug/lab/service was updated)

        * stockout: boolean that returns true if encounter item was marked as a stockout

        * lab_result: attached lab result hash with keys:

            * id: UUID of lab result

            * result: result of lab result

    * price_schedules: an array of JSON hashes containing the PriceSchedule objects referenced by encounter_items above, with keys:

        * id: UUID of price schedule

        * price: price of price schedule

        * issued_at: timestamp of when the price schedule was created

        * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

        * provider_id: UUID of the provider this price schedule is for

        * previous_price_schedule_id: UUID of the PriceSchedule object that was issued before this

    * billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

        * id: UUID of the Billable

        * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

        * name: the name of the activity or product

        * composition: the form the product took, such as capsule or cream or fluid; Since activities, and not all products, have compositions, this value can be null.

        * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

        * requires_lab_result: boolean that returns true if the dispensing of this billable depends on a mandatory lab result

        * active: whether it is possible to submit an encounter with this billable

        * reviewed: whether this billable has been reviewed

        * accounting_group: accounting category that this billable falls under

    * referrals: an array of JSON hashes detailing the referral(s), with keys:

        * id: UUID of the Referral

        * encounter_id: UUID of the encounter it is attached to

        * sending_facility: name of the facility that requested/created the referral

        * receiving_encounter_id: UUID of encounter that this referral led to

        * receiving_facility: facility that referral is referring patient to

        * reason: reason for referral

        * date: date of referral

    * diagnosis_ids: array of IDs of diagnoses from encounter

    * diagnoses: hydrated Diagnosis objects corresponding to the IDs above, with keys:

        * id: ID of diagnosis

        * description: description of diagnosis

        * search_aliases: optional aliases for the same diagnosis

        * active: boolean that returns true if diagnosis is active and selectable

    * auditor_id: UUID of User that marked encounter for audit

    * audited_at: timestamp at which the encounter was marked for audit

    * reimbursement_id: UUID of Reimbursement object that contains details of reimbursement of claim

    * reimbursement_created_at: timestamp at which Reimbursement was created

    * reimbursement_completed_at: timestamp at which Reimbursement was completed (marked as paid)

    * custom_reimbursal_amount: optional custom price of claim that overrides total price of all encounter items

    * form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* * *


## **Reimbursements**

### **GET /reimbursements**

Gets all reimbursements

**Authorization:** Token

**Response: 200 OK**, with JSON array of Reimbursement hashes, each including:

* id: UUID of reimbursement

* user_id: UUID of User that created reimbursement

* provider_id: UUID of Provider that is being reimbursed by this reimbursement

* total: total amount that is being reimbursed

* completed_at: timestamp of when user enters payment info into system, which marks reimbursement as having been paid and completed

* payment_date: date of when payment occurred

* payment_field: JSON hash with payment info; right now there are two possibilities:

    * if the payment was a bank payment, the hash has these keys:

        * bank_name

        * bank_approver_name

        * bank_account_number

        * bank_transfer_number

        * payer_bank_account_number

        * bank_internal_voucher_number

    * if the payment was a check payment, the hash has these keys:

        * check_number

        * check_approver_name

        * designated_person

        * check_internal_voucher_number

* encounter_ids: array of UUIDs of Encounters that are being reimbursed through this particular reimbursement

* claim_count: the number of claims being reimbursement by this reimbursement

* start_date: start date of batch of encounters being reimbursed

* end_date: end date of batch of encounters being reimbursed

* * *


### **GET /reimbursements/:reimbursement_id/claims**

Get all encounters that are being reimbursed with a given reimbursement

**Authorization:** Token

**Path parameters:**

* id: UUID of the Reimbursement

**Response: 200 OK**, with JSON array of Encounter hashes, each including:

* id: UUID of the Encounter

* provider_id: ID of the Provider this encounter occurred at

* member_id: UUID of the Member that received the services

* identification_event_id: UUID of the IdentificationEvent that established who the member is

* claim_id: the ID of the first encounter model created for this claim. All subsequent resubmissions will have the same claim ID

* user_id: ID of the User that created this record

* occurred_at: the timestamp when the encounter was recorded

* backdated_occurred_at: whether the encounter was entered after the fact, so the occurred_at value was manually backdated to when the encounter was thought to have occurred

* prepared_at: the timestamp at which the claim was prepared (before submission to the branch)

* submitted_at: the timestamp at which the claim was submitted to the branch

* submission_state: submission state, one of:

    * started — has been started

    * prepared — has finished being prepared, waiting for facility head approval to be submitted

    * submitted — has been submitted to the branch

    * needs_revision — facility head has not approved for submission and needs to be revised

* adjudication_state: adjudication state, one of:

    * pending — has not been adjudicated yet

    * approved — has been approved by branch for reimbursal

    * returned — has been returned to provider for resubmission

    * revised — has been revised by provider and a new encounter has been submitted

    * rejected — has been rejected by branch

    * external — coming from outside coverage area, not to be adjudicated

* adjudicator_id: ID of the User that adjudicated the encounter

* adjudicated_at: the timestamp at which adjudication occurred

* adjudication_reason: if the encounter was adjudicated as returned/rejected, this field will contain reason why the branch returned/rejected it

* adjudication_reason_category: the higher level reason category of why encounter was returned/rejected, populated in app with dropdown selection

* adjudication_comment: if the encounter was adjudicated as returned/rejected and the provider would like to provide an additional comment as to why, the comment will be on this field

* revised_encounter_id: if a encounter was returned and then was resubmitted by the provider, this field will contain the ID of the new encounter that was resubmitted

* resubmitted: boolean that returns if true if a newer resubmitted encounter exists

* submitter_name: name of the User that submitted the encounter

* adjudicator_name: name of the User that adjudicated the encounter

* auditor_name: name of the Auditor that submitted the encounter

* visit_type: string field that describes the type of visit (eg: inpatient, outpatient etc.)

* discharge_date: date at which patient was discharged

* visit_reason: reason for visit

* inbound_referral_date: if the patient was a referral, this field contains the date at which referral occurred

* patient_outcome: the outcome of the patient's visit

* provider_comment: a comment that provider would like to send along with an encounter to the branch

* price: the cost of the total encounter

* member_unconfirmed: boolean that returns true if the member is not currently enrolled

* member_inactive_at_time_of_service: boolean that returns true if the member was inactive at the time of the visit

* inbound_referral_unlinked: boolean that returns true if the patient was a referral but there is no referral attached in our system

* lower_bypass_fee_override: boolean that returns true if the bypass fee is being overridden with a custom amount

* encounter_items: an array of JSON hashes detailing the individual drugs/labs/services the member received, with keys:

    * id: UUID of the EncounterItem

    * encounter_id: UUID of the Encounter this item is associated with

    * quantity: how many units of the billable was performed or used, e.g. number of pills given

    * price_schedule_id: UUID of the PriceSchedule — this contains the current price of the encounter item; the hydrated version is provided in the price_schedules key (see below)

    * price_schedule_issued: boolean that returns true if the price of the encounter item was updated to a new price schedule (the price of the drug/lab/service was updated)

    * stockout: boolean that returns true if encounter item was marked as a stockout

    * lab_result: attached lab result hash with keys:

        * id: UUID of lab result

        * result: result of lab result

* price_schedules: an array of JSON hashes containing the PriceSchedule objects referenced by encounter_items above, with keys:

    * id: UUID of price schedule

    * price: price of price schedule

    * issued_at: timestamp of when the price schedule was created

    * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

    * provider_id: UUID of the provider this price schedule is for

    * previous_price_schedule_id: UUID of the PriceSchedule object that was issued before this

* billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

    * id: UUID of the Billable

    * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

    * name: the name of the activity or product

    * composition: the form the product took, such as capsule or cream or fluid; Since activities, and not all products, have compositions, this value can be null.

    * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

    * requires_lab_result: boolean that returns true if the dispensing of this billable depends on a mandatory lab result

    * active: whether it is possible to submit an encounter with this billable

    * reviewed: whether this billable has been reviewed

    * accounting_group: accounting category that this billable falls under

* referrals: an array of JSON hashes detailing the referral(s), with keys:

    * id: UUID of the Referral

    * encounter_id: UUID of the encounter it is attached to

    * sending_facility: name of the facility that requested/created the referral

    * receiving_encounter_id: UUID of encounter that this referral led to

    * receiving_facility: facility that referral is referring patient to

    * reason: reason for referral

    * date: date of referral

* diagnosis_ids: array of IDs of diagnoses from encounter

* diagnoses: hydrated Diagnosis objects corresponding to the IDs above, with keys:

    * id: ID of diagnosis

    * description: description of diagnosis

    * search_aliases: optional aliases for the same diagnosis

    * active: boolean that returns true if diagnosis is active and selectable

* auditor_id: UUID of User that marked encounter for audit

* audited_at: timestamp at which the encounter was marked for audit

* reimbursement_id: UUID of Reimbursement object that contains details of reimbursement of claim

* reimbursement_created_at: timestamp at which Reimbursement was created

* reimbursement_completed_at: timestamp at which Reimbursement was completed (marked as paid)

* custom_reimbursal_amount: optional custom price of claim that overrides total price of all encounter items

* form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* * *


### **GET /reimbursement/stats**

Get overview of statistics of claims' status and counts per provider that are needed to make decisions on reimbursements

**Authorization**: Token

**Response: 200 OK**, with JSON array of hashes, each including:

* provider_id

* last_payment_date

* approved, pending, returned, rejected, total, each with a hash including:

    * claims_count: number of claims in each category

    * total_price: total price of claims in each category

* * *


### **GET /reimbursements/reimbursable_claims_metadata**

Get statistics on reimbursable claims for a given provider, and optionally a given reimbursement

**Path parameters:**

* provider_id: ID of provider that claims/reimbursement counted in the stats belong to

* reimbursement_id: *(optional)* UUID of reimbursement that you want stats on

* end_date: end date of claims to be included in stats, by adjudicated date on claim

**Response: 200 OK**, with JSON hash including:

* total_price: total price of reimbursable claims that belong to given provider

* end_date: as above

* encounter_ids: UUIDs of Encounters from the given provider that are reimbursable

* * *


### **PATCH /reimbursements/:id**

Update a reimbursement

**Authorization:** Token

**Path parameters:**

* id: UUID of the Reimbursement

**Response: 200 OK**, with JSON hash including:

* id: UUID of reimbursement

* user_id: UUID of User that created reimbursement

* provider_id: UUID of Provider that is being reimbursed by this reimbursement

* total: total amount that is being reimbursed

* completed_at: timestamp of when user enters payment info into system, which marks reimbursement as having been paid and completed

* payment_date: date of when payment occurred

* payment_field: JSON hash with payment info; right now there are two possibilities:

    * if the payment was a bank payment, the hash has these keys:

        * bank_name

        * bank_approver_name

        * bank_account_number

        * bank_transfer_number

        * payer_bank_account_number

        * bank_internal_voucher_number

    * if the payment was a check payment, the hash has these keys:

        * check_number

        * check_approver_name

        * designated_person

        * check_internal_voucher_number

* encounter_ids: array of UUIDs of Encounters that are being reimbursed through this particular reimbursement

* claim_count: the number of claims being reimbursement by this reimbursement

* start_date: start date of batch of encounters being reimbursed

* end_date: end date of batch of encounters being reimbursed

* * *


## **Diagnoses**

### **GET /diagnoses**

Get all diagnoses.

**Authorization:** Token

**Response: 200 OK**, with JSON array of hashes, each including:

* id: ID of diagnosis

* description: name of diagnosis

* search_aliases: array of other names of the same diagnosis

* active: boolean that returns true if diagnosis is active and selectable

* * *


## **Households**

### **POST /households**

Create a new household

**Authorization**: Token

**Request body JSON:**

* enrolled_at: timestamp of when household was enrolled

* address: *(optional)* address of household

* administrative_division_id: *(optional)* ID of administrative division household was enrolled in

**Response: 201 Created**, with JSON hash of Household including:

* id: UUID of household

* enrolled_at: timestamp of when household was enrolled

* address: address of household

* administrative_division_id: ID of administrative division household was enrolled in

* members: empty array, there are no members in household yet

* * *


### **GET /households/search**

Returns all households that match the search parameter you provide (usually should just return one)

**Authorization:** Token

**Path parameters:** search for household with any of the following

* **Search by household ID

** Parameter: id, ID of household

* **Search by membership number

** Parameter: membership_number, slashes should be escaped with %2F eg: 01%2F02%2F03%2FP-000456%2F00 for 01/02/03/P-000456/00

* **Search by card ID

** Parameter: card_id, eg: ET000123

* **Search by medical record number

** Parameters:

    * medical_record_number, eg: 12345

    * provider_id, provider ID of provider that medical record belongs to

* **Advanced search

** Parameters:

    * administrative_division_id, ID of administrative division of household

    * name, full name of member in household

**Response: 200 OK**, with JSON array of Household hashes, each including:

* id: UUID of household

* enrolled_at: timestamp of when household was enrolled

* administrative_division_id: UUID of administrative division that household was enrolled in

* address: address of household

* members: JSON array of Member hashes, each including:

    * id: UUID of the Member

    * created_at: the timestamp this record was persisted on the server

    * updated_at: should be same as created_at

    * enrolled_at: the timestamp this member was enrolled at

    * absentee: true if the member is missing a photo or, if over age 6 or older, has no fingerprints captured; false otherwise

    * card_id: membership card assigned to the member; letters must be in uppercase ("ETH123456", not "eth123456")

    * full_name: the full name of the member

    * gender: the member's sex assigned at birth; use 'M' or 'F'

    * age: most accurate calculation of the member's age; for some members we only have birthdates accurate to the year or month

    * birthdate: the birthdate for the member; must be sent with birthdate_accuracy

    * birthdate_accuracy: the accuracy of the birthdate field for this member; can be Y, M or D, indicating that you can trust the birthdate field down to the year part, the month part, or the day part (i.e. the whole date), respectively

    * phone_number: the member's phone number

    * preferred_language: the language the member prefers to be contacted in

    * preferred_language_other: if preferred_language = other, this field is required, and is the language the member prefers to be contacted in, in free-form text

    * household_id: as above

    * medical_record_number: medical record number of member at provider of User who is creating the member, if User does not belong to a provider, the primary medical_record_number is returned

    * ~~medical_record_numbers: a JSON hash with the keys being provider IDs of all the providers the member has visited and the values being their medical record numbers at the corresponding providers; this is an older field meant to support an incremental change towards provider-specific MRNs ??~~

    * profession: member's profession; eg: Labourer, Student, etc.

    * relationship_to_head: member's relationship to head of household; self if the member is head of household

    * archived_at: boolean that returns true if member has been archived (removed from household)

    * archived_reason: reason for archiving member; eg: Passed away

    * administrative_division_id: ID of administrative division that member was enrolled in

    * coverage_end_date: member's household's last date for coverage

    * renewed_at: timestamp of the last time at which the member's household was enrolled

    * needs_renewal: boolean that returns true if member was not re-enrolled in current coverage period; this field is deprecated and can be removed once all clients are on updated code

    * unpaid: boolean that returns true if member was archived because the household no longer wanted to pay for their coverage

    * photo_url: hosted backed URL to the member photo; not guaranteed to be portrait or landscape; resized to fill 810x1080; otherwise, null

* * *


## **Membership Payments**

### **POST /membership_payments**

Create a new membership payment

**Authorization**: Token

**Request body JSON:**

* receipt_number: number on receipt of payment

* payment_date: date of payment

* household_enrollment_record_id: UUID of HouseholdEnrollmentRecord that records enrollment that the membership payment is paying for

* annual_contribution_fee: *(optional)* annual fee that needs to be paid for household to be covered for the upcoming year; default value 0 if not passed in

* registration_fee: *(optional)* one time fee to enroll household for the first time; default value 0 if not passed in

* qualifying_beneficiaries_fee: *(optional)* fee for all beneficiaries in household that are required to pay; default value 0 if not passed in

* penalty_fee: *(optional)* penalty fee, eg: if household does not re-enroll for a year; default value 0 if not passed in

* card_replacement_fee: *(optional)* fee if household needs new card; default value 0 if not passed in

* other_fee: *(optional)* any other fees; default value 0 if not passed in

**Response: 201 Created**, with JSON hash of MembershipPayment including:

* id: UUID of membership payment

* receipt_number: as above

* payment_date: as above

* household_enrollment_record_id: as above

* annual_contribution_fee: as above

* registration_fee: as above

* qualifying_beneficiaries_fee: as above

* penalty_fee: as above

* card_replacement_fee: as above

* other_fee: as above

* * *


## **Household Enrollment Records**

### **GET /household_enrollment_records**

Gets all household enrollment records that were enrolled during the current enrollment period of the administrative division of the current User sending the request.

**Authorization**: Token

**Response: 200 OK**, with JSON array of HouseholdEnrollmentRecord hashes, each including:

* id: UUID of household enrollment record

* household_id: UUID of household being enrolled

* enrolled_at: timestamp of when household was enrolled

* user_id: UUID of User enrolling household

* enrollment_period_id: ID of enrollment period that household was enrolled in

* paying: *(optional)* boolean that should be set as true if household is paying (not indigent)

* renewal: *(optional)* boolean that should be set as true if household is a renewal

* * *


### **POST /household_enrollment_records**

Create new household enrollment record in order to enroll a household

**Authorization**: Token

**Request body JSON:**

* household_id: UUID of household being enrolled

* enrolled_at: timestamp of when household was enrolled

* user_id: UUID of User enrolling household

* enrollment_period_id: ID of enrollment period that household was enrolled in

* paying: *(optional)* boolean that should be set as true if household is paying (not indigent)

* renewal: *(optional)* boolean that should be set as true if household is a renewal

**Response: 201 Created**, with JSON hash of HouseholdEnrollmentRecord including:

* id: UUID of household enrollment record

* household_id: see above

* enrolled_at: see above

* user_id: see above

* enrollment_period_id: see above

* paying: see above

* renewal: see above

* * *


## **Member Enrollment Records**

### **POST /member_enrollment_records**

Create new member enrollment record in order to enroll a member

**Authorization**: Token

**Request body JSON:**

* enrolled_at: timestamp of when member was enrolled

* member_id: UUID of Member being enrolled

* user_id: UUID of User enrolling member

* note: *(optional)* note from enroller

**Response: 201 Created**, with JSON hash of MemberEnrollmentRecord including:

* id: UUID of member enrollment record

* enrolled_at: see above

* member_id: see above

* user_id: see above

* note: see above

* membership_number: membership number of member enrolled

* enrollment_period_id: ID of enrollment period that member was enrolled in

* * *


## **Administrative Divisions**

### **GET /administrative_divisions**

Gets all administrative divisions of all levels

**Authorization:** Token

**Response: 200 OK**, with JSON array of AdministrativeDivision hashes, each including:

* id: ID of administrative division

* name: name of administrative division

* level: one of country, region, woreda, kebele, gote

* code

* parent_id: ID of higher level parent administrative division, eg: Gemad's parent is Kilte Awelaelo

* * *


## **Provider**

### **GET /providers/:id/members - List of all members enrolled at a provider**

Get a list of all members currently enrolled at a provider.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider

**Response: 200 OK**, with JSON array of hashes, each including:

* id: UUID of the Member

* created_at

* updated_at: the last time this record was updated

* enrolled_at: when this member was enrolled

* absentee: true if the member is missing a photo or, if over age 6 or older, has no fingerprints captured; false otherwise

* absence_reason: if absentee = true, the reason why this member was not present at home during enrollment; null otherwise

* card_id: the Meso member card the member currently has; this value can be null since some members were unassigned their member card due to duplicate card issues

* full_name

* gender: 'M' or 'F'

* age: most accurate calculation of the member's age; for some members we only have birthdates accurate to the year or month

* birthdate: the birthdate for the member that we have; must be interpreted together with birthdate_accuracy

* birthdate_accuracy: the accuracy of the birthdate field for this member; can be Y, M or D, indicating that you can trust the birthdate field down to the year part, the month part, or the day part (i.e. the whole date), respectively

* phone_number: the member's Ugandan phone number, can be null; either 10 digits long (prefixed with a 0) or 9 digits long; no other guarantees on format are made

* fingerprints_guid: a GUID for the member's fingerprint templates, can be null

* preferred_language: the language the member prefers to be contacted in; possible values are 'rutooro', 'riukiga', 'kinyarwanda', 'english', and 'other'

* preferred_language_other: if preferred_language = other, this is the language the member prefers to be contacted in, in free-form text

* preferred_contact: the contact method the member prefers to be contacted in; possible values are 'phone', 'sms', 'survey', and 'other'

* preferred_contact_other: if preferred_contact = other, this is the contact method the member prefers, in free-form text

* provider_id: ID of the Provider this member is enrolled at

* household_id: UUID of the Household this member belongs to; with this ID, you can collate a list of members that are part of the same household

* enrollment_record_id: UUID of the EnrollmentRecord this member was enrolled with; can be null

* photo_url: hosted URL of the member photo; not guaranteed to be portrait or landscape; resized to fill 810x1080; otherwise, null

* national_id_photo_url: hosted URL to the photo of the member's national id, if it exists; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* * *


### **GET /providers/:id/billables - List of all active billables at a provider**

Get a list of all active billables at a provider.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider.

**Cache Headers:** Last-Modified and ETag sent

**Response: 200 OK**, with JSON array of hashes, each including:

* id: UUID of the Billable

* provider_id: ID of the Provider this billable is for

* type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

* name: the name of the activity or product

* composition: the form the product took, such as capsule or cream or fluid; see [Billable::COMPOSITIONS](<https://github.com/meso-health/meso-backend/blob/master/app/models/billable.rb>) for the full list. Since activities, and not all products, have compositions, this value can be null.

* unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

* price: the price per unit of the activity or product, in Ugandan shillings

* active: whether it is possible to submit an encounter with this billable; always true since this endpoint only returns active billables

* manually_added: whether this billable was additionally manually with an encounter and still needs to be verified by Meso staff

* * *


### **GET /providers/:id/users - List of all users at a provider**

Get a list of all users at a provider. This will list all users that can log into the provider app and collect data at the provider.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider

**Cache Headers:** Last-Modified and ETag sent

**Response: 200 OK**, with JSON array of hashes, each including:

* id: ID of the User

* name: the full name of the user

* provider_id: ID of the Provider this user belongs to

* * *


### **GET /providers/:id/identification_events - List of all identification events occurred at a provider**

List of all identification events at a provider, sorted in reverse chronological order.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider. 

**Cache Headers:** Last-Modified and ETag sent

**Response: 200 OK**, with JSON array of hashes, each including:

* id: UUID of the IdentificationEvent

* occurred_at: the timestamp when the identification event happened

* provider_id: ID of the Provider this event occurred at

* member_id: UUID of the Member that was attempted to be identified

* user_id: ID of the User that created this record

* accepted: whether the member was positively identified in this event; if true, it means that the user believed the factors presented to represent the member referenced above; if false, it means that the factors presented were not believed to represent the referenced member

* search_method: how the referenced member was looked up; valid values are scan_barcode, search_id, search_name, and through_household

* photo_verified: whether the user validated that the member looked like their photo

* through_member_id: if search_method is set to 'through_household', this is the Member's household through which was used to find the referenced member_id

* clinic_number: can be null; the number the provider uses to track the member internally; if provided, always an integer

* clinic_number_type: can be null; the department the clinic is tracking the member under; if provided, can only be 'opd' or 'delivery'

* * *


### **GET /providers/:id/encounters - List of all encounters at a provider**

List of all encounters at a provider, sorted in reverse chronological order.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider

**Cache Headers:** Last-Modified and ETag sent

**Response: 200 OK**, with JSON array of hashes, each including:

* id: UUID of the Encounter

* occurred_at: the timestamp when the encounter was recorded

* backdated_occurred_at: whether the encounter was entered after the fact, so the occurred_at value was manually backdated to when the encounter was thought to have occurred

* provider_id: ID of the Provider this encounter occurred at

* member_id: UUID of the Member that received the services

* user_id: ID of the User that created this record

* identification_event_id: UUID of the IdentificationEvent that established who the member is

* price: the cost of the total encounter

* form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* encounter_items: an array of JSON hashes detailing the individual services the member received, with keys:

    * id: UUID of the EncounterItem

    * encounter_id: UUID of the Encounter this item is associated with

    * quantity: how many units of the billable was performed or used, e.g. number of pills given

    * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

* billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

    * id: UUID of the Billable

    * provider_id: ID of the Provider this billable is for

    * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

    * name: the name of the activity or product

    * composition: the form the product took, such as capsule or cream or fluid; see [Billable::COMPOSITIONS](<https://github.com/meso-health/meso-backend/blob/master/app/models/billable.rb>) for the full list. Since activities, and not all products, have compositions, this value can be null.

    * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

    * price: the price per unit of the activity or product, in Ugandan shillings

    * active: whether it is possible to submit an encounter with this billable; will be false for any billables with manually_added = true

    * manually_added: whether this billable was additionally manually with an encounter and still needs to be verified by Meso staff

* * *


### **POST /providers/:id/identification_events - Create an identification event at a provider**

Create an identification event tracking when a member was attempted to be identified at a provider

**Note:** This endpoint uses the id, if sent, as an idempotency token for the request. If multiple POST requests are sent with the same UUID as id, it is assumed that the later requests are trying to create the same object again; the object create will be transparently dropped, and the existing object will be returned with a 201 Created status. A Rollbar info event is created with the parameters of the request to aid the debugging of these duplicate requests.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider

**Request body JSON:**

* id: *(optional)* UUID of the new IdentificationEvent; if sent, the new record will take this UUID; otherwise, the server will generate one

* occurred_at: the timestamp when the identification event happened

* member_id: UUID of the Member that was attempted to be identified

* accepted: whether the member was positively identified in this event; if true, it means that the user believed the factors presented to represent the member referenced above; if false, it means that the factors presented were not believed to represent the referenced member

* search_method: how the referenced member was looked up; valid values are scan_barcode, search_id, search_name, and through_household

* photo_verified: whether the user validated that the member looked like their photo

* through_member_id: required if search_method is set to 'through_household'; the Member's household through which was used to find the referenced member

* clinic_number: *(optional)* the number the provider uses to track the member internally; if provided, required to be an integer

* clinic_number_type: *(optional)* the department the clinic is tracking the member under; if provided, can only be either 'opd' or 'delivery'

**Response: 201 Created**, with JSON hash:

* id: UUID of the IdentificationEvent

* occurred_at: as above

* provider_id: ID of the Provider this event occurred at

* member_id: as above

* user_id: ID of the User that created this record

* accepted: as above

* search_method: as above

* photo_verified: as above

* through_member_id: as above, is null unless search_method is set to 'through_household'

* clinic_number: as above

* clinic_number_type: as above

* * *


### **POST /providers/:id/encounters - Create an encounter at a provider**

Create an encounter, which tracks the clinical services a member received at a provider. This endpoint supports requests in two formats:

* Content-Type: application/json, for creating an encounter with only textual information, and

* Content-Type: multipart/form-data, for adding forms, as well as the textual fields, to a new encounter

If you want to update both regular text fields and the forms field in one request, use Content-Type: multipart/form-data.

**Note:** This endpoint uses the id, if sent, as an idempotency token for the request. If multiple POST requests are sent with the same UUID as id, it is assumed that the later requests are trying to create the same object again; the object create will be transparently dropped, and the existing object will be returned with a 201 Created status. A Rollbar info event is created with the parameters of the request to aid the debugging of these duplicate requests.

**Authorization:** Token

**Path parameters:**

* id: ID of the Provider. 

**Request body**, for both Content-Types, provide all of these parameters (unless specified as optional) to create an encounter:

* id: *(optional)* UUID of the new Encounter; if sent, the new record will take this UUID; otherwise, the server will generate one

* occurred_at: the timestamp when the encounter was recorded

* backdated_occurred_at: if the encounter was entered after the fact and the occurred_at value was manually backdated to when the encounter was thought to have occurred, send true for this field; otherwise, send false, or omit this field to default to false

* member_id: UUID of the Member that received the services

* identification_event_id: UUID of the IdentificationEvent that established who the member is

* encounter_items: an array of JSON hashes detailing the individual services the member received, with keys:

    * id: *(optional)* UUID of the EncounterItem; if sent, the new record will take this UUID; otherwise, the server will generate one

    * billable_id: UUID of the Billable - the activity or product - this item represents; must be an existing Billable retrieved from the GET /providers/:id/billables endpoint

    * billable: a hash containing a billable's parameters; a new Billable will be created from these parameters. If a billable_id is also provided, this hash will be ignored. This hash can have the following keys:

        * id: *(optional)* UUID of the Billable; if sent, the new record will take this UUID; otherwise, the server will generate one

        * type: *(optional)* a valid Billable#type: drugs, labs, services, supplies, vaccines and unspecified; if not provided, assumed to be unspecified

        * name: the name of the activity or product provided

        * price: the price per unit of the activity or product, in Ugandan shillings

    * quantity: how many units of the billable was performed or used, e.g. number of pills given

**Request body**, when Content-Type: multipart/form-data; provide this parameter to create the encounter with forms:

* forms: *(optional)* an array of images of the encounter forms; duplicate images will be ignored

**Response: 201 Created**, with JSON hash:

* id: UUID of the Encounter

* occurred_at: as above

* backdated_occurred_at: as above

* provider_id: ID of the Provider this encounter occurred at

* member_id: as above

* user_id: ID of the User that created this record

* identification_event_id: as above

* price: the cost of the total encounter

* form_urls: if forms were provided, an array of CloudFront backed URLs to the images of those forms; not guaranteed to be portrait or landscape; resized to fit within 1080x1080

* encounter_items: an array of JSON hashes detailing the individual services the member received, with keys:

    * id: UUID of the EncounterItem

    * encounter_id: UUID of the Encounter this item is associated with

    * quantity: how many units of the billable was performed or used, e.g. number of pills given

    * billable_id: UUID of the Billable - the activity or product - this item represents; the hydrated version is provided in the billables key (see below)

* billables: an array of JSON hashes containing Billable objects referenced by encounter_items above, with keys:

    * id: UUID of the Billable

    * provider_id: ID of the Provider this billable is for

    * type: the high-level type of activity or product the provider provided; possible values are drugs, labs, services, supplies, and vaccines

    * name: the name of the activity or product

    * composition: the form the product took, such as capsule or cream or fluid; see [Billable::COMPOSITIONS](<https://github.com/meso-health/meso-backend/blob/master/app/models/billable.rb>) for the full list. Since activities, and not all products, have compositions, this value can be null.

    * unit: the amount of the product that is considered one 'unit' of it, such as "300mg", such that 5 of that product would imply 5 pieces of 300mg product each. Since activities, and not all products, have compositions, this value can be null.

    * price: the price per unit of the activity or product, in Ugandan shillings

    * active: whether it is possible to submit an encounter with this billable; will be false for any billables with manually_added = true

    * manually_added: whether this billable was additionally manually with an encounter and still needs to be verified by Meso staff

* * *


## **Status**

### **GET /status - Get deployment info**

**Authorization:** None

**Response: 200 OK**, with JSON hash:

* released_at: when the current release of the backend

* release_commit_sha : the git sha of the current release

