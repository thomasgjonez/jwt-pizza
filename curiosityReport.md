# Curiosity Report: Dynamic Database Secrets with HashiCorp Vault

## Why I Got Curious

I've always been curious about how we protect secrets when deploying apps. GitHub Secrets has been interesting to learn about, but having the same username and password to access the database seems risky. I've heard of HashiCorp Vault before when it comes to safeguarding secrets, and I wanted to explore it more to see what solutions it offers.

## Background

Most applications authenticate to their database with a static secret: a single username and password that gets created once, copied into a config file or a CI secret store like GitHub Secrets, and then used by every instance of the app for months or years. That makes the password a valuable target. If it leaks through a committed `.env` file, a log message, or even a former teammate, the attacker has the same access the app does, for as long as nobody notices. Rotating it is painful because every service sharing it has to be updated at once, so in practice it rarely happens. And because everything uses the same login, the database's logs can't tell you which instance or person actually used it.

Dynamic secrets flip this model. Instead of storing a password, the app asks a secrets manager for credentials when it needs them, and the manager creates a brand new database user just for that request, with a short time-to-live(TTL). When the lease expires or is revoked, the user is deleted. A leaked credential is only useful for minutes or hours, it can be killed instantly without affecting anyone else, and every credential traces back to a specific request. This shrinks the blast radius of a leak, and my experiments test how well that promise holds up in practice.

## Setup

The setup has two containers: a MySQL 8.0 database with a small `pizzas` table, and HashiCorp Vault running in dev mode. Dev mode runs Vault in memory, already unsealed, with a fixed root token, which is convenient for experimenting but not safe for production. A setup script enables Vault's database secrets engine and gives Vault the MySQL root login so it can create and delete users. It then defines a role called `demo-app` that controls what each temporary user looks like: the SQL Vault runs to create it, the permissions it gets (only `SELECT` and `INSERT` on the `demo` database), and how long it lives. I set the default TTL to 2 minutes and the max TTL to 5 minutes so I could watch credentials expire without waiting hours. MySQL is exposed on port 3307 so it doesn't conflict with a local MySQL install.

```bash
cd vault-demo
chmod +x setup.sh
./setup.sh

# request a temporary database login
docker compose exec vault vault read database/creds/demo-app
```

## Experiments

### 1. Credential Lifecycle

This is a standard experiment to test the lifecycle of credentials. I first had Vault create a MySQL user with a 2-minute lease, took a screenshot, and then checked again after 2 minutes to see if the user disappeared from the table.

![Vault creates a temporary user that appears in MySQL](1_1.png)

After roughly 2 minutes, the credential expired and the user was no longer listed in the MySQL table. This demonstrates how secrets can be given expiration dates.

### 2. Revoking a Leaked Credential

First, I created a new credential and confirmed the user existed in MySQL.

![New credential created and listed in MySQL](2_1.png)

Then I revoked the lease. The user was immediately gone from the MySQL table without waiting for the TTL.

![Lease revoked and user removed from MySQL](2_2.png)

Next, I tested what happens if you try to renew a lease that has already expired.

![Renewing an expired lease fails with "lease not found"](2_3.png)

Whenever a credential expires, Vault deletes it, so renewing it leads to the error above. However, if you renew it before it expires, the renewal works, with the caveat that it can never last longer than the 5-minute max TTL from when it was created.

### 3. Open Connections After Expiration

For this experiment, I used two terminals. In the first, I created a credential, logged in to MySQL as that user, and ran a query (shown in the second screenshot below). Leaving that session open, I used the second terminal to revoke the credential and check whether the session was still connected.

![Lease revoked while the session is still open, shown in the MySQL process list](3_1.png)

Back in the first terminal, I tried using the same open connection, then logged out and tried to log back in with the same credentials.

![Queries in the open session and a failed login attempt with the revoked credentials](3_2.png)

**Results:** The open session was still allowed to execute queries and commands after the credential was revoked, but once I logged out, I couldn't log back in because the credential had been revoked.

### 4. An App That Gets Credentials from Vault

I ran a small Node app that requests a credential from Vault with a 2-minute lifespan and opens a new database connection every 20 seconds. Once the credential expired, the app's next query was denied.

![App log as its credential expires](4_1.png)

To simulate a quick response to a leaked credential, I revoked every `demo-app` lease while the app was running.

![Revoking every demo-app lease while the app is running](4_2.png)

The revocation worked: the log shows the next query failing with the revoked credential.

![App log showing the query denied after revocation](4_3.png)

