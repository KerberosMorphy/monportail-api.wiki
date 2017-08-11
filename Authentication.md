=== Authentication ===

1. Send a GET request to https://monportail.ulaval.ca/auth/deleguer/?urlretour=https://monportail.ulaval.ca. You will be redirected four times:
    1. You will be redirected to https://api.ulaval.ca/ul/auth/oauth/v2/authorize?response_type=code&client_id=<some_unknown_id>&redirect_uri=https://monportail.ulaval.ca/auth/retour/&scope=scope_test&state=<some_unknown_uuid>. 
    2. You will be redirected to https://api.ulaval.ca/ul/auth/oauth/v2/login?session_id=<some_unknown_id>. 
    3. You will be redirected to https://authentification.ulaval.ca/F5Networks-SSO-Req?SSO_ORIG_URI=aHR0cHM6Ly9hcGkudWxhdmFsLmNhL3VsL2F1dGgvb2F1dGgvdjIvbG9naW4%2f<session_id>%3d (the `SSO_ORIG_URI` parameter is the string https://api.ulaval.ca/ul/auth/oauth/v2/login?session_id=<session_id> encoded in base64).
    4. Finally, you will be redirected to https://authentification.ulaval.ca/my.policy.
3. Send a POST request to `https://authentification.ulaval.ca/my.policy` with the mime type `application/x-www-form-urlencoded`. The parameters are:

```json
vhost=standard
rememberMe=0
username=<your idul>
password=<your password>
```

This will redirect you three times:

1. You will be redirected to https://api.ulaval.ca/F5Networks-SSO-Resp?SSO_ORIG_URI=aHR0cHM6Ly9hcGkudWxhdmFsLmNhL3VsL2F1dGgvb2F1dGgvdjIvbG9naW4%<session_id>%3d&TOKEN=5ba7ef06 (where the parameter `SSO_ORIG_URI` is the string https://api.ulaval.ca/ul/auth/oauth/v2/login?session_id=<session_id> encoded in base64).
2. You will be redirected to https://api.ulaval.ca/ul/auth/oauth/v2/login?session_id=<session_id>.
3. You will be redirected to https://monportail.ulaval.ca/auth/retour/?code=<some_uuid>&state=<some_uuid>&scope=scope_test.

After all these redirections, you will receive an HTML page with some Javascript in it. The Javascript code is used to set the cookies to their appropriate values but since we aren't consuming the API from a browser, we must fetch the values and set them ourselves. The regular expression `serviceSecureStorage.setItem\(("mpo.securite.contexteUtilisateur"), (.+)\);` will match the desired values. The first capture group is the name of the cookie and the second capture group contains the interesting values (i.e. the authentication token). In the cookie, you can also set the `Path` (`/public/modules/mpo-client/services/securestorage/cookie/`), the `Domain` (`monportail.ulaval.ca`) and the `Secure` (`true`) fields. To authenticate when sending a request, you must pass the `Authorization` header with the authentication token.