- Adding client capabilities to your application object is a way to tell the STS what the client is capable of. So, STS can turn on certain features. 
For example adding client capability `CP1` will mean that client is capable of handling `claims challenge` from the resource. Thus, STS can emit claims in access token that may lead to claims challenge from resource. 
- These capabilities are set at the application object using `client_capabilities` parameter which is a list of client_capability strings.
``` Python
app = msal.PublicClientApplication(client_id="client_id", authority="your_authority", client_capabilities = ["CP1"])
```
- Once these are set at the application level they will be sent to all the calls to STS authorize and token endpoints. 
- When such a capability(`CP1`) is set on the application object the client application should make sure that a claims challenge from the resource is handled in the application.
- Claims challenge is a directive in the www-authenticate header that the resource will respond with when an access token is not authorized, and a new access token is required.
-  An example claims challenge from resource should look like this:
``` HTML
HTTP 401; Unauthorized 
www-authenticate=Bearer realm="", 
authorization_uri="https://login.microsoftonline.com/common/oauth2/authorize", 
error="insufficient_claims", 
claims="returned_claims"
```
It consists of HTTP Status code which must be 401 and 
www-authenticate header which contains the fields mentioned above. More details in about it in [this](https://microsoft.sharepoint.com/:w:/t/aad/protocols/ERSWYtOQB45GgG4e2q3Cz00B6C36zi4gAs6JhdQG_wvVeQ?rtime=yEUj_nvd1kg&wdLOR=cB0CF5D1C-739A-4A91-983A-DBBDB9E775A6) doc. 
Clients need to extract the claims and then pass it to acquire_token_by_* method.
- The claims returned from the resource can be base64-encoded payload. MSAL acquire_token methods accept claims parameter as a json string. Clients must Base-64 decode the payload from the claims challenge header, if needed and then pass it to acquire_token like this:
```Python
claims = "claims returned from resource"
# if claims are encoded, decode them
# decoded_claims = str(base64.b64decode(claims), "utf-8")
# Auth endpoint call for interactive login (you can use auth url helper - BuildAuthUri(..., claims=claims)
result = app.acquire_token_by_authorization_code(..., claims=claims)
```
- This new access token can now be used in the request to resource.



