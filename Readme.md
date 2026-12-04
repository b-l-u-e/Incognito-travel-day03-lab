# Incognito Travel Walkthrough

**Lab:** Hack Smarter Labs: Incognito travel

**Objective:** Take over the admin account and capture the flag

**Summary:** Cognito lets any authenticated user change their own email attribute using nothing but their own access token. But the app's backend identifies users by email rather than the immutable `sub` chain, and does so case insensitively while Cognito's alias-uniqueness check is case-sensitive. Registering a case variant of victim's email (Cory@... vs cory@...) is accepted by Cognito as a distinct string but gets matched to the victim's record by the backend, handling over their session.

What Amazon Cognito actually is

Cognito has two distinct components that are easy to conflate but behave very differently in testing:

1. User Pools — the actual identity provider (IdP). This is what handles sign-up, sign-in, password policies, MFA, and issues JSON Web Tokens (JWTs). When people say "Cognito auth," they usually mean User Pools.

2. Identity Pools (Federated Identities) — this is the authorization layer that exchanges tokens (from a User Pool, Google, Facebook, SAML, etc.) for temporary AWS credentials (via STS) that let the client talk directly to AWS services (S3, DynamoDB, API Gateway, etc.) with an IAM role attached.

> to be continued....

Tools used: `curl`, browser DevTools(Network Tab, page source) and AWS CLI (Cognito-idp)

Shout out to https://0xb0b.gitbook.io/writeups/hack-smarter-labs/2026/incognito-travel
