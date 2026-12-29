# Claude Desktop: what the December 2026 device check collected

**Free viewer checklist · Updated December 29, 2026.** This is an independent summary of Anthropic's own explanation, not an independent audit of its software. [Read the official notice and current update guidance](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude).

## 1. Could my account have been included?

Anthropic says the desktop test ran December 15–27 and reached less than 10% of users on personal Free, Pro, Max or Ultra plans who used the desktop app. A personal account on a work computer may qualify. Team and Enterprise plans, API usage, terminal-based Claude Code, third-party installations and Claude for Government were excluded. The presence of an Umber Finch file alone does not establish that a check occurred.

## 2. What was collected, according to Anthropic?

The reported information differed across devices:

| Category | Examples |
|---|---|
| Device identity | Computer identifiers, equipment serial numbers, and TPM public keys |
| Hardware | CPU, RAM, GPU and storage model |
| Security and OS | OS release, drive encryption and antivirus state |
| Network | Type of connection and whether a proxy or VPN was detected |
| Locale | Country, language and time zone |
| Management | Whether remote access occurred or a workplace/school managed the device |
| Installed utilities | Presence of certain device-masking tools |

The company says identifiers were hashed locally before transmission, except its own generated public key, which it hashed before storing. Hashing is not the same thing as making data anonymous.

## 3. What was not collected?

Anthropic says this test excluded chat conversations, document contents and typed input. It says the check did not permit device control. The company nevertheless acknowledged that the included code had more access capability than it needed. This is a claim about this specific test, not a promise about all other app features or policies.

## 4. What should I do?

- [Get the official Desktop update](https://claude.ai/download). The notice lists minimum reversal versions: stable **20.3155.2**, latest **20.9373.0**, staggered **19.39161.8**. Prefer the current official build rather than downloading an old build.
- Desktop normally updates automatically. For IT-managed machines, ask your administrator to deploy the update. If using Linux with apt, follow the vendor's official update procedure. Do not download an unofficial patch.
- For iOS/Android, Anthropic says related checks are off and the code will be removed in forthcoming store updates. Install those updates when available.
- According to Anthropic, deletion of test data is under way, except where retention is legally required. No action is required to request that test-data deletion; the notice does not establish individual deletion completion.

**Takeaway:** An application can have device-level visibility without reading the conversation contents. Check the purpose and scope of that visibility and keep software updated.

Source: [Claude Help Center — official fraud prevention test notice](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) (checked December 29, 2026). This page is for general education, not personalized security advice. No sign-up, payment or follow required.

