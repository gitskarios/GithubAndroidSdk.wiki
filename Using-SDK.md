The SDK needs a **Token** in order to  make Github requests.

```
TokenProvider.setTokenProviderInstance(new TokenProviderInterface() {
  @Override
  public String getToken() {
    return "your user token";
  }
});
```

If you are using the token only for yourself:
> like an example demo

* Create a new token [here](https://github.com/settings/tokens)
   * Check repo, user, and notifications scopes
* Copy the generated token
* Use it in **TokenProvider** implementation.

> You can encrypt, save it anywhere, or get it from network request, but the responses of `getToken()` has to be plain text wit the token