## **Meso Member Pagination **

Updated 9.23.19 

**Introduction **

The goals of member pagination are both to be able to transfer all the necessary member data from the backend to a device, over 3G network speeds, and to be able to keep the list of members up to date with minimal processing and network usage. Note that this is currently only used by the Android clients. The web admin doesn’t currently support offline member access; it calls the backend for member queries.

Assumptions:

* Records may change between each page request; we are shooting for "eventual consistency" 

* Records are never deleted, only updated; member records can be archived, which still changes `updated_at`

* We prioritize getting all data onto phone before we start updating any data

To achieve these goals while taking into account these assumptions **we implemented a specialized cursor based pagination**. In general, cursor based pagination works by creating a reference to a single unique record in the dataset. You can move that reference through the data sequentially and always know the point from which to continue (in either direction) on the next request. This is a common approach used in many modern APIs, including those used by Facebook, Twitter, Stripe, Slack, and more.

These modern APIs can generally assume that their downloads will occur in a timely manner, but we cannot. Furthermore, we cannot afford to fetch the full list of members every time we want to get updates. To address this, we customized our cursor implementation to include timestamps to track the last successful batch fetch. The server can use this same timestamp across each page of the next batch request, allowing it to provide the client with all pages of the member data as a snapshot of how it existed when the paging started, reserving any new updates for the next full batch. This protects the client from inconsistent states where a household may be updated between page fetches. The last successful batch timestamp is updated when a full set of pages (or a batch) is completed. The server can then use this to only provide updates that have occurred since the last fetch rather than needing to resend the whole data set.

We have a background service that will run every 15 minutes - first downloading all members and later downloading any updates that the server has.

*Note:* Our background services currently run every 15 minutes, but it would take an estimated 13 minutes to initially download 100M members under 3G speeds, assuming all requests succeed. If we’re still in the middle of initial bulk download, the pending fetch service is cancelled.

**The Workflow From the Client and the Server Perspectives**

**Client**

1. Initial call with a null `page_key`. This starts a new batch.

2. Server returns a page of members and an encoded `page_key`.

3. Client requests the next page of members with the `page_key` as a parameter.

4. Server returns the next page of members and a new `page_key`.

5. Client overwrites the page key in shared prefs and repeats the request process until there are no more members.

6. Now the batch is complete. The final response still includes a `page_key`, which the client holds and uses to initiate its next batch in 15 minutes. This is important because it contains the timestamp of the last fetched batch.

**Server:**

1. Receive a request with a null `page_key`. This starts a batch.

2. Generate a `next-cache-key`. This `next-cache-key` is not used for the current batch. It will be moved to the `cache-key` slot at the end of this batch. It must be generated during the *FIRST* page of results to because we want to update according to the oldest page on the next batch.

3. Return a page of results and a `page_key` that has a null value for `cache-key`, a non-null value for `next-cache-key`, and a non-null value for `start-id`.

4. Client sends a request with the same `page_key` key from step 3. Leave `cache-key` and `next-cache-key` alone, and update `start-id`. Repeat this process until there are no more members to return.

5. On the final call, update the `page_key` to move `next-cache-key`'s value to `cache-key`, set `next-cache-key` to null, and set `start-id` to null. This is the start state for the next batch. Indicate to the client that this is the final page of the batch using the has_more boolean.

**The Cursor Model**

Below is an example of a page_key that might be returned by the server along with the first page of the first batch of members. Note that the timestamps would actually be unix timestamps but we have used human readable times for clarity.

```
page_key: {

	cache_key: {

member_last_updated_at: null,

household_enrollment_record_last_updated_at: null,

enrollment_period_id: null

}

next_cache_key: {

member_last_updated_at: 4:00pm,

household_enrollment_record_last_updated_at: 3:55pm,

enrollment_period_id: 1

}

start_id: d1cea13a-7040-4b64-83ad-6091bf79bc35

}
```

**start_id** - This indicates where the individual page should start. This is encoded and invisible to the client, but tells the server which record in this batch should be the first record of the page delivered.

**cache_key** - This is our cursor that indicates the point at which we should start for the current batch. It represents a snapshot of member state in the database - if any of its inner values were to change, then it’s likely that member data has changed. It consist of two last_updated_at timestamps, as well as the latest enrollment period (since adding a new enrollment period would change membership status fields on members). This is used to calculate and return only records that have changed since the previous cache_key, to reduce bandwidth.

**next_cache_key** - This is generated by the server during the current batch to indicate where the *next* batch should start. Once again this is a cache_key so it will continue the benefits of caching for the subsequent batch request.

This entire page_key is base64 encoded and passed between the client / server to determine which records should be returned on a given request. The purpose of the encoding is to abstract implementation details away from the client.

**Server Implementation**

There is a single members index endpoint: 

* /members?page_key={**page_key**}

* **page_key**: above page_key encoded in base64

Constants:

* Page size: **100**

* Sorted by: **created_at** and then UUID as a tiebreaker

* direction: forward

Returns:

* A page of records ordered by created_at and UUID that have updated_at timestamps greater than the timestamps in cache_key. This page includes archived members.

* A page_key with updated **cache_key** if it has changed and with **start_id** if there are more results.

* A has_more boolean indicating whether there are more results (this serves the same purpose as the presence of start_id, but because the start_id is wrapped into the encoded page_key, the client cannot parse it out)

**Android Client Implementation**

The client must maintain a copy of the page_key, which will initially be null. This is stored in Shared Preferences.

To perform the initial download of members it will call the /members endpoint on the backend and pass its null page_key. If this fails, retry (with exponential back-off). If this succeeds:

* Insert members into local database

* Save the new page_key in shared preferences

* If an empty list is returned we are finished

