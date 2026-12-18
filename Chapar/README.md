# Chapar

## Offline Neural Translation & Email Forensics

Chapar is a Python-based forensic investigation utility
designed to support multilingual email analysis using
offline neural machine translation.

The application enables investigators to examine foreign
language email content without transferring sensitive
messages to external translation services.

## Conceptual Architecture

```mermaid
flowchart LR
    A[MBOX Input] --> B[Message Parser]
    B --> C[MIME and Encoding Analysis]
    C --> D[Text Extraction]
    D --> E[Offline Neural Translation]
    E --> F[Translated Mailbox]
    B --> G[Original Evidence Preserved]
```

## Key Capabilities

- MBOX mailbox processing
- MIME and character encoding handling
- Offline neural machine translation
- Multilingual email investigation
- Read-only inspection of original messages
- Export to separate translated mailboxes

## Security and Privacy

- Local processing without external translation APIs
- Preservation of original mailbox evidence
- Reduced external exposure of sensitive email content
- Separation of source evidence and translated output

## Technology Stack

- Python
- Argos Translate
- MBOX
- MIME
- Neural machine translation

## Applications

- Email threat research
- Phishing investigation
- Multilingual security analysis
- Digital forensics
- Privacy-sensitive translation workflows

## Project Status

Functional independent engineering utility.
Source code remains private.
