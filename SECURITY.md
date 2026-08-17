# Secret Handling

## Problem

`application.properties` contained `app.admin-password=SuperSecretPassword123!`.

That file is compiled into `app.jar`, so the secret was not only in git but also in the shipped image, readable by anyone who could pull it:

```sh
docker cp <container>:/app/app.jar . && unzip -p app.jar BOOT-INF/classes/application.properties
```

Anyone with repo **read** access or registry **pull** access held the credential, and it is permanent in the commit `f025e5b`.
Secret rotation required a rebuild and a redeploy.

**The password must be treated as compromised and rotated.**

## Fix

The secret is supplied by the runtime environment.

- `application.properties` no longer defines `app.admin-password`. The app fails to start if no value is supplied rather than falling back to any default.
- Local: a gitignored `.env`, injected by docker-compose. `.env.example` documents the required variable.
- **No application code changed.** Where the secret comes from is a deployment concern.
- Other hardening: the container now runs as an unprivileged user (`USER 1000`) instead of root, since secrets are delivered into the container.

## Environments

|            | Source of the value                                                                               |
|------------|---------------------------------------------------------------------------------------------------|
| Local      | Throwaway value in a gitignored `.env`.                                                           |
| CI         | Not needed to build or test. CI authenticates to the cloud via OIDC federation, not a stored key. |
| Production | Azure Key Vault, read via the workload's Managed Identity.                                        |

Same property name, different property source. `spring-cloud-azure-starter-keyvault-secrets`
registers Key Vault as a Spring `PropertySource`, so `@Value("${app.admin-password}")` resolves
from the vault with no code change.

## Noticed, not fixed here

- **Git history.** The password is permanent in commit `f025e5b`. BFG can rewrite commits but it cannot reach existing clones or forks.
  **Rotation is what invalidates the credential.**
- **Authentication is enforced per method**, so any endpoint added later is unauthenticated by default and
  nothing forces the author to protect it. A Spring Security filter chain with 
  `anyRequest().authenticated()` inverts this - every endpoint is protected unless explicitly permitted. This is
  the change I would make next, and it would delete the hand-rolled auth entirely.
