# Digital Forensics Reports

This repository contains two digital forensic investigation reports prepared for
COMP6445 Digital Forensics. The reports examine a fictional corporate data breach
scenario involving a missing laptop, suspected data exfiltration, and attempts to
conceal user activity.

## Reports

| Report | Description |
| --- | --- |
| [Report 1](./report%201.pdf) | Initial forensic examination based primarily on the supplied Windows disk image. |
| [Report 2](./report%202.pdf) | Extended investigation incorporating disk, memory, network, email, access-log, and USB evidence. |

## Investigation Scope

The reports address the following questions:

1. Who used the laptop?
2. Was the laptop used abnormally or were activities concealed?
3. Which internal or external parties may have been involved?
4. Can the authenticity of the leaked files be established?
5. What additional enquiries or examinations should be conducted?

## Evidence Examined

- Windows disk image and file-system artefacts
- Registry hives and local user-account information
- Browser history, downloads, accounts, and autofill records
- Email messages and external communications
- USB device and installation records
- Memory artefacts
- Network packet captures and traffic timelines
- Building access records and supporting case material

## Tools and Techniques

The investigation used digital forensic tools and techniques including:

- Autopsy for disk-image and file-system analysis
- Volatility 3 for memory analysis
- Wireshark for network traffic analysis
- RegRipper for Windows Registry examination
- Cryptographic hashing for evidence-integrity verification
- Timeline reconstruction and cross-source correlation

## Key Findings

The investigation identified Alyx Hamilton as the laptop's primary user. The
extended report evaluates evidence suggesting that another employee may have used
the device during a relevant absence window to access and download sensitive company
files, connect removable storage, communicate with an external party, and remove
artefacts afterward. Conclusions are expressed using the evidential standard and
limitations documented in each report.

## Privacy

The author's name and student identifier displayed on the cover pages have been
redacted from the published copies. The reports retain fictional case names and
technical evidence where required to explain the investigation.

## Disclaimer

This repository is provided for educational and portfolio purposes. The scenario,
organisations, people, and evidence discussed in the reports form part of an academic
digital-forensics exercise. The material should not be treated as a real-world
criminal allegation or professional forensic opinion.

## Academic Integrity

These reports are shared as examples of completed coursework. Current students
should follow their institution's academic-integrity rules and must not reproduce or
submit this work as their own.
