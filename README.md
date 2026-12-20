<div align="center">

# Fonepay SafeHold
### Interoperable Cross-Bank Payment Hold for Online Pages & Local Deals

![Event](https://img.shields.io/badge/Fonepay_Student_Ambassador-2026_Season_3-D32F2F?style=for-the-badge)
![Track](https://img.shields.io/badge/SET_B-Fonepay_Pitch_Pit-1E293B?style=for-the-badge)
![Team](https://img.shields.io/badge/Team_Code-FSAPNC1B-0F766E?style=for-the-badge)

**College:** Prithivi Narayan Campus, Pokhara &nbsp;|&nbsp; **Team Members:** Sulav Baral, Shikshya Adhikari

[View Official 1-Page Submission (.docx)](./FSAPNC1B_Idea1_Safe_Online_Payment-v2.docx) &nbsp;•&nbsp; [How It Works](#-interactive-transaction-flow) &nbsp;•&nbsp; [Why Fonepay](#-why-existing-tools-fall-short) &nbsp;•&nbsp; [Judge Q&A](#-interactive-judge-qa)

</div>

---

![Fonepay SafeHold Workflow](./assets/fonepay-safehold-flow.png)

> [!IMPORTANT]
> **Core Gap:** Social commerce in Nepal (Instagram, TikTok, Facebook, Hamrobazar) remains stuck on **Cash on Delivery (COD)** because buyers fear online scams while sellers suffer edited fake payment screenshots and doorstep cancellations. Existing escrow tools only work inside a single wallet—not across Nepal's interoperable banking network.

---

## Quick Overview

| Dimension | Details |
| :--- | :--- |
| **Problem** | Lack of buyer-seller trust keeps millions of social-commerce and local P2P deals stuck in cash. |
| **Proposed Solution** | A cross-bank **Protected Payment Hold** inside the Fonepay network using a verified SafeHold Link or QR. |
| **Target Users** | Instagram/TikTok/Facebook sellers, everyday online shoppers, students, and independent freelancers. |
| **Key Outcome** | Eliminates fake screenshot fraud, reduces COD returns, and converts cash deliveries into cross-bank digital settlements. |

---

## Interactive Transaction Flow

GitHub renders the full end-to-end money and confirmation flow below automatically:

```mermaid
sequenceDiagram
    autonumber
    participant S as Online Seller
    participant F as Fonepay SafeHold Switch
    participant B as Buyer (Any Bank/Wallet)

    S->>F: Generate SafeHold Link / QR (Price + Delivery Window)
    F-->>B: Share Verified Payment Request
    B->>F: Pay via Mobile Banking or Wallet
    Note over F: Funds Locked in Neutral Transit Hold
    F-->>S: Official "Funds Secured" Alert (No Fake Screenshots)
    S->>B: Ships Item via Courier or Direct Delivery

    alt Buyer Confirms Delivery
        B->>F: Tap Confirm / Share 6-Digit Release OTP
        F->>S: Instant Settlement to Seller Bank Account
    else Item Undelivered or Wrong Item
        B->>F: Pause Release Within Protection Window
        F-->>S: Dispute Review Initiated Before Payout
    end
```

---

## Why Existing Tools Fall Short

| Platform | Protects Buyer Until Delivery? | Works Across Different Nepali Banks? | Works for Instagram / TikTok / P2P Shops? |
| :--- | :---: | :---: | :---: |
| **Daraz Buyer Protection** | Yes | N/A (Marketplace only) | No (Locked inside Daraz) |
| **Single-Wallet Escrow** | Yes | No (Same wallet required) | Limited |
| **Standard QR / Bank Transfer** | No (Irreversible) | Yes | High scam risk |
| **Fonepay SafeHold (Proposed)** | **Yes** | **Yes (All Fonepay BFIs & Wallets)** | **Yes (Any chat, page, or local deal)** |

---

## Interactive Deep-Dive (Click to Expand)

<details>
<summary><strong>1. Step-by-Step Real-World Walkthrough (Example: Rs. 2,500 Instagram Sneaker Order)</strong></summary>

1. **Request Creation:** A Pokhara-based Instagram store creates a SafeHold link for Rs. 2,500 with a 3-day delivery window and sends it in DM.
2. **Cross-Bank Payment Lock:** The buyer pays from their mobile banking app. Fonepay locks the Rs. 2,500 in transit and notifies the seller directly inside Fonepay/FoneBiz—making edited payment screenshots impossible.
3. **Inspection & Release:** When the courier arrives, the buyer checks the item and shares the release code (or taps **Confirm Delivery**). Funds settle immediately into the seller's bank account.
4. **Timeout / Dispute Guard:** If the seller never ships or sends a damaged item, the buyer pauses settlement inside the protection window for review.

</details>

<details>
<summary><strong>2. Interactive Judge Q&A (Feasibility, Overlap & Dispute Control)</strong></summary>

* **Q: How is this different from existing wallet-level escrow services?**  
  **A:** Wallet escrow forces both buyer and seller onto the exact same wallet. SafeHold leverages Fonepay's core strength—interoperability—so a buyer on Bank A can pay a seller on Bank B without switching apps.
* **Q: Won't handling manual disputes for small orders be costly?**  
  **A:** Most disputes are prevented upfront by linking release confirmation to delivery OTPs from local courier partners (e.g., Pathao Parcel, Nepal Can Move) and requiring short unboxing/tracking proof only for flagged claims.
* **Q: How does Fonepay benefit?**  
  **A:** Every converted COD order brings new transaction volume onto Fonepay rails, increases active merchant retention on FoneBiz, and opens a transparent micro-protection fee opportunity for verified sellers.

</details>

<details>
<summary><strong>3. Rollout Roadmap</strong></summary>

- [x] **Phase 0 (Pitch Pit Round 1):** Problem validation, interoperable flow design, and 1-page proposal submission.
- [ ] **Phase 1 (Pilot):** Launch SafeHold Links for verified social-commerce merchants on FoneBiz with fixed delivery windows.
- [ ] **Phase 2 (Courier Integration):** Connect OTP-based delivery release with major Nepali last-mile logistics partners.
- [ ] **Phase 3 (P2P Expansion):** Extend SafeHold to freelance milestones and secondhand local marketplace deals.

</details>

---

> [!TIP]
> For the concise competition version formatted strictly to Round 1 guidelines, refer to [`FSAPNC1B_Idea1_Safe_Online_Payment-v2.docx`](./FSAPNC1B_Idea1_Safe_Online_Payment-v2.docx).
