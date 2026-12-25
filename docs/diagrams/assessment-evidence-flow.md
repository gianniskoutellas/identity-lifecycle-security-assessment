# Assessment Evidence Workflow

This workflow describes the analytical process used in the case study. It is not a technical testing procedure.

```mermaid
flowchart TD
    A["Source material"] --> B["Record source type and date"]
    B --> C["Assign evidence ID"]
    C --> D["Classify observation status"]
    D --> E["Separate source statement from interpretation"]
    E --> F["Record limitations and unknowns"]
    F --> G["Map to IAM control objective"]
    G --> H["Describe conditional risk scenario"]
    H --> I["Identify evidence needed to validate"]
    I --> J["Draft findings and recommendations"]
    J --> K["Cross-document consistency review"]
    K --> L["Privacy, authorisation and disclosure review"]
    L --> M["Portfolio deliverables"]
```

## Evidence classification

The evidence register uses **Recorded Observation** for source-reported or screenshot-displayed observations. This label does not mean independent reproduction.

The provenance field identifies the source type, including:
- User-confirmed statement.
- Handoff summary.
- Screenshot transcription.
- Portal screenshot transcription.
- Configuration note.
- Local archive report.

Other classifications identify a potential issue, an unverified hypothesis, a not-reproducible test, a lab result or scope history. No lab results are included in this case study.

## Interpretation safeguards

- Provenance is not a confidence score.
- A screenshot transcription is not a tenant export.
- A handoff summary is not a raw protocol transcript.
- An access-denied response is a coverage limitation, not proof of weak configuration.
- A control mapping is not proof of implementation or failure.
- A conditional risk scenario is not a confirmed incident.
