# LogShield

Mask sensitive data in security logs on your own machine before you share them with an AI assistant, a vendor or a ticket. Built for Security information and event management (SIEM) work with FortiSIEM raw messages, XML and JSON events.

Author: **Yousef Madi** ([@Y68Q](https://github.com/Y68Q))

## Why it is safe to use on confidential logs

- One HTML file. No server, no install, no dependencies.
- The page ships with a Content-Security-Policy of `default-src 'none'`, so the browser blocks every network request from it.
- Nothing is written to disk. Tokens live in memory until you wipe the session or close the tab. Saving settings is optional and never includes logs or tokens.

## Quick start

1. Download `logshield.html` and open it in Chrome, Edge or Firefox.
2. Paste a log or drop a file, then press **Ctrl+Enter**.
3. Copy the masked output and use it anywhere.
4. Paste the AI reply into **Restore from AI reply** to swap tokens back to the real values.

## Example (all values are fake)

Input:

```
2026-01-15T08:00:01Z SRV01.corp.example 10.20.30.40 agent [customer]="Acme" [msg]="10.20.30.55 - - \"GET /portal/login HTTP/1.1\" 200 512 user=\"jdoe\""
```

Output:

```
2026-01-15T08:00:01Z {HOST_1} {IP_INT_1} agent [customer]="{ORG_1}" [msg]="{IP_INT_2} - - \"GET /portal/login HTTP/1.1\" 200 512 user=\"{USER_1}\""
```

The same value always gets the same token, so correlation across lines and across later pastes still works.

## What it masks

| Class | Examples |
|---|---|
| Secrets (always on, never stored) | passwords, tokens, API keys, JWT, Bearer and Basic, cookies, private keys, credentials in URLs |
| Identity | usernames, DOMAIN\user, emails and UPNs, SIDs (RID kept), profile folders, customer or tenant names |
| Infrastructure | internal and public IPv4, IPv6, MAC, hostnames, FQDNs, UNC servers, GUIDs, device serials |
| Personal data | payment cards (Luhn), IBAN (checksum), SSN, international phone numbers, Qatar ID style numbers |
| Email content | subject fields and Subject: header lines |

Kept on purpose for hunting value: timestamps, ports, status codes, event IDs, user agents, file hashes, process paths, command lines and well-known accounts such as Administrator and SYSTEM.

## Features

- Field-aware masking for FortiSIEM `[key]="value"`, key=value, JSON, XML and Windows event text.
- Separate token families for internal and public IPs.
- Catches the same value in free text once it has been masked in a field.
- Leak check on the output plus clickable suggestions for internal app names.
- Token map export and import to continue a session later.
- Custom keyword list, never-mask list and extra field names.
- Presets for Balanced, Strict (sharing outside the company) and Hunting friendly (keeps public IPs).
- Built-in self-test with fake logs, so you can verify the engine in one click.
- Copy warns you when the leak check still has findings.
- Email subject masking for Subject fields and header lines.

## Limits

- Pattern masking cannot know that a bare word is private. Use the keyword list.
- Positional formats such as Palo Alto CSV have no field names.
- Always skim the masked output once before sharing it.
- Generic parsers are heuristic. Test on your own log sources before relying on it.

## Roadmap ideas

- More built-in test fixtures per device type (PAN-OS, Entra, Office 365).
- Per-source profiles that know field names and positions.
- Format-preserving masking option for tools that validate IPs.
- Reversible keyed hashing as an alternative to counters.
- Command-line version for batch masking of exported files.

## License

MIT. See [LICENSE](LICENSE).
