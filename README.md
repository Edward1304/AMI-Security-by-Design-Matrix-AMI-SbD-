# AMI Security by Design Matrix (AMI-SbD)

AMI-SbD maps threats to security requirements, controls, and validation criteria for communications between smart electricity meters and IoT gateways in Advanced Metering Infrastructure (AMI).

The matrix supports a thesis on gateway-centered IoT security. It helps researchers trace each design decision back to a threat and identify the evidence needed to evaluate the control.

## Research scope

The assessment starts when a smart meter prepares a reading for transmission over IPv6. It ends when the gateway accepts or rejects the reading and records its decision. Communication from the gateway to a backend server, data storage, and visualization fall outside the assessment.

```mermaid
flowchart TD
    M["Smart meter"] -->|"Reading over IPv6"| G["IoT gateway"]
    G --> D{"Does the reading meet the security requirements?"}
    D -->|Yes| A["Accept reading"]
    D -->|No| R["Reject reading"]
    A --> E["Record decision"]
    R --> E
```

## How to use the matrix

1. Assign a stable ID to each requirement and identify the asset at risk.
2. Describe the threat and write the requirement as an observable outcome.
3. Specify the proposed control and where it applies, at the meter, the gateway, or both.
4. Define a pass criterion before testing. Include an expected outcome for legitimate traffic.
5. Record the result, configuration version, and evidence reference so another researcher can review the decision.

## Example entries

These examples illustrate the proposed format. All three controls are pending validation.

| ID | Threat | Requirement | Proposed control | Pass criterion |
| --- | --- | --- | --- | --- |
| AMI-01 | Meter impersonation | Only enrolled meters may submit readings. | The gateway checks each authenticated device identity against its enrollment records. | The gateway accepts a valid reading from an enrolled meter and rejects one from an unenrolled meter. |
| AMI-02 | Modification in transit | The gateway must detect changes to protected readings. | The meter applies authenticated encryption and the gateway verifies the authentication tag. | The gateway accepts the original reading and rejects the altered copy in separate test runs. |
| AMI-03 | Duplicate reporting | A reading must count at most once per meter and session. | The meter assigns a sequence number and the gateway tracks previously accepted numbers. | The gateway counts a repeated reading once and accepts the next valid reading. |

## Validation record

For each test run, link the requirement ID to a record like the one below.

| Field | Example or expected value |
| --- | --- |
| Requirement ID | AMI-03 |
| Configuration | Meter firmware version, gateway software version, and policy revision |
| Expected result | One accepted reading for the repeated sequence number |
| Observed result | Pending |
| Evidence | Reference to a sanitized gateway log or test report |
| Status | Pending |

Use **Passed** when the evidence meets the criterion, **Failed** when the observed behavior violates it, and **Inconclusive** when the evidence is insufficient. Keep untested entries marked **Pending**.

Exclude credentials, private keys, real customer identifiers, and household consumption records from published evidence.

## Author

Edward Fabian Goyeneche Velandia
