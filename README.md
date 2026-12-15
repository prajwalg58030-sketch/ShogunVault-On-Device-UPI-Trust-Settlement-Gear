# ShogunVault-On-Device-UPI-Trust-Settlement-Gear

### Bidirectional Edge Trust & Settlement Verification for Indian UPI

**Track:** FinTech and Commerce — iQOO Builders Cup (India Edition)  
**Platform:** Android 15/16+  
**Architecture:** C++20 Native Edge Engine + Android Integration  
**Target Devices:** Entry-level Android phones (4 GB RAM) to flagship hardware

---

## 1. Overview

ShogunVault is an Android-first, on-device security layer designed to protect everyday UPI users from payment manipulation and help micro-merchants distinguish payment evidence from confirmed bank credit.

Instead of replacing existing UPI applications or depending on cloud round-trips during live transactions, ShogunVault introduces a lightweight, event-driven verification engine that separates payment security into three independent planes:

1. **Fraud Risk Detection** — identifies suspicious payment circumstances before authorization.
2. **Payment Evidence Verification** — checks receipt integrity and detects suspicious or replayed payment artifacts.
3. **Settlement Confirmation** — identifies recipient-side bank credit using matching bank notification evidence.

> **Core Principle:** A payment screenshot is not a bank credit. Evidence consistency is not settlement confirmation.

### Key Objectives

- Lightweight, event-driven on-device processing.
- Privacy-conscious local fraud-risk analysis.
- Receipt verification using OCR, perceptual hashing, and transaction-reference normalization.
- Hardware-free, vernacular merchant payment notifications.
- Explicit distinction between pending evidence and confirmed recipient credit.
- Offline-capable verification workflows where supported.

---

## 2. The Problem

Everyday UPI users, senior citizens, and micro-merchants face two important challenges in digital payments.

### A. Outbound Payment Manipulation

Scammers can manipulate users through:

- Deceptive UPI collect requests.
- Malicious outbound QR codes.
- Lookalike payment handles.
- Fraudulent e-mandate requests.
- Active-call social engineering.
- Screen-sharing and remote-access applications.

Fast biometric or PIN-based approvals can leave users with little time to recognize manipulation.

### B. Inbound Payment Verification

Small merchants frequently encounter:

- Fake payment screenshots.
- Replayed transaction receipts.
- Payments stuck in a `Processing` state.
- Delayed recipient-side bank notifications.
- Checkout delays while waiting for confirmation.

Repeated transaction-status polling is also subject to NPCI ecosystem controls applicable to participating banks and PSPs.

ShogunVault addresses the handset-side verification gap without claiming to replace authoritative bank or payment-network infrastructure.

---

## 3. Three Decoupled Security Planes

ShogunVault separates three security questions instead of treating every payment-related artifact as proof of successful settlement.

| **Security Plane** | **Core Question** | **Verification Mechanism** | **Output** |
|---|---|---|---|
| **Fraud Risk Detection** | Is the user potentially being manipulated before authorization? | Call-state context, supported payment-intent inspection, behavioral signals, local scam-pattern matching | **Amber/Red:** Risk Advisory |
| **Payment Evidence Verification** | Is the presented receipt structurally consistent and non-replayed? | ROI OCR, pHash, typed reference normalization, duplicate detection | **Blue:** Evidence Consistent — Awaiting Bank Credit |
| **Settlement Confirmation** | Has the recipient received a matching bank-credit notification? | Recipient-side bank notification matching | **Green:** Bank Credit Confirmed |

### Plane 1 — Fraud Risk Detection

**Purpose:** Identify potentially suspicious payment circumstances before the user authorizes a transaction.

Signals may include:

- Active voice-call state.
- Supported screen-sharing indicators.
- Suspicious payment-intent information.
- Collect-request and mandate patterns where observable.
- Lookalike payee identifiers.
- Local multilingual scam-pattern matching.
- Behavioral combinations associated with coercion.

A non-blocking warning interface provides a risk advisory without claiming universal interception of third-party UPI applications.

### Plane 2 — Payment Evidence Verification

**Purpose:** Determine whether a presented payment artifact is structurally consistent, suspicious, forged, or previously encountered.

Components:

- Region-of-Interest OCR.
- 64-bit perceptual hashing (`pHash`).
- Typed transaction-reference classification.
- Composite duplicate detection.
- Amount and timestamp consistency checks.

The interface distinguishes between:

- **Red:** Suspicious or inconsistent evidence.
- **Blue:** Evidence Consistent — Awaiting Bank Credit.

