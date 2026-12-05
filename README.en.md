# Ghost Vault

**A digital vault for companies' most sensitive data, guarded by AI agents.**

*A project by Glava Volya (Spoon)*

[Version française](README.md)

## How it works

Patents, banking records, strategic documents: Ghost Vault keeps them safe on the company's own server. Nothing leaves the vault without the approval of two people, for example the CEO and a director. A recovery key makes it possible to retrieve or replace a lost key.

AI agents watch over the vault around the clock, learn from every intrusion attempt, and let no one read its contents, not even the administrator. A file is only readable at a legitimate exit, and it stays usable for a limited time only.

## Architecture

```mermaid
flowchart LR
    subgraph Company["Company server"]
        direction LR
        subgraph Vault["Vault"]
            D[("Encrypted data")]
        end
        A{{"AI monitoring agents"}}
        L1["Decoy"] & L2["Decoy"]
    end
    CEO(["CEO"]) -- approval --> V{"Two-person approval"}
    Dir(["Director"]) -- approval --> V
    R(["Recovery key"]) -. replaces a lost key .-> V
    V --> D
    D -- "legitimate exit, time-limited" --> U(["Recipient"])
    A -. watch .-> Vault
    L1 & L2 -. alarm on any contact .-> A
    D -- encrypted backups --> B[("Customer's data bank")]
```

*Conceptual diagram only: it does not describe the code or any real infrastructure.*

## Defense in depth

Decoys around the real vault raise the alarm at the slightest contact. The disk is protected against physical theft, and encrypted backups are sent to the data bank of the customer's choice.

## A turnkey product

Software that the customer configures on their own, with no way to get inside the vault. Optional: a physical key on a card that you snap in two.

## Current status

Working prototype, tested with dummy data. Encryption relies on proven open-source libraries, never on homemade code.

## License

All rights reserved. This repository is a showcase: the code is neither published nor reusable without the author's written permission. See [LICENSE](LICENSE).
