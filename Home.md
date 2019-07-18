Microsoft Authentication Library (MSAL) for Python gives your app the ability to begin using the [Microsoft Cloud](https://cloud.microsoft.com/)
by supporting [Microsoft Azure Active Directory](https://azure.microsoft.com/en-us/services/active-directory/)
and [Microsoft Accounts](https://account.microsoft.com/)
in a converged experience using industry standard OAuth2 and OpenID Connect.
The library will also support [Azure AD B2C](https://azure.microsoft.com/services/active-directory-b2c/).

MSAL Python aims to be the most convenient way to help achieving the goals outlined above.
In order to help more app developers, our work on this library will be from three areas:

* **Roadmap**:
- [x] Feature parity with ADAL Python, including token acquisition and token cache (but with different API and format).
- [ ] [Planned milestones, sorted roughly in release order](../milestones?direction=asc&sort=title&state=open)
- [ ] [Feature requests in Github, sorted by thumbs-up](../issues?q=is%3Aopen+label%3Aenhancement+sort%3Areactions-%2B1-desc)

* **Samples for onboarding**:
  Onboarding has been a frequent request when we are maintaining similar SDKs. We hear you!

- [ ] Let [every currently-supported usage scenarios be covered by a sample](https://github.com/AzureAD/microsoft-authentication-library-for-python/tree/dev/sample).
  (There may be [more usage scenarios](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-app-types) that this library does not currently support, though.)
- [x] Provide [API reference documentation](https://msal-python.rtfd.io/). The documented APIs are official public interface maintained with [Semantic Versioning](https://semver.org/) approach. Other undocumented internal helpers are subject to change without ahead notice.

* **On-demand Release**:
  We do not have a specific release cadence. We do [on-demand release often](../releases),
  so that you don't need to wait long for a bugfix. Try it by sending us [bug reports](../issues). :-)
