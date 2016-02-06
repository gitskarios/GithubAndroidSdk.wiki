The SDK needs a **Token** in order to  make Github requests.

```
TokenProvider.setTokenProviderInstance(new TokenProviderInterface() {
  @Override
  public String getToken() {
    return "your user token";
  }
});
```

## Personal token

* Create a new token [here](https://github.com/settings/tokens)
   * Check repo, user, and notifications scopes
* Copy the generated token
* Use it in **TokenProvider** implementation.

## Users tokens

* Authenticate your users whenever you want
   * This SDK provides some *OAuth* helpers
* Saves your new user token somewhere (cloud, preference, post-it, ...)
* Provides **TokenProvider** with correct token for user who uses the app

> You can encrypt, save it anywhere, or get it from network request, but the responses of `getToken()` has to be plain text wit the token