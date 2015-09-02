![](https://856ca1226cf73961e9a921d9c4f3efcc4e32d0fc.googledrive.com/host/0B8PUwax9miFkflVmaXFUMFhiUHR2em5USUhxSEo3dmxqb29ydTRlRm1BOVhpaFVsT3h4azQ/login.svg)

1. User pushes the login button. Javascript requests Auth0 Lock to show available login options and return a JWT with scopes "openid roles" when succesful.
2. User selects identity provider that is used in login and writes username and password.
3. The selected identity provider sends authorization information to Auth0.
4. Auth0 generates and signs JWT and runs rules. In this case a rule adds "roles" claim that states that user belongs to a "workers" role. The javascript saves generated JWT in browsers memory.
5. Synchronization with CouchDB is started. Each request has 'Authorization' header that contains the JWT that is signed by Auth0.


