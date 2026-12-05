# Malicious browser extensions
ID: SAT1052

## Tactics
* Execution
* Persistence
* Credential access

## Summary
A browser extension runs inside the target's browser with whatever permissions it was granted at install time. With broad host permissions and the `cookies` or `scripting` permissions, an extension can read and modify every page the user visits, read session cookies for any site, and capture what the user types into login forms. An adversary who controls an installed extension can therefore take over the target's authenticated sessions in SaaS applications without phishing a password or bypassing MFA, in a similar way to [session cookie theft](/techniques/session_cookie_theft/description.md).

Adversaries rarely need the target to install something obviously suspicious. Common routes are:

* **Hijacking a legitimate extension.** The adversary compromises the developer's extension store account and publishes a malicious update. Browsers update extensions automatically, so every existing user receives the malicious version without any action on their part. In the December 2024 campaign that compromised the Cyberhaven extension and dozens of others, developers were sent [consent phishing](/techniques/consent_phishing/description.md) emails that granted a malicious OAuth app access to their Chrome Web Store accounts.
* **Buying an extension.** Popular extensions can be bought from their developers outright, after which the new owner can ship any update they like. The Great Suspender, with over two million users, was removed from the Chrome Web Store as malware in 2021 after an ownership change.
* **Publishing a benign extension first.** The extension builds up users and reviews while it is clean, and the malicious behavior arrives later in an update, or is loaded at runtime from a remote server so that store review never sees it.

Because an extension's code can change silently with each update, an extension that was reviewed and allowed when installed is not necessarily the same code that runs today. Extensions removed from a store can also remain installed and active in browsers that already have them.

## Examples
* [Cyberhaven and other compromised Chrome extensions (BleepingComputer)](https://www.bleepingcomputer.com/news/security/cybersecurity-firms-chrome-extension-hijacked-to-steal-users-data/)
* [The Great Suspender removed as malware (The Register)](https://www.theregister.com/2021/01/07/great_suspender_malware/)

## References
* [Attack campaign targeting browser extensions - LayerX](https://layerxsecurity.com/blog/attack-campaign-targeting-browser-extensions)
* [Chrome extension permissions - Chrome for Developers](https://developer.chrome.com/docs/extensions/reference/permissions-list)
* [MITRE ATT&CK - Software Extensions: Browser Extensions](https://attack.mitre.org/techniques/T1176/001/)