A consistent receipt is not represented as proof of successful settlement.

### Plane 3 — Settlement Confirmation

**Purpose:** Identify whether the recipient's registered bank has reported a matching credit.

The matching engine evaluates:

```text
Composite_Ref_Key + CREDIT + Exact_Amount + Time_Window
```

A matching recipient-side bank notification can trigger:

**Green — Bank Credit Confirmed**

This is notification-based confirmation, not direct access to the bank's internal ledger. Sender identity and notification authenticity remain important trust limitations.

---

## 4. Technical Architecture

ShogunVault is designed around a lightweight native processing engine and event-driven Android integration.

### Layer 1 — Passive Android Event Integration

Potential integration points include:

- `TelephonyManager` call-state callbacks.
- Supported screen-sharing indicators.
- Explicit `ACTION_SEND` receipt-sharing intents.
- Available payment-intent information.
- Permitted bank notification and message evidence.

The implementation respects Android permission boundaries and does not assume unrestricted access to other applications.

### Layer 2 — C++20 Native Edge Engine

The proposed native engine uses compact data structures to minimize routine processing overhead.

| **Component** | **Purpose** |
|---|---|
| **Double-Array Trie + Aho-Corasick** | Multilingual scam-pattern matching |
| **64-bit Bitset Ego-Graph** | Detecting combinations of caller, payee, and transaction context |
| **Counting Cuckoo Filter** | Efficient duplicate and replay detection |
| **Five-State DFA** | Managing transaction verification states |
| **Quantized GBDT** | Evaluating behavioral risk signals |

### Transaction State Machine

```text
IDLE
  |
  v
PRE_AUTH_GUARDED
  |
  v
PENDING_CREDIT_WATCH
  |
  +-----------------------+
  |                       |
  v                       v
SETTLED_CONFIRMED    RISK_OR_SPOOF_ALERT
```

The state machine maintains separate fraud-risk and settlement-verification outcomes.

### Layer 3 — Receipt OCR and Cryptographic Evidence

#### Receipt Verification
- Crops relevant receipt regions.
- Extracts amount, reference, and timestamp.
- Uses perceptual hashing to identify previously encountered layouts.
- Applies on-demand LiteRT INT8 OCR for unfamiliar artifacts.
- Releases temporary vision buffers after processing.

#### Bilateral Offline Verification
Two ShogunVault-enabled devices may exchange signed payment evidence using QR micro-tokens or acoustic transmission.

An Android Keystore-backed ECDSA key can sign a structured evidence payload. This proves possession of the enrolled signing key and integrity of the signed payload. It does not independently prove that a bank account was debited or credited.

### Layer 4 — Merchant Interface, Voice and Haptics

ShogunVault aims to provide hardware-free merchant notifications through:

- Offline Android Text-to-Speech.
- English, Hindi, and Kannada voice presets.
- Distinct haptic warning patterns.
- Non-blocking floating warning interface.
- Instant mute and stop controls.
- `Soundbox + Shield`, `Fraud-Only`, and `Haptics-Only` presets.

Merchant credit announcements are reserved for the settlement-confirmation plane.

---

## 5. Offline Intelligence and Signed Updates

The proposed update mechanism uses signed micro-updates to refresh local threat intelligence.

### Update Workflow

1. Prepare a compact threat-pattern or configuration update.
2. Sign the update using Ed25519.
3. Download when charging and unmetered-network constraints are satisfied.
4. Verify the signature and update integrity.
5. Write to an inactive update slot.
6. Activate the new version atomically.

The previous valid version remains available if an update is interrupted or fails verification.

---

## 6. Threat Boundaries

ShogunVault focuses on threats that can be meaningfully observed or assessed on the handset.

| **Threat Category** | **Intended Coverage** |
|---|---|
| **Collect-request manipulation** | Local risk advisory where transaction context is observable |
| **Malicious outbound QR codes** | QR and payee-information inspection where accessible |
| **Lookalike payee handles** | Local identifier and pattern checks |
| **E-mandate manipulation** | Supported mandate-intent inspection |
| **Fake payment screenshots** | OCR and artifact consistency checks |
| **Replayed receipts** | Composite reference and duplicate detection |
| **Active-call social engineering** | Context-based risk assessment |
| **Screen-sharing-assisted scams** | Supported observable indicators |

### Outside the Handset Boundary

The following remain outside the direct scope of a standalone Android client:

