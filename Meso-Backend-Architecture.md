### **Meso Backend Architecture**

Updated 9.23.19

Meso backend is an HTTP-based RESTful JSON API built using the Ruby on Rails framework (currently running Ruby 2.4 and Rails 5). It defines various endpoints and admin panel pages to interface with the underlying PostgresQL database.

**Api mode**

Our Rails app is running in[ api-only mode](https://guides.rubyonrails.org/api_app.html), as defined in application.rb. This means that it doesn't come with any standard rails app boilerplate relating to views, since the primary purpose of this codebase is to function as a JSON API. Any view-related middleware must be manually included in application.rb and view-related directories must be manually added to the project as needed. The only view code that currently exists in this codebase are the admin panel pages; all other view code lives in separate client codebases.

**Api standards**

The API adheres to guidelines defined in[ https://jsonapi.org](https://jsonapi.org) as much as possible.

**Notable gems (libraries)**

* [administrate
](https://www.google.com/search?q=gem+administrate&oq=gem+administrate&aqs=chrome.0.0l6.1678j1j0&sourceid=chrome&ie=UTF-8)We use administrate to set up boilerplate web views for system admin users to CRUD underlying data. Most of this code is contained in the /assets, /dashboards, and various /admin folders.

* [roar
](https://github.com/trailblazer/roar)We use the ROAR library to handle serialization and deserialization from JSON to ActiveRecord. This adds a representer layer to our API (see the /representers folder) which is most commonly used by controllers. For more documentation, see[ http://trailblazer.to/gems/roar/jsonapi.html](http://trailblazer.to/gems/roar/jsonapi.html) and[ http://trailblazer.to/gems/representable/](http://trailblazer.to/gems/representable/) for documentation for the Representable library that ROAR wraps (most of it is still relevant).

* [dragonfly
](https://github.com/dragonfly/dragonfly)We use dragonfly for image processing (cropping, compressing, etc.) and handling image attachments on models.

* [sidekiq
](https://github.com/mperham/sidekiq)We use sidekiq to run background jobs. We don't have any set up currently, but they can be easily added under the /workers directory and scheduled using sidekiq.

* [rambulance
](https://github.com/yuki24/rambulance)We are not using the full rambulance gem, but if you look at exceptions_app.rb you can see that we've copied its exception handling file, which provides helper methods to format common http error responses that our controllers can use.

* [rollbar
](https://github.com/rollbar)We use rollbar as our error reporting library.

All other gems are located in the gems.rb file with appropriate documentation.

**Pagination**

GET endpoints that are expected to return a large number of records are paginated to increase speed and success. The two existing paginated endpoints are /members and /claims, which have been designed to address different needs and thus have different implementations.

Claim pagination vs member pagination needs

<table>
  <tr>
    <td></td>
    <td>Member pagination</td>
    <td>Claim pagination</td>
  </tr>
  <tr>
    <td>Client</td>
    <td>Claims submission android app</td>
    <td>Web app</td>
  </tr>
  <tr>
    <td>Specifications</td>
    <td>Offline-first android app running on android phones located at healthcare facilities. ~16 GB internal storage and ~2 GB RAM. Intermittent internet at 3G speeds.</td>
    <td>Online-first web app running on desktops located at healthcare facilities and insurance offices. ~2GB memory limit for browser, unknown cache limit. Internet at 3G speeds.</td>
  </tr>
  <tr>
    <td>Use Case</td>
    <td>Download all members (estimated ~100 MB per facility) and keep them updated with minimum network usage.</td>
    <td>Paginated results for claims tables, with the ability to specify filters and sort field/order.</td>
  </tr>
  <tr>
    <td>Target speed</td>
    <td>Whatever will allow all members to be downloaded the fastest with minimum failure rate. Also should be faster than the 15 minute interval for background services.</td>
    <td>1-2s (as little visual delay as possible)</td>
  </tr>
  <tr>
    <td>Target success rate</td>
    <td>Close to 100%</td>
    <td>100%</td>
  </tr>
</table>


For member pagination, the goal is for the client to download the entire list of members and keep them up-to-date using minimal bandwidth. This is implemented using[ cursor-based pagination](https://docs.google.com/document/d/1K5l01yjwWbHEkgdS8wF6gv20uE-OcnC6DgRboQlh7Xs/edit#bookmark=id.5udlhzzh98gj) to indicate where to start for the next page, and a cache key representing a snapshot of the database that indicates what records to return (i.e. only return records that have been changed since the given cache key). For full specifications and details, see [Member Pagination Proposal](https://docs.google.com/document/d/1K5l01yjwWbHEkgdS8wF6gv20uE-OcnC6DgRboQlh7Xs/) and <link to api documentation>.

For claims pagination, we are aiming to return one page of claims at a time for display in various UI elements. The user will also be able to pass in a variety of filter and sort params. This is implemented also using cursor-based pagination with added support for a large variety of params. The cursors are represented as starting_after and ending_before, modeled after[ Stripe's api](https://stripe.com/docs/api/pagination). For full specifications and details, see <link to api documentation>.

The shared pagination code between the two patterns of pagination above is in pagination_controller.rb which can be inherited by any controller. The file also contains page size limits and other defaults that can be adjusted. Numbers are currently optimized for estimated numbers of records and internet speeds in East Africa.

**Services**

In general, we like to follow the pattern of having [skinny controllers/models and fat services](https://medium.com/marmolabs/skinny-models-skinny-controllers-fat-services-e04cfe2d6ae). Any complex business logic should be placed in a service under the /services folder to abstract complicated code away from controllers, increase testability, and allow it to be shared across multiple files. We have existing services to do tasks like transferring funds, reconciling duplicate records, and creating reports.

** **

**Testing**

We use standard [rspec guidelines](https://thoughtbot.com/blog/how-we-test-rails-applications) for automated testing, including FactoryGirl to create test factories. One notable point is that we use request specs over controller specs (located in the /spec/requests folder), which test the router, middleware stack, and controller methods all at once. These are recommended by [recommended by Rails over controller tests as of Rails 5](https://stackoverflow.com/questions/40851705/controller-specs-vs-request-specs/46500842#46500842). We also use an additional [vcr](https://github.com/vcr/vcr) library to record/replay actual http requests/responses for features where we need to test real network requests.

**Continuous Integration and Deployment practices**

See[ https://github.com/meso-health/meso-backend/blob/master/README.md#cicd](https://github.com/meso-health/meso-backend/blob/master/README.md#cicd)

<Michael to add stuff about docker and ec2 either here or to README>

* * *


<Kat to move following to api pagination>

### GET /members

### **Path params**

* limit: integer number of records to include in a page. defaults to 25. max is 1000.

* page_key: encoded string representing which changes to fetch and which member to start from. will be returned from the server, so no need to generate manually.

### **Response**

* 200 OK with JSON hash:

    * has_more: boolean value indicating whether there are more records to fetch

    * page_key: encoded string representing which changes to fetch and which member to start from for subsequent request

    * members: list of members for the current page, ordered by created_at with ID as a tiebreaker

### GET /claims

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

