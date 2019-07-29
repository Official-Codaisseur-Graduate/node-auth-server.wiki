## What’s a Scope?
Scopes are space-separated lists of identifiers used to specify what access privileges are being requested. Valid scope identifiers are specified in RFC 6749.

OIDC has a number of built in scope identifiers. openid is a required scope. All others – including custom scopes – are optional. The built-in scopes are:

**profile**	requests access to default profile claims  
**email**	requests access to email and email_verified claims  
**address**	requests access to address claim  
**phone**	requests access to phone_number and phone_number_verified claims

The default profile claims are:
- name
- family_name
- given_name
- middle_name
- nickname
- preferred_username
- profile
- picture
- website
- gender
- birthdate
- zoneinfo
- locale
- updated_at

Notice how the scopes are tied to claims. You may be asking, what the heck are claims?

## What’s a Claim?
Simply put, claims are name/value pairs that contain information about a user, as well meta-information about the OIDC service. The official definition from the spec is a “piece of information asserted about an Entity.”

Here’s typical set of claims:
```
{
    "family_name": "Silverman",
    "given_name": "Micah",
    "locale": "en-US",
    "name": "Micah Silverman",
    "preferred_username": "micah.silverman@okta.com",
    "sub": "00u9vme99nxudvxZA0h7",
    "updated_at": 1490198843,
    "zoneinfo": "America/Los_Angeles"
}
```
A number of the profile claims are included above. That’s because the request for the user’s info was made using a token that was obtained with the profile scope. In other words, a request is made that results in the issuance of a token. That token contains certain information based on the scopes specified in the original request.

## How to change Scopes and Claims

In this section we will explore how to add new scopes and claims to our server. Please note that adding those claims here does not guarantee that a token will contain those claims when requested. It is up to the developer of the Resource Provider to register these claims under their users so that they can later be provided inside the tokens when requested. 

### OIDC Config File
In our source folder, under the support folder `src/support` we can find the `oidc.config.js` file that defines all of our server's configuration properties. Some properties are not shown, and that indicates that the OIDC server is using the default values. 

> For more information about the default values [check this link (code)](https://github.com/panva/node-oidc-provider/blob/v5.x/lib/helpers/defaults.js) or the [oidc-provider documentation](https://github.com/panva/node-oidc-provider/blob/v5.x/docs/configuration.md#configuration-options) where you can see all the default configurations of the [oidc-provider](https://github.com/panva/node-oidc-provider/).

Inside the `oidc.config.js` we have two properties, namely `scopes` and `claims`. We could add our claim directly under `claims` and our scopes under `scopes` respectivelly, however, adding it like so under the `claims` property:
```
exampleScope: [ 'claim_one', 'claim_two' ]
```
Will also add the scope to our supported scopes, without the need to include it under the `scopes` property as well.

### Example
Let's say we have a Student API which holds information about student records and progress. Each student needs to have an additional property called `Classroom Number`. The administrator of the API will then have to go and modify the provided claims of our server by adding a new scope, which we will call `studentApi`, and this scope will include an array of claims: `[ 'classroom_number' ]`. Then needs to assign a classroom to each student when they subscribe. This classroom number is then stored as a Claim under the specific user. Once the student needs logs in, he is redirected to our auth server to login and receive an `access token` or an `id token` and the scope `studentApi` is added to the url. This indicates that the returned token will also include all the claims defined under the scope `studentApi`.
```
claims: {
    // ... Other scope-claims properties
    studentApi: [ 'classroom_number' ]
    // ... Other scope-claims properties
}
```
