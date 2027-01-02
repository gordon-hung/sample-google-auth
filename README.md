# sample-google-auth

[![Build & Test](https://github.com/gordon-hung/sample-google-auth/actions/workflows/build.yml/badge.svg)](https://github.com/gordon-hung/sample-google-auth/actions/workflows/build.yml) [![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue)](https://deepwiki.com/gordon-hung/sample-google-auth) [![codecov](https://codecov.io/gh/gordon-hung/sample-google-auth/graph/badge.svg?token=DdVkrafzsW)](https://codecov.io/gh/gordon-hung/sample-google-auth) [![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=gordon-hung_sample-google-auth&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=gordon-hung_sample-google-auth) [![OSV-Scanner](https://github.com/gordon-hung/sample-google-auth/actions/workflows/osv-scanner.yml/badge.svg)](https://github.com/gordon-hung/sample-google-auth/actions/workflows/osv-scanner.yml)

**English** | [繁體中文](README.zh-TW.md)

An ASP.NET Core (.NET 11) MVC project that demonstrates third-party sign-in with Google OAuth.
Google is used only once, to obtain the user's identity (email / name / picture).
After sign-in the application issues and manages its own tokens:

| Token | What it is | Lifetime |
|-------|------------|----------|
| Access Token | Issued by the application; silently reissued on the next request after it expires | 15 minutes |
| Refresh Token | The authentication cookie itself; sliding expiration while the user is active | 1 day |

When the cookie has expired or is missing, the user has to go through the full Google sign-in again.

> To observe refresh and expiry quickly by hand, temporarily shorten `AccessTokenLifetime` in `src/SampleGoogleAuth.Web/Services/AppAccessTokenIssuer.cs`
> and `ExpireTimeSpan` in `src/SampleGoogleAuth.Web/Program.cs`.

Design document (Chinese): [`docs/superpowers/specs/2026-07-11-google-auth-design.md`](docs/superpowers/specs/2026-07-11-google-auth-design.md)
Implementation plan (Chinese): [`docs/superpowers/plans/2026-07-11-google-auth-login.md`](docs/superpowers/plans/2026-07-11-google-auth-login.md)

## Create a Google OAuth client

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and create a project if you do not have one
2. Go to "APIs & Services" → "Credentials" → "Create credentials" → "OAuth client ID"
3. Choose "Web application" as the application type
4. Under "Authorized redirect URIs", add `{the URL you actually run on}/signin-google`
   (see `applicationUrl` in `src/SampleGoogleAuth.Web/Properties/launchSettings.json`,
   for example `https://localhost:7252/signin-google`. That file is not in version control, so the port can differ per machine or after scaffolding again.
   It **must match the URL in the browser character for character**, otherwise Google returns `redirect_uri_mismatch`)
5. Copy the `Client ID` and `Client Secret`

## Configure secrets (User Secrets)

Run in `src/SampleGoogleAuth.Web`:

```bash
dotnet user-secrets init
dotnet user-secrets set "Google:ClientId" "<your Client ID>"
dotnet user-secrets set "Google:ClientSecret" "<your Client Secret>"
```

Without them, the placeholder strings in `appsettings.json` still let the project start and serve pages;
only an actual Google sign-in fails, because the client does not exist.

## Run

```bash
dotnet run --project src/SampleGoogleAuth.Web
```

Open the URL shown in the console; you are redirected to the sign-in page.

## Test

```bash
dotnet test
```