* Otherwise, keep requesting /members with the page_key returned by previous response until has_more: false is returned

    * Save page_key

    * If any fail, retry with the saved page key (exponential backoff)

To perform a subsequent batch download we will call the /members endpoint and pass the stored page_key. There are two possible cases:

* We are downloading a previous batch that was halted due to connectivity issues

* We have successfully completed the initial batch fetch and now just need to download updates

As before if this fails, retry (with exponential back-off). If it succeeds: 

* Save the new page_key in shared preferences

* If the server finds no changes in the member data to return it will send a 304 response. In this case we will not update the page_key

* If the server finds changes to return, we will receive the list of changed records and continue the same as above.

The client will not change its stored page_key when records are updated locally. When members are updated locally, changes will sync with the server and those records will then be downloaded the same as updates from any other client would be.

**Why is this so complicated?**

We’re trying to create a pagination system that ensures that all records are downloaded using the minimum # requests and we only return records that have been updated since a certain time. Because of that, it’s a little different from typical pagination solutions where the client is just trying to get a single page and wants to get that same page every time.

If we just wanted to support an index view of members ordered by `created_at`, and our Members model had typical increasing integer ids in the order they were created (1, 2, 3, 4, etc.), all we’d need is: `/members?next_cursor=20`. The server would do `SELECT * FROM members WHERE id > 20 LIMIT 10` and set `next_cursor` to either the last record or null if there are no more results. `next_cursor` here plays the role of `has_more`, indicating to the client when there are more pages and to keep making requests.

Because our members use UUIDs which are not in the same order as `created_at`, we have to order by `created_at`. But because `created_at` isn’t unique, we also need to specify the uuid `id`, so we now need to do: `/members?next_cursor={created_at: 4PM, id: d1cea13a}`. `next_cursor` still plays the role of `has_more` as before.

This is enough if fetching all members every time like most pagination systems is acceptable, but to satisfy the additional requirements of only returning members that have been updated since a certain time, we need to do a few more things.

First, we need to pass through a key representing the last snapshot of the member DB. We can use a cache key to represent a snapshot of the member DB, so we have:

`/members?updated_since=cache_key&next_cursor={created_at: 4PM, id: d1cea13a}`.

But now the two parameters might be inconsistent - what if the client passes a `next_cursor` that doesn’t make sense for a given `updated_since` cache_key? So, we decided to bundle them together, and that is essentially `page_key`.

`/members?page_key={updated_since: cache_key, next_cursor: {created_at: 4PM, id: d1cea13a}}`.

But we also want to use encoding, so `next_cursor` is encoded as part of `page_key`. And we don’t want the client to have to decode the `page_key` to keep it properly abstracted. Therefore, the client can no longer read `next_cursor` and use it to determine whether there are more pages or not. So we add in a separate `has_more` boolean in the server response.

The final issue is that due to the complicated nature of time windows, we want to use the same `cache_key` as the "updated_since" argument for all requests within a single batch. However, we want to also set the next `cache_key` to be the one corresponding to the initial request of the batch so we don’t miss out on updates for earlier pages. The server could pass this `next_cache_key` back as an additional parameter in the first request, but this adds more work for the client - it would then have to track and store this “next cache key to use” as well as the `page_key`. By including it as part of the `page_key` as well, the client code is simplified. This final requirement brings us to the current solution.

#### **Possible future work**

Group members by household to make sure changes for members of the same household get synced at the same time. This would ensure consistency of Head of Household changes and needs_renewal status changes

## **Additional Resources**

* How slack handles pagination: [https://slack.engineering/evolving-api-pagination-at-slack-1c1f644f8e12](https://slack.engineering/evolving-api-pagination-at-slack-1c1f644f8e12)

    * Cursor over offset and time-based pagination

    * Now rolling out "encoded cursors", which allows Slack to technically implement different underlying pagination schemes per endpoint, while giving a consistent interface to consumers of the API

* More opinionated piece on pagination apis:[ http://blog.vermorel.com/journal/2015/5/8/nearly-all-web-apis-get-paging-wrong.html](http://blog.vermorel.com/journal/2015/5/8/nearly-all-web-apis-get-paging-wrong.html)

* More on "meaningless" encoded cursors:[ https://hackernoon.com/guys-were-doing-pagination-wrong-f6c18a91b232](https://hackernoon.com/guys-were-doing-pagination-wrong-f6c18a91b232)

* More api recommendations:

    * [https://engineering.mixmax.com/blog/api-paging-built-the-right-way](https://engineering.mixmax.com/blog/api-paging-built-the-right-way)

        * Cursor over offset and time-based pagination

    * [https://medium.com/square-corner-blog/tips-and-tricks-for-api-pagination-5cacc6f017da](https://medium.com/square-corner-blog/tips-and-tricks-for-api-pagination-5cacc6f017da)

* Slack’s pagination api:[ https://api.slack.com/docs/pagination](https://api.slack.com/docs/pagination)

* Stripe’s pagination api:[ https://stripe.com/docs/api/pagination](https://stripe.com/docs/api/pagination)

* Facebook’s pagination api: [https://developers.facebook.com/docs/graph-api/using-graph-api](https://developers.facebook.com/docs/graph-api/using-graph-api) 

* Square’s pagination api:[ https://docs.connect.squareup.com/api/connect/v2#paginatingresults](https://docs.connect.squareup.com/api/connect/v2#paginatingresults)

* Into to caching in rails:

    * Part 1:[ https://robots.thoughtbot.com/introduction-to-conditional-http-caching-with-rails](https://robots.thoughtbot.com/introduction-to-conditional-http-caching-with-rails)

    * Part 2:[ https://robots.thoughtbot.com/take-control-of-your-http-caching-in-rails](https://robots.thoughtbot.com/take-control-of-your-http-caching-in-rails)

