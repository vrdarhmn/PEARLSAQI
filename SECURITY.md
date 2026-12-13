# Security

## Reporting a problem

If you find a security issue in PEARLSAQI, please report it privately: open the **Security** tab of this repository and choose **Report a vulnerability**. Please don't open a public issue for it.

Include what you found, how to reproduce it, and what someone could do with it. You'll get a reply as soon as possible, and the fix will credit you if you'd like.

## What's in place

- No secrets in the repository. The only key, the optional `AQICN_TOKEN`, lives in environment variables; `.env.example` shows names only.
- Visitors can't change any data: the API opens the database read-only. Only the GitHub Actions pipelines update it.
- Every call to an outside data service has a time limit, so a slow or unreachable service can't hang the API.
- GitHub secret scanning, push protection, CodeQL and Dependabot watch the code and its dependencies.

## Supported version

Only the live dashboard and the latest `main` branch get security fixes.
