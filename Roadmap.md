The MSAL Python Roadmap 2019
============================

The MSAL library for Python gives your app the ability to begin using the [Microsoft Cloud](https://cloud.microsoft.com/)
by supporting [Microsoft Azure Active Directory](https://azure.microsoft.com/en-us/services/active-directory/)
and [Microsoft Accounts](https://account.microsoft.com/)
in a converged experience using industry standard OAuth2 and OpenID Connect.
The library will also support [Azure AD B2C](https://azure.microsoft.com/services/active-directory-b2c/).

MSAL Python aims to be the most convenient way to help achieving the goals outlined above.
In order to help more app developers, our work on this library will be from three areas:

* **Functionality Completeness**:
- [x] Feature parity with ADAL Python, including token acquisition and token cache (but with different API and format).
- [ ] The library will also support [Azure AD B2C](https://azure.microsoft.com/services/active-directory-b2c/).
- [ ] Support On-Behalf-Of flow.
- [ ] ADFS 2019
- [ ] ADFS 2016 (TBD)
- [ ] [Feature requests in Github, sorted by thumbs-up](https://github.com/AzureAD/microsoft-authentication-library-for-python/issues?q=is%3Aissue+is%3Aopen+sort%3Areactions-%2B1-desc)


* **Samples for onboarding**:
  Onboarding has been a frequent request when we are maintaining similar SDKs. We hear you!

- [ ] Let [every possible usage scenario](https://docs.microsoft.com/en-us/azure/active-directory/develop/active-directory-authentication-scenarios#application-types-and-scenarios)
  be covered by a sample.
- [x] Provide API reference documentation. [Done](https://msal-python.rtfd.io/).

* **On-demand Release**:
  We do not have a specific release cadence. We do on-demand release often,
  so that you don't need to wait long for a bugfix. Try it by sending us [bug reports](../issues). :-)