# Cyber Security

## Confirm authorization and scope

- Confirm the user owns the website or server, or has written permission from the owner, before any check runs.

- Stop and ask for clarification when ownership or permission is unclear, and do not proceed on a third party system without that permission.

- Agree the exact scope in writing before starting, such as the domain, subdomain, IP address, URL list, and whether it is a website check, a server check, or both.

- Agree what is out of scope, such as production disruption, load testing, login testing, or third party services linked from the site.

- Untuk audit kode sumber di folder proyek, gunakan skill security-audit, bukan skill ini.

## Gather baseline information

- Record the target, date and time of the audit, and the tools used, so the report can be repeated later.

- Use `muse.exec` with read only commands for the first pass, such as `curl -I` for headers, `curl -s` for a page fetch, `openssl s_client` for TLS details, and `dig` for DNS records.

- Use `browser.open` and `browser.search` to check public pages and current guidance for a software version when a version number is found.

- Save raw evidence for each check, such as the header output or certificate dates, and separate observed facts from your interpretation.

## Check headers, HTTPS, and outdated software

- Check for the presence and value of Strict-Transport-Security, Content-Security-Policy, X-Content-Type-Options, Referrer-Policy, and Permissions-Policy, and check X-Frame-Options or frame-ancestors inside Content-Security-Policy.

- Check whether the Server and X-Powered-By headers disclose detailed version numbers that should be hidden.

- Check that HTTP redirects to HTTPS, that the certificate is valid and not close to expiry, that the certificate matches the hostname, and that only modern TLS versions are offered.

- Check cookie flags on session cookies for Secure, HttpOnly, and SameSite.

- Identify the web server, CMS, framework, and language versions from headers, page source, and public files the owner has authorized you to read, then compare them with supported and end of life information from the vendor.

- Flag outdated or end of life software as a finding, and name the current supported version when you can verify it from the vendor source.

## Check common defensive findings

- Check for mixed content, missing HTTPS on login or form pages, and forms that submit over an insecure connection.

- Check for directory listing, publicly reachable backup or configuration files, and exposed version control folders by reporting their HTTP status only, without downloading or using their contents beyond what the owner authorized.

- Check CORS headers for overly broad values, such as a wildcard origin combined with credentials.

- Review server hardening at a checklist level when the owner gives you access or output to review, covering system updates, firewall rules, SSH key only login with root login disabled, least privilege accounts, fail2ban or equivalent, logging, and tested backups.

- Keep every check non intrusive by default, using HEAD and GET requests and configuration review rather than exploit attempts.

## Report findings and prioritize fixes

- Write each finding with a short title, a risk level of Critical, High, Medium, Low, or Informational, the evidence you observed, the impact in plain language, and concrete steps to fix it.

- Order the report by risk, and put the fix with the highest impact first at the top as the recommended starting point.

- Group quick wins separately, such as adding a missing header or hiding a version number, so the owner can act on them without waiting for larger work.

- Include a hardening summary with the next steps in priority order, an owner for each step when known, and a simple way to verify the fix.

- End with a retest plan that repeats the same commands and checks, so the owner can confirm each finding is closed.

- Present the report in Indonesian when the user asks in Indonesian, and keep technical terms in English where that is clearer.

## Boundaries

- Do not attack, exploit, brute force, bypass authentication, run denial of service tests, or use social engineering on any system.

- Do not run invasive vulnerability scans, port scans against systems outside the agreed scope, or credential testing without explicit permission for that specific activity.

- Do not download, keep, or share sensitive data you encounter during a check, and tell the owner at once if you find exposed credentials or personal data.

- Do not apply fixes directly to a production server unless the user explicitly asks you to do that specific change in that session.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Mozilla Observatory](https://observatory.mozilla.org/) for a graded check of headers and TLS configuration. Carry in the exact domain to scan and record the grade and failed tests as evidence.

- [SSL Labs SSL Test](https://www.ssllabs.com/ssltest/) for a deep check of a public TLS endpoint. Carry in the hostname and record the grade, protocol support, and certificate findings.

- [Security Headers](https://securityheaders.com/) for a quick independent check of response headers. Carry in the full URL and compare its result with your own `curl -I` output.

## Alternatives for better results

- Start with the public, non intrusive checks when permission covers the website only, and expand to server configuration review only after the owner provides access or command output.

- Ask for a staging or test address when the production site is sensitive, so checks can run without risk to live visitors.

- Re-run the same audit after fixes are applied and show a before and after comparison, rather than issuing a new unrelated report.
