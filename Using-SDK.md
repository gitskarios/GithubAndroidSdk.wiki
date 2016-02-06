The SDK needs a **Token** and **url** in order to  make Github requests.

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

> You can encrypt, save it anywhere, or get it from network request, but the responses of `getToken()` has to be plain text wit the token.

##URL

```
UrlProvider.setUrlProviderInstance(new UrlProviderInterface() {
  @Override
  public String getUrl() {
    return "https://api.github.com";
  }
});
```

> If you use *Github Enterprise* you should provide your own server api endpoint