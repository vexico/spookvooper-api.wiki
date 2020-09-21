# SpookVooper API Libraries - Auth Route
These are for anything under the auth route for the API.

## authorize
Will generate an Oauth2 link. This just builds a string and *does not* require a promise to be resolved. For any updates on how this works, check #sv-developer in the discord server. [Click here for the invite.](https://discord.gg/spookvooper)

**Parameters:**  
NOTE: \* means the parameter is required.
* `response_type`\* - The type of response you get back. Currently the only one that is supported is "code".
* `client_id`\* - The client ID of your Oauth2 app. To get your client ID, go to https://spookvooper.com/oauth2.
* `redirect_uri`\* - Where to redirect to once authorization has been granted. Will return a "code" and "state" parameter if successful.
* `scope`\* - The scope of what you want to be able to receive. Currently the only supported scope is "view".
* `state` - The state parameter can have anything here. Will be returned to the server upon completion. This parameter is optional.

**Returns:** Will return a string containing a link to the Oauth2 authorization page. If there is an error, it will return "ERROR: Oauth2 URL Builder - A required variable is undefined or is missing."

**Test Usage:**  
  
Node.js
```js
import svAPI from "spookvooperapi";

console.log(`Your Oauth2 URL: ${svAPI.auth.authorize("code", "AAAA-BBBBB-CCCCC-DDDD", "https://example.com/callback", "view", "succeeded")}`);
/* 
Expected result should be: "Your Oauth2 URL: https://spookvooper.com/oauth2/authorize?response_type=code&client_id=AAAA-BBBBB-CCCCC-DDDD&redirect_uri=https://example.com/callback&scope=view&state=succeeded"
*/
```  

## requestToken
Gets a token that you can use for Oauth2. For any updates on how this works, check #sv-developer in the discord server. https://discord.gg/spookvooper

**Parameters:**  
* `grant_type` - The type of response you get back. Currently the one that is supported is "authorization_code"
* `code` - The code that was returned from the authorization.
* `redirect_uri` - Where to redirect to once authorization has been granted. Will return a "code" and "state" parameter if successful.
* `client_id` - The client ID of your Oauth2 app. To get your client ID, go to https://spookvooper.com/oauth2.
* `client_secret` - The client secret of your Oauth2 app. To get your client ID, go to https://spookvooper.com/oauth2. This WILL NOT get shared with anything other than the function it is in, and will not get sent anywhere other than https://spookvooper.com/. We take privacy very seriously. You must keep this safe.
* `errToConsole` - If there is an error, send it to console, instead of returning. Defaults to false

**Returns:**
