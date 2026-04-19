# STRIDE Threat Model — Hotel IoT Water System

**Client:** Grand Marina Hotel  
**System:** Hydroficient HYDROLOGIC Water Monitoring System  
**Analyst:** Fabella Terry  
**Date:** March 2026  
**Externship:** Hydroficient IoT Cybersecurity Externship

---

## Overview

Full STRIDE threat model for a 500-room luxury hotel running Hydroficient's IoT water management system. Three devices are installed across the property — Main Building, Pool/Spa, and Kitchen/Laundry — tracking water pressure and flow and sending updates to an operations dashboard. This assessment identifies threats across all four system components and provides risk-ranked mitigations.

## System Components Assessed

| Component | Description |
|---|---|
| IoT Sensor Devices | Field-deployed water flow sensors transmitting MQTT data |
| Cloud Platform | Central broker and data processing backend |
| Web Dashboard | Staff-facing monitoring and control interface |
| Remote Controls | Gate and valve actuators receiving operator commands |

## STRIDE Analysis Summary

| Threat Category | Example Finding | Risk Level |
|---|---|---|
| **S**poofing | Unauthorized device impersonating a legitimate sensor | High |
| **T**ampering | Attacker injecting false sensor readings in transit | High |
| **R**epudiation | No audit trail for sensor data submissions | Medium |
| **I**nformation Disclosure | Plaintext MQTT exposing flow rates and credentials | High |
| **D**enial of Service | Connection flooding exhausting broker resources | Medium |
| **E**levation of Privilege | Client subscribing to unauthorized MQTT topics | Medium |

## Key Findings

- MQTT transmitted in **plaintext** over port 1883 — all sensor data visible to network observers
- **No device authentication** — any client with broker address can connect and publish
- **No message integrity verification** — readings can be altered in transit without detection
- Dashboard accessible without **MFA enforcement** on admin accounts

## Recommended Mitigations

1. Enforce TLS encryption on all MQTT traffic (port 8883)
2. Implement mutual TLS (mTLS) for device identity verification
3. Deploy ACL-based topic permissions per device
4. Enable broker-level logging for full audit trail
5. Require MFA on all dashboard admin accounts

## Frameworks Referenced

- STRIDE Threat Modeling
- NIST CSF 2.0 (Identify function)
- IEC 62443 (Industrial IoT security)

## Artifacts

| File | Description |
|---|---|
| `Fabella_Terry-Threat_Model_.docx` | Full STRIDE threat model report |

---

**Author:** Fabella Terry | AWS Certified Cloud Practitioner  
**Target Domain:** IAM Governance & GRC | IoT Security