- Card-network fraud detection.
- Website payment skimming.
- Processor infrastructure breaches.
- Enterprise email compromise.
- Bank-core mule-account investigations.
- Direct verification of internal bank-ledger entries.

ShogunVault complements existing payment infrastructure rather than replacing bank, PSP, or NPCI security systems.

---

## 7. Privacy and Security Principles

- Prefer local processing over external transmission.
- Avoid unnecessary collection of personal messages.
- Do not scrape protected OTP notification categories.
- Request only permissions required for implemented features.
- Keep temporary OCR and image-processing buffers short-lived.
- Verify signatures before accepting software updates.
- Treat notification-based settlement matching as evidence with defined trust limitations.
- Never represent a payer-generated signature as proof of recipient bank credit.

See `SECURITY.md` for security reporting and `docs/threat-model.md` for the detailed threat model.

---

## 8. Development Status

ShogunVault is being developed incrementally. Proposed architecture components should not be confused with completed or validated functionality.

| **Component** | **Status** |
|---|---|
| **Three-plane security architecture** | Designed |
| **Transaction state machine** | Specified |
| **Typed reference normalization** | Prototype pending |
| **Receipt OCR and pHash** | Prototype pending |
| **Settlement matching engine** | Prototype pending |
| **C++20 native engine** | Development |
| **Android warning interface** | Planned |
| **Vernacular TTS and haptics** | Planned |
| **Bilateral offline QR verification** | Planned |
| **Ed25519 signed update mechanism** | Planned |
| **Device-level performance validation** | Pending |

Status should be updated as working implementations and test results become available.

---

## 9. Testing and Benchmarking

Performance is an important design objective, particularly for entry-level Android devices. The following are engineering targets, not independently validated performance claims:

| **Metric** | **Design Target** |
|---|---|
| **Routine native risk evaluation** | Low-millisecond execution |
| **Idle memory usage** | Minimal background footprint |
| **Receipt verification** | On-demand OCR |
| **Duplicate detection** | Constant-time average lookup |
| **Update integrity** | Ed25519 signature verification |
| **Battery impact** | Event-driven processing without continuous polling |

Actual measurements will be documented with device specifications, test conditions, sample sizes, and benchmark results.

---

## 10. Demonstration Plan

The proposed 60-second demonstration illustrates the distinction between fraud risk, evidence consistency, and confirmed settlement.

### Act 1 — Outbound Risk Advisory

A simulated active-call scenario is combined with a suspicious payment request. ShogunVault displays a risk warning before the user proceeds with authorization, where supported integration permits.

### Act 2 — Evidence Versus Settlement

Three scenarios are demonstrated:

1. A doctored payment screenshot triggers a suspicious-evidence warning.
2. A structurally consistent pending receipt receives the blue **Awaiting Bank Credit** status.
3. A matching simulated recipient-bank credit notification upgrades the transaction to **Green**.

### Act 3 — Signed Threat Update

A locally generated, Ed25519-signed threat-pattern update is verified and applied through the update mechanism. The demonstration also displays available device performance measurements.

> **Note:** Simulated bank notifications and transaction events are clearly identified as test fixtures, not real bank integrations.

---

## 11. Roadmap

- Implement transaction-reference normalization.
- Build the composite duplicate-detection module.
- Implement the native C++20 state machine.
- Develop the receipt OCR verification prototype.
- Build the settlement-matching simulator.
- Implement the Android warning interface.
- Add vernacular voice and haptic presets.
- Implement offline signed evidence exchange.
- Add Ed25519 update verification.
- Test on entry-level Android hardware.
- Publish reproducible performance benchmarks.

---

## 12. What ShogunVault Does Not Claim

For technical clarity, ShogunVault:

- Does not replace UPI applications.
- Does not directly authorize, reverse, or freeze bank transactions.
- Does not claim universal interception of third-party payment applications.
- Does not treat screenshots as proof of settlement.
- Does not treat payer-generated cryptographic signatures as proof of recipient credit.
- Does not claim direct bank-ledger access through ordinary Android notifications.
- Does not claim that estimated performance figures are measured results.

---

## 13. Project Information

- **Project:** ShogunVault
- **Domain:** FinTech / Digital Payment Security
- **Platform:** Android
- **Native Technology:** C++20
- **On-Device Intelligence:** Trie-based matching, bitset graphs, quantized models, OCR
- **Security:** Android Keystore, ECDSA-P256, Ed25519
- **Primary Focus:** UPI fraud-risk awareness, receipt verification, and merchant settlement evidence.

**ShogunVault — Trust the evidence. Verify the credit.**