**Takeaway:** With the static password approach, changing the password would break every app until someone updated the config files and redeployed. The app I built requests new credentials on its own instead. The downside of dynamic secrets is the added complexity: the app has to be engineered to handle expiring credentials.

## Vault vs. GitHub Secrets

GitHub Secrets and Vault solve different parts of the problem. GitHub Secrets gets a secret into a CI/CD pipeline safely: the value is encrypted, hidden in logs, and can't be read back from the UI. But the secret itself is still static. Vault manages the secret's whole lifecycle while the app is running: it creates credentials on demand, expires them, and can revoke them instantly.

|                       | GitHub Secrets                                              | HashiCorp Vault (dynamic secrets)                        |
| --------------------- | ----------------------------------------------------------- | -------------------------------------------------------- |
| Credential lifetime   | Until someone changes it                                    | Minutes to hours (TTL), then deleted                     |
| Rotation              | Manual: change the DB password, update the secret, redeploy | Automatic: every request gets a new user                 |
| Responding to a leak  | Change the password everywhere it's used                    | One `vault lease revoke` command                         |
| Who used a credential | Every instance shares one login                             | Each credential is a unique DB user tied to one request  |
| Where it's used       | GitHub Actions workflows                                    | Any app or service that can call Vault's API             |
| Setup and cost        | Built into GitHub, nothing to run                           | A separate service to deploy, secure, and keep available |

They aren't mutually exclusive, either. A realistic setup could use GitHub Actions to deploy the app, then have the app request its database credentials from Vault at runtime, so no long-lived database password is ever stored in GitHub at all.

## Limitations

**Open sessions survive revocation.** Experiment 3 showed that revoking a credential doesn't end a session that's already connected. The MySQL docs confirm this is intentional: `DROP USER` doesn't close open sessions, and the drop only takes effect once the session ends. So if an attacker is already connected when a leak is discovered, revoking the lease won't kick them out. An admin would also need to kill their connections, and apps should keep connection lifetimes short so this window stays small.

**The "secret zero" problem.** The app still needs something to authenticate to Vault. In my demo, `app.js` has the Vault root token hard-coded, which is exactly the kind of static secret this whole approach tries to avoid. In production, Vault has auth methods built for this, like AppRole or authenticating with the platform's own identity (AWS IAM or Kubernetes service accounts), but some initial trust always has to come from somewhere.

**Vault becomes critical infrastructure.** If Vault is down, apps can't get new credentials, so every app that depends on it stops working once its current credentials expire. In production, Vault has to be run as a highly available, backed-up, and properly unsealed service, which is a lot more work than the in-memory dev mode I used.

**More complexity in the app.** As Experiment 4 and the TLS issue below showed, apps have to be written to handle expiring credentials and need TLS to the database. Adding Vault to an existing app like JWT Pizza would take real changes, not just a config swap.

## Misc Findings

When I first ran the Node app, every query failed with an error about `caching_sha2_password` needing the server's RSA public key. MySQL 8 uses `caching_sha2_password` by default, and the first time a user logs in, MySQL has to do a full password check, which it only allows over an encrypted connection (or by sending the server's public key, which the `mysql2` library disables by default because someone on the network could swap in their own key and steal the password). Since every Vault credential is a brand-new user, every login is a first login, so the app hit this on every connection. The `mysql` command line in Experiment 3 didn't have this problem because it ran inside the container and connected through a local socket, which MySQL treats as secure. I fixed it by enabling TLS in the app's connection options (`ssl: { rejectUnauthorized: false }`, since MySQL uses a self-signed certificate locally). The takeaway is that dynamic secrets effectively require TLS between the app and the database, which is a real deployment detail the Vault docs don't emphasize.

## References

- HashiCorp, "Database secrets engine." https://developer.hashicorp.com/vault/docs/secrets/databases
- HashiCorp, "MySQL/MariaDB database secrets engine." https://developer.hashicorp.com/vault/docs/secrets/databases/mysql-maria
- HashiCorp, "Lease, renew, and revoke." https://developer.hashicorp.com/vault/docs/concepts/lease
- Oracle, "MySQL 8.0 Reference Manual: DROP USER Statement." https://dev.mysql.com/doc/refman/8.0/en/drop-user.html
- Oracle, "MySQL 8.0 Reference Manual: Caching SHA-2 Pluggable Authentication." https://dev.mysql.com/doc/refman/8.0/en/caching-sha2-pluggable-authentication.html
- GitHub, "Using secrets in GitHub Actions." https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions

**Please note that Claude helped me format this report along with polish the grammar, but it remains my work and thoughts**
