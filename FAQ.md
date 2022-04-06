## [How to solve the `Correlation failed` authentication error?](#correlation-failed)

[HTTPS](https://web.dev/samesite-cookies-explained/#samesitenone-must-be-secure) is required for authentication cookies validation in modern browsers ([since Chrome version 80](https://www.chromium.org/updates/same-site))

Please make sure the HTTPS connection is [enabled](https://github.com/akunzai/GSS.Authentication.CAS/blob/main/samples/AspNetCoreSample/Startup.cs#L186)

## [How can I support Single Logout (SLO) in cluster-based applications?](#distributed-slo)

You should use distributed cache implementation that can cross-process.

for example:

- [Microsoft.Extensions.Caching.Redis](https://www.nuget.org/packages/Microsoft.Extensions.Caching.StackExchangeRedis)

## [How can I customize the callback location after authentication succeeds?](#customize-redirect)

You can specified the [AuthenticationProperties.RedirectUri](https://docs.microsoft.com/dotnet/api/microsoft.aspnetcore.http.authentication.authenticationproperties.redirecturi) during [Challenge](https://github.com/akunzai/GSS.Authentication.CAS/blob/main/samples/AspNetCoreSample/Pages/Account/Login.cshtml.cs#L30)

or customize the [OnRedirectToAuthorizationEndpoint](https://github.com/akunzai/GSS.Authentication.CAS/blob/main/src/GSS.Authentication.CAS.AspNetCore/Events/CasEvents.cs#L20) event handler during [service registration](https://github.com/akunzai/GSS.Authentication.CAS/blob/main/samples/AspNetCoreSample/Startup.cs#L94).

## [Not receiving user attributes from CAS server](https://github.com/akunzai/GSS.Authentication.CAS/discussions/121)

Please make sure you are using the correct version of CAS protocol, you can not receive user attributes before [CAS protocol 3.0](https://apereo.github.io/cas/6.4.x/protocol/CAS-Protocol-Specification.html#28-p3servicevalidate-cas-30)
