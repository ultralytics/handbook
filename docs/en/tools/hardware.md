---
description: Ultralytics Hardware Policy covering MacBook configurations, Apple Studio Display, mobile devices, MDM security, refresh cycles, and approval processes.
keywords: Ultralytics hardware policy, MacBook Air, MacBook Pro, hardware refresh, mobile devices, BYOD, Apple Business MDM, employee equipment
---

# Hardware Policy 💻

![Ultralytics Hardware Policy](https://github.com/user-attachments/assets/6a1566ab-7984-46a0-96b2-0f9dc944bfde)

## Purpose and Scope

This policy outlines the provisioning, management, and security of all hardware used by Ultralytics employees. Its purpose is to ensure everyone has the necessary tools to perform their roles effectively while protecting the company's assets and data. This policy applies to all full-time, part-time, and contract employees.

## Hardware Refresh Cycle 🔄

!!! success "2-Year Refresh Cycle"

    **All employees are eligible for a hardware refresh every two years.**

    This ensures our team is equipped with modern and efficient tools.

```mermaid
flowchart TD
    subgraph y1["Year 1"]
        direction TB
        A([New device issued]) --> B[Peak performance]
    end
    subgraph y2["Year 2"]
        direction TB
        C[Continued use] --> D[Refresh eligible]
    end
    subgraph refresh["Refresh"]
        direction TB
        E[Automatic approval] --> F[Order with trade-in]
        F --> G([Receive new device])
    end
    y1 --> y2
    y2 --> refresh
```

!!! warning "Outside Standard Cycle"

    Replacement requests outside the 2-year cycle require **direct manager approval** based on performance needs or hardware failure.

## Standard Computer Equipment 🖥️

<div class="grid cards" markdown>

- :material-laptop: **MacBook Air**

    ***

    [13", M5, 16GB RAM, 512GB Storage](https://www.apple.com/macbook-air/)

    **Default for all employees**

    Balances performance and portability

- :material-laptop: **MacBook Pro**

    ***

    [14", M6, 16GB RAM, 1TB Storage](https://www.apple.com/macbook-pro/)

    **For technical/developer roles**

    Additional processing power

</div>

**Note:** The MacBook Pro is heavier than the MacBook Air and may be less suitable for employees who travel frequently.

!!! warning "Keyboard Language"

    **Ensure you order the correct keyboard layout** for your language when requesting equipment.

### Custom Configurations

!!! danger "Requires Manager Approval"

    Any hardware configuration other than the two standards listed above is considered an **exception** and requires:

    - Direct manager approval
    - Clear business justification
    - Written approval before ordering

## New Hire Equipment Process 📦

!!! info "Standard Process - High-Resolution Hybrid"

    Ultralytics runs on **Anchor Days (Tue/Wed/Thu)** for anyone within commutable distance of our London, Madrid, Shenzhen, or New York offices. Plan to badge in and collaborate in person on those days; Mondays/Fridays flex around focused execution.

**Your manager will coordinate with IT to have equipment ready at your office on your first day.** Equipment includes your computer, all accessories, and a fully set up workspace ready when you arrive - just plug in and start working!

??? note "Exception: Remote Employees"

    For the rare approved-remote positions (outside commutable distance):

    1. Confirm your equipment configuration and purchase details with your manager **before ordering**.
    2. Order the approved equipment.
    3. Submit receipts to Finance using the [reimbursement procedures](../finance/index.md#reimbursements).
    4. Contact `#help-it` to [enroll your device](#device-management-security) before accessing company data.
    5. Expect to travel for critical in-person sprints as needed.

### Standard Accessories

<div class="grid cards" markdown>

- :material-headphones: **AirPods Pro 3**

    ***

    [Apple AirPods Pro 3](https://www.apple.com/airpods-pro/)

    For all employees

- :material-monitor: **Studio Display**

    ***

    [Apple Studio Display](https://www.apple.com/studio-display/)

    **Onsite employees only** at office desk

</div>

## Hardware Replacements & Upgrades 🔧

This process applies when replacing an existing device with a new one (not for new hires).

```mermaid
flowchart TD
    A([Need a replacement]) --> B{Within 2-year cycle?}
    B -->|yes| D[Select eligible device]
    B -->|no| C{Manager approves?}
    C -->|yes| D
    C -->|no| E([Keep old device])
    D --> F[Order with trade-in]
    F --> G["Receive device, migrate data"]
    G --> H[Ship old device to Apple]
    H --> I[Submit for reimbursement]
    I --> J([Net cost reimbursed])
```

### Replacement Process

Begin by requesting replacement approval from your manager, which is automatically granted if you're within the 2-year refresh cycle but requires business justification if outside the standard timeline. Once approved, select your eligible device (MacBook Air or MacBook Pro) based on your role requirements and portability needs. Order the new device directly from Apple, ensuring you select the trade-in option during checkout and provide the serial number of your existing device.

Upon receiving your new device, migrate all data from your old device and test functionality thoroughly before returning the old one. Ship your old device back to Apple using the provided trade-in kit and follow the [Apple Trade In](https://www.apple.com/shop/trade-in) instructions. Finally, submit your purchase for reimbursement through Finance procedures. The reimbursed amount will be the net cost (new device price minus trade-in credit), not the full price of the new device.

!!! warning "Approval and Reimbursement Requirements"

    Your manager and Finance team must see the **full order details** including:

    - New device price
    - Estimated trade-in credit for old device
    - Net cost to be reimbursed

## Mobile Device Policy 📱

!!! info "Not Standard Issue"

    Company-provided mobile devices require **manager approval** and clear business justification.

### Eligibility and Justification

<div class="grid cards" markdown>

- :material-airplane-takeoff: **Frequent Travel**

    ***

    Constant access to work apps and email required

- :material-phone-alert: **On-Call Duties**

    ***

    Immediate response capabilities necessary

- :material-cellphone-check: **Platform Testing**

    ***

    Need to test on specific mobile platforms

</div>

### Approval Process

```mermaid
flowchart TD
    A([Need a mobile device]) --> B[Write a justification]
    B --> C[Submit to manager]
    C --> D{Approved?}
    D -->|no| E([No company device issued])
    D -->|yes| F[Purchase device]
    F --> G[Submit receipt to Finance]
    G --> H([Receive reimbursement])
```

## Device Management & Security 🔒

!!! danger "Before you use a device for work"

    - **Personal phones** — Follow the [standing exception for Slack and Gmail](#personal-phones).
    - **All other devices** — If you own the device, get [BYOD approval](#requirements-for-byod) first. Before accessing company data, follow the [Apple Business MDM enrollment and transition rules](#apple-business-mdm) or [obtain an exception for an unsupported operating system](#exceptions-for-unsupported-operating-systems).

    Devices that don't meet these requirements are blocked from company systems.

### Apple Business MDM

Apple Business MDM has been the default for new Macs, iPads and company iPhones since November 1, 2026. **If your device is still enrolled in Rippling MDM, it remains compliant until migration.** Security & Compliance will contact you before your device moves. The migration is scheduled to finish by the end of January 2027.

- **Automatic enrollment** — If Ultralytics purchased your device through its Apple Business account, sign in when prompted during setup and follow the instructions.
- **Manual enrollment** — For other Apple devices, Security & Compliance creates your account and emails instructions. Follow them in **System Settings** on Mac or **Settings** on iPhone and iPad.

### Exceptions for Unsupported Operating Systems

You can request an exception for an unsupported operating system, such as Windows 11 Pro, Linux or Android on a test device.

1. Notify your manager and Security & Compliance in `#help-it`.
2. Enable screen lock and apply the [required security settings](#security-compliance-policies) manually.
3. Confirm the settings with Security & Compliance and provide evidence, such as screenshots.
4. Wait for approval before using the device for work.

Keep these settings in place for as long as you use the device for work. Exceptions may be reviewed periodically. IT can't remotely lock or erase these devices. Security & Compliance revokes access when your employment or engagement ends, or immediately if a compromise is suspected.

**Never sign in to company systems, including Slack and Gmail, on a test device.** This includes Android phones used to test YOLO apps. Ultralytics does not issue Android work phones.

### Security & Compliance Policies

All work devices must meet these requirements, including devices with an approved exception.

<div class="grid cards" markdown>

- :material-lock: **Encryption**

    ***

    Full disk encryption enabled (FileVault on Mac)

- :material-key: **Strong Passwords**

    ***

    Device protected with complex password

- :material-update: **Auto Updates**

    ***

    Security updates enabled automatically

- :material-shield-check: **Compliance**

    ***

    Regular compliance checks performed

- :material-remote: **Remote Management**

    ***

    IT can remotely lock or erase an enrolled device if its enrollment method allows it

</div>

## Bring Your Own Device (BYOD) Policy 🤝

### Requirements for BYOD

Use company equipment whenever possible for standard IT support and to keep work and personal data separate. You are responsible for maintaining and securing any personal device you use for work.

[Personal phones](#personal-phones) have a standing exception. For any other personal device, get explicit approval from your manager and IT and meet the [device management and security requirements](#device-management-security) before use.

### Personal Phones

**Slack and Gmail are the only company services you may use on a personal phone.** No approval or MDM enrollment is required.

- Lock your phone with a passcode or biometrics.
- Keep the operating system on a supported version and install security updates.
- Don't jailbreak or root the phone.
- Sign in with multi-factor authentication.

Never use a personal phone to access an environment that processes electronic protected health information (ePHI). Security & Compliance revokes access if you leave Ultralytics or your phone is lost or compromised.

## Care, Maintenance, and Support 🛠️

### Employee Responsibility

<div class="grid cards" markdown>

- :material-hand-heart: **Professional Use**

    ***

    Use equipment professionally and responsibly

- :material-shield-star: **Physical Protection**

    ***

    Keep devices physically protected and clean

- :material-close-circle: **No DIY Repairs**

    ***

    Don't attempt unauthorized repairs

- :material-update: **Install Updates**

    ***

    Install security updates promptly

</div>

### Reporting Damage or Loss

!!! danger "Report Immediately to IT Support"

    **Slack:** `#help-it` channel

    Report any of the following immediately:

    - [ ] Physical damage to equipment
    - [ ] Lost or stolen device
    - [ ] Hardware malfunction
    - [ ] Suspected security incidents or viruses

## Hardware Ownership and Return 📋

### Ownership

!!! info "Company Property"

    All hardware purchased or reimbursed by Ultralytics is **company property**.

### Return Process Upon Departure

**Coordinate with your manager and IT department to return all company equipment on your last day:**

- In-person handoff at office (standard)
- IT provides pre-paid shipping labels if needed
- All equipment must be returned within 3 business days

**Personal devices** — Remove all company accounts and data by your last day and confirm removal to Security & Compliance.

!!! warning "Equipment Return Checklist"

    Before returning equipment:

    - [ ] Back up personal files (nothing personal should be stored)
    - [ ] Sign out of all accounts
    - [ ] Remove personal data
    - [ ] Factory reset not required (IT will handle)
    - [ ] Include all accessories (chargers, cables, etc.)

## Reimbursement Process 💰

All hardware purchases must follow standard company reimbursement procedures:

```mermaid
flowchart TD
    A([Purchase approved hardware]) --> B[Keep all receipts]
    B --> C[Submit with justification]
    C --> D[Finance reviews]
    D --> E{Approved?}
    E -->|yes| F([Month-end payment])
    E -->|no| G[Provide more info]
    G -.-> C
```

!!! tip "Reimbursement Tips"

    - Submit all receipts to Finance team
    - Include clear description of business purpose
    - For detailed procedures, see [Finance Handbook](../finance/index.md)
    - Approved expenses submitted by the monthly cutoff are paid together in the next reimbursement batch
