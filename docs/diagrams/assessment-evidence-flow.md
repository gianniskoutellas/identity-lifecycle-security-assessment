# Assessment Evidence Workflow

This workflow describes how the reported post-graduation discovery and subsequent portal observations were converted into a bounded IAM governance assessment. It is an analytical process, not a technical testing procedure.

```mermaid
flowchart TD
    A["Reported post-graduation events"]
    B["Webmail and student-benefit access reported"]
    C["Azure portal discovery reported"]
    D["Supplied portal screenshots and inventory entry"]
    E["Record source type, date and provenance"]
    F["Assign evidence ID"]
    G["Separate user statement from screenshot observation"]
    H["Record limitations and unknowns"]
    I["Map observations to IAM control objectives"]
    J["Describe conditional risk scenarios"]
    K["Identify evidence needed for validation"]
    L["Prepare findings and recommendations"]
    M["Cross-document consistency review"]
    N["Privacy, authorisation and disclosure review"]
    O["Portfolio deliverables"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L --> M --> N --> O
```

## Evidence classification

The evidence register distinguishes:
- **User-reported event:** An event or action described by the account holder, not independently verified unless a supporting artefact is identified.
- **Portal screenshot transcription:** A value or state displayed in supplied portal material, not an exported configuration record.
- **User-supplied inventory entry:** An entry supplied by the account holder from an inventory record.

The provenance field identifies the source type and date where known. It does not assign a confidence score.

## Interpretation safeguards

- A user-reported event is not a raw authentication record.
- A screenshot transcription is not a tenant export.
- Azure portal access does not establish Azure resource permissions.
- An access-denied response is a coverage limitation, not proof of weak configuration.
- A control mapping is not proof of implementation or failure.
- A conditional risk scenario is not a confirmed incident.
