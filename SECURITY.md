# Security Policy

Thank you for helping keep NSL.SH and the people who use it safe.

## Trust model: what can NSL.SH see?

NSL.SH brings your own server or NAS online. The box is yours: it runs on your hardware, under your control.

- **No access to your box.** NSL.SH has no SSH key, account or password on a self-hosted box. SSH is remote command-line access to a server. Check with `cat ~/.ssh/authorized_keys` on your box.
- **Routing data only.** The nsl.sh service knows your domain names and your box's IP address, so it can route traffic to you. It does not store your app data, files or passwords.
- **Encryption.** With dot addresses (`app.you.nsl.sh`), the HTTPS certificate lives on your box, so traffic is decrypted only on your box. Dash addresses (`app-you.nsl.sh`) go through the nsl.sh gateway; they are being phased out. Details: https://docusaurus-yunderateam.nsl.sh/docs/concepts/tls-and-privacy
- **Tunnel.** If your box has no public IP, traffic goes through a tunnel encrypted with WireGuard.
- **Updates.** Boxes update automatically through the nightly self-check. You can turn this off (`MESH_AUTO_UPDATE=false`) and update manually.
- **You can leave at any time.** Everything is open source. You can stop using nsl.sh and keep your box, your apps and your data.

Using a managed Yundera server instead? Its full trust model, with every claim numbered (C1 to C9) and how to check it, is here:
https://docusaurus-yunderateam.nsl.sh/docs/trust-and-access

If you find that the code contradicts one of these statements, report it as a vulnerability (see below).

## Reporting a vulnerability

**Please do not open a public issue for a security problem.** Report it privately, by either:

1. **GitHub private reporting (preferred):** open the repository's **Security** tab and click **Report a vulnerability**.
2. **Email:** contact@yundera.com, with the subject line starting with `[SECURITY]`.

Please include:

- the component and version (or commit) affected
- what an attacker can do, and the conditions needed
- steps to reproduce, or a proof of concept
- any suggested fix, if you have one

You can write in English or French.

## What happens next

| Step | Our target |
| --- | --- |
| We acknowledge your report | within 3 working days |
| We confirm the issue and its severity | within 7 days |
| Fix released, for critical and high severity | within 30 days |
| Fix released, for medium and low severity | in the next regular release |

We keep you informed along the way and agree a disclosure date with you. Once the fix is out, we publish a GitHub security advisory and credit you, unless you prefer to stay anonymous. If no fix is possible within 90 days, we will still disclose the issue together, with the best mitigation available.

## Supported versions

| Component | Receives security fixes |
| --- | --- |
| NSL.SH box template (`mesh-router-template-root`) | the `stable` channel; boxes on automatic updates get fixes with the nightly self-check |
| Maison, Files and other box components | the latest release |
| NSL.SH routing service (gateway, backend, nameserver) | the running service at nsl.sh, patched by us |

If you disabled automatic updates (`MESH_AUTO_UPDATE=false`), re-run the installer to get a fix.

## Scope

**In scope:** every repository in the [NSL-SH organization](https://github.com/NSL-SH) and the [Yundera organization](https://github.com/Yundera), the nsl.sh routing service (gateway, backend, nameserver), and any mismatch between the code and the trust model above. This includes one user's box or traffic being reachable by another nsl.sh user.

**Out of scope:**

- vulnerabilities in the apps you run on your box (Immich, Nextcloud, Jellyfin and others): please report those to their own maintainers. Tell us too if our packaging makes the problem worse.
- denial of service by sheer traffic volume, spam, and social engineering of our team
- reports from automated scanners with no demonstrated impact

## Testing safely

Test only against a box you own, or our demo at demo.nsl.sh. Do not access other users' data, degrade the shared nsl.sh service, or keep any data you come across. If you act in good faith and follow this policy, we will not take legal action against you, and we will treat your research as authorized.
