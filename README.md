# IdentityServer

A self-hosted OAuth 2.0 / OpenID Connect authorization server built on **.NET 10**, meant as a
drop-in replacement for a discontinued **IdentityServer4** deployment.

It does **not** use the IdentityServer4 (or Duende IdentityServer) packages. The OAuth2/OIDC
protocol engine is [OpenIddict](https://documentation.openiddict.com/) — open-source, actively
maintained, and the community-standard migration path away from IdentityServer4. User/Role/Claim
storage uses the **exact same schema ASP.NET Core Identity always uses** (`AspNetUsers`,
`AspNetRoles`, `AspNetUserRoles`, `AspNetUserClaims`, `AspNetUserLogins`, ...), so it plugs into an
existing Identity-backed database. OpenIddict adds its own tables to the same database
(`OpenIddictApplications`, `OpenIddictAuthorizations`, `OpenIddictScopes`, `OpenIddictTokens`) to
store clients/scopes/tokens — this mirrors how IdentityServer4 kept `Clients`/`PersistedGrants`
alongside your Identity tables.
