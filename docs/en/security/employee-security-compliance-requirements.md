---
title: Employee Security & Compliance
description: Ultralytics employee security and compliance requirements covering background checks, mandatory training, performance reviews, and offboarding procedures.
keywords: Ultralytics security compliance, employee security requirements, mandatory training, GDPR, CCPA, HIPAA, security awareness, Vanta, offboarding
---

# What to Expect: Security & Compliance Requirements for Employees

Welcome to Ultralytics! This guide explains what you can expect regarding security and compliance requirements during your journey with us.

## Overview

```mermaid
flowchart TD
    subgraph start["Before you start"]
        direction TB
        A([Background check]) --> B[Sign NDA and contract]
    end
    B --> C[Training and policies]
    subgraph ongoing["Ongoing"]
        direction TB
        D[Annual refresher training] ~~~ E[Performance reviews]
    end
    C --> ongoing
    subgraph offboarding["Offboarding"]
        direction TB
        F[Access revoked] --> G[Termination agreement]
        G --> H([Equipment returned])
    end
    ongoing --> offboarding
```

!!! tip "Badge Discipline"

    Badges are both a security control and a way to credit your **Anchor Days (Tue/Wed/Thu)** attendance. If you're within commutable distance, badge in on each Anchor Day so we can keep spaces safe and recognize your presence.

## Before You Start

<div class="grid cards" markdown>

- :material-account-search: **Background Checks**

    ***

    Standard background verification for all new hires through our screening provider, as permitted by local law, completed before your start date. This protects everyone on our team.

- :material-file-sign: **Security Agreements**

    ***
    - **NDA**: Protects confidential information
    - **Employment Contract**: References Code of Business Conduct and Ethics
    - **Policy Acknowledgment**: Via Vanta compliance system
    - **Code of Business Conduct and Ethics Acknowledgment**: Via Vanta at hire and annually

</div>

### Key Documents

!!! info "What You'll Sign"

    === "Non-Disclosure Agreement (NDA)"

        Protects our confidential information, intellectual property, and sensitive business data.

    === "Employment/Contractor Agreement"

        References our [Code of Business Conduct and Ethics](../legal/code-of-business-conduct-and-ethics.md), outlining values, compliance expectations, and security practices.

    === "Policy Acknowledgment"

        Formal acknowledgment of security responsibilities and the [Code of Business Conduct and Ethics](../legal/code-of-business-conduct-and-ethics.md) through [Vanta](https://app.vanta.com/), our compliance management system. Policy acknowledgment is repeated whenever a policy is materially updated, and the Code is acknowledged annually.

## Required Training

!!! warning "Mandatory Training - Complete Within 14 Days of Your Start Date"

    All new team members complete these training modules to gain practical knowledge for their role:

=== "General (All Employees)"

    | Training Module                | Duration | Platform |
    | ------------------------------ | -------- | -------- |
    | **CCPA Training**              | 30 min   | Vanta    |
    | **GDPR Training**              | 30 min   | Vanta    |
    | **General Security Awareness** | 45 min   | Vanta    |

    *California privacy law basics and European data protection requirements*

=== "Engineering Teams"

    | Training Module          | Duration | Platform |
    | ------------------------ | -------- | -------- |
    | **Secure Code Training** | 60 min   | Vanta    |

    *YOLO and Platform teams only: Identifying and preventing security vulnerabilities using OWASP standards*

=== "ePHI Access"

    | Training Module                       | Platform |
    | ------------------------------------- | -------- |
    | **HIPAA Security Awareness Training** | Vanta    |

    *Personnel with access to electronic protected health information (ePHI): Platform team (including the CEO), Client Team (Customer Success and Solutions Engineering), and Security & Compliance Team*

!!! tip "Training Access"

    Login to [Vanta](https://app.vanta.com/c/ultralytics/employee/onboarding) with your Ultralytics email to access all training modules.

## Ongoing Expectations

### Annual Training

<div class="grid cards" markdown>

- :material-calendar-refresh: **Annual Refreshers**

    ***

    Complete annual refresher training to stay current on security practices and regulatory requirements.

- :material-bell-ring: **Reminders**

    ***

    Automatic reminders sent when training is due via email and Slack.

- :material-chart-line: **Compliance Tracking**

    ***

    Security & Compliance Team monitors completion to ensure every team remains compliant.

</div>

### Performance Reviews

!!! info "What's Assessed"

    Your regular performance reviews include:

    - [x] Job performance and role competence
    - [x] Adherence to company policies and the Code of Business Conduct and Ethics
    - [x] Achievement of specific role objectives
    - [x] Security awareness and compliance

### Changing Roles

When you change role or team, access you no longer need is removed and new access is granted on a need-to-know, least-privilege basis. Access is also checked in our quarterly access reviews.

### Staying Informed

```mermaid
flowchart TD
    A([Security updates]) --> channels
    subgraph channels["Channels"]
        direction TB
        B[Email notifications] ~~~ C[Slack announcements]
        C ~~~ D[Team meetings]
        D ~~~ E[Training updates]
    end
```

Security regulations and threats evolve constantly. We'll keep you updated through multiple channels so you're always aware of new requirements and emerging risks.

!!! success "Stay Alert"

    Follow our `#compliance` Slack channel for real-time updates, including phishing and executive impersonation alerts. Report suspected phishing or social engineering to the Security & Compliance Team without delay.

## When Employment Ends

### Offboarding Process

!!! warning "Timeline & Responsibilities"

    === "Access Revocation"

        - All system access revoked on the agreed termination date, completed within 24 hours
        - Immediate removal from all platforms and tools
        - No exceptions for personal data access

    === "Equipment Return"

        - Return all company equipment promptly after last day
        - Includes: laptops, monitors, phones, security keys
        - Ultralytics coordinates pickup or shipping logistics
        - Clean personal data before return

    === "Termination Agreement"

        - Sign agreement clarifying ongoing obligations
        - Confidentiality requirements continue post-employment
        - Non-compete and non-solicitation terms (if applicable)
        - Clear understanding of expectations after departure

### Offboarding Checklist

| Task                       | When            | Owner  |
| -------------------------- | --------------- | ------ |
| Sign termination agreement | Last day        | You    |
| Return equipment           | Within 3 days   | You    |
| System access revoked      | Within 24 hours | IT     |
| Final expense submission   | Within 7 days   | You    |
| Exit interview             | Last week       | People |

## Contact & Support

!!! question "Need Help?"

    <div class="grid cards" markdown>

    -   :material-security: **Security Issues**

        ---

        [security@ultralytics.com](mailto:security@ultralytics.com)

    -   :material-lifebuoy: **IT Support**

        ---

        `#help-it` on Slack, including lost or stolen devices

    -   :material-scale-balance: **Legal/Compliance**

        ---

        [legal@ultralytics.com](mailto:legal@ultralytics.com)
        `#compliance` on Slack

    -   :material-account-voice: **Report a Concern**

        ---

        [Anonymous reporting form](../legal/code-of-business-conduct-and-ethics.md#anonymous-reporting), no retaliation

    -   :material-account-group: **People Questions**

        ---

        Contact your manager or People team in `#help-people`

    </div>

## Related Resources

- [Security & Compliance Team](team.md) - Overview of our security team
- [Information Security Management System (ISMS)](isms.md) - Our security framework
- [Code of Business Conduct and Ethics](../legal/code-of-business-conduct-and-ethics.md) - Company standards
- [Social Media Policy](../contributions/social-media-policy.md) - Professional conduct guidelines
