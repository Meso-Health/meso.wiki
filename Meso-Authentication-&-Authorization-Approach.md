### **Meso Authentication & Authorization Approach**

### Updated 9.23.19

### **Authentication**

All clients (android apps and web apps) use token-based authentication. The only exception is Admin Panel, which uses [HTTP Basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). 

In order for clients to call our backend API endpoints (i.e. in order to POST / PATCH / GET resources), a valid authentication token needs to be included in the headers of the request. Once the authentication token is obtained, the client can include that in any subsequent request to gain access to resources.

In order for a client to obtain an authentication token, they must send a POST request with the username and password. If the pair matches an entry in the user table AND that this user is allowed to access the client, an authorization token is returned.

The token has an expiry date. A token is only valid for a period of two weeks. If the client tries to use an expired token, the API will return `401` error code. When a client logs outs / logs back in, they obtain a new token.

The token itself is made of two parts. First a unique ID which is generated and checked against all existing tokens to ensure uniqueness. Second is a cryptographic 'secret' that is randomly generated and encrypted using SHA256 and then returned as a hexadecimal.

**Authorization (roles and permissions)**

Every user has a role, and that role corresponds to a group of permissions. For example, a user with the "claims_preprarer" role is able to prepare claims. The mapping of a role to permissions is hard-coded in the different client applications. For example, for the web app, we have [/lib/config/roles-permissions.js](https://github.com/meso-health/meso-web/blob/master/src/lib/config/roles-permissions.js) that specifies the roles and permission relationship.

To add a new role, the developer would need to make a new grouping of permissions that makes sense for that role. Then assign new users to it. If the permissions of a role should change you only have to change that roles permission group and then all users with that role will be automatically updated.

Within the concept of authorization there are three different ways we restrict a user’s access to the specific features or data in the meso platform

**route level authorization **- Each route in the app is part of a workflow and can be shown or hidden based on the roles of the currently logged in user. If the user does not have the permissions to view the content of that route then they won't be able to access it and won't see that route in the nav bar. A user’s role can determine which routes a user has access to in the web application. For example, users whose role like ‘submission or ‘provider_admin’ will have access to `/submissions` tab of the web application, whereas users whose role is Identification will have access to `/check-in` tab.

**read only authorization** - In some cases a user should be able to see certain routes and the data resources on them, but should not be able to perform any actions within that route. To achieve this there is a concept of read only (viewOnly) permissions in addition to full workflow permissions. A ‘provider_admin’ should be able to see reimbursement information, but does not need to be able to create / update / pay reimbursements. The view that is rendered for them is only for consuming data, read only.

**role based rendering** - Certain routes may need to be accessed by users with different permissions who perform different sorts of actions / additional information. In this case it is possible to conditionally render that page based on the user role and by looking at the provider (if there is one) and the administrative division the user is associated with either directly or through a provider. The biggest example we have of this is the differentiation between provider level users and non-provider level users. A provider user should see data that has been scoped to only include information about itself. We know they are a provider level user because the user is returned with a 'provider_id' that is not null. A branch level user can see information about multiple providers and they would not have an associated 'provider_id'. 

Looking once again at the reimbursements workflow if the ‘rwibaale_healch_center_admin’ logs in they will only see Rwibaale reimbursements. However, a ‘payer_admin’ can log into the same workflow and see the reimbursements for all providers.

