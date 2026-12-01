---
description: Ultralytics onboarding guide for new team members covering first week, first month, and first 90 days with clear milestones and resources.
keywords: Ultralytics onboarding, new employee guide, first 90 days, onboarding checklist, team onboarding
---

# New Team Member Onboarding 🚀

Welcome to Ultralytics! This guide will help you navigate your first 90 days and set you up for success.

## Before Your First Day 📋

!!! info "Pre-Start Timeline"

    Expect to receive your onboarding materials **5-7 business days** before your start date. Contact the People team immediately if you haven't received everything by this time.

!!! tip "High-Resolution Hybrid Reminder"

    We work where the speed is. If you're within commutable distance of a hub, plan to be onsite every **Tuesday, Wednesday, and Thursday (Anchor Days)** starting Week 1; badge data is reviewed and presence is part of performance. Coordinate travel for Week 1 as needed.

### Pre-Start Checklist

<div class="grid cards" markdown>

- :material-file-document-outline: **Documents**

    ***

    Employment contract and required paperwork

- :material-laptop: **Equipment**

    ***

    Hardware specs and delivery details

- :material-account-key: **Access**

    ***

    Google Workspace, Slack, GitHub credentials

- :material-book-open-page-variant: **Reading**

    ***

    [Introduction](../introduction.md) and [Mission & Values](../mission-vision-values/index.md)

</div>

### Access Setup Sequence

- Expect to first receive an invite at your **personal email** to sign into our HR Information System (HRIS) and complete all onboarding steps there (profile, contract, benefits, etc.).
- After your HRIS account is ready, sign into Slack with your new Ultralytics email so teammates can find you.
- Finally, sign up to the [Ultralytics Portal](https://portal.ultralytics.com/signin)—your essential gateway for internal orientation, critical onboarding tasks, and immediate access to core company resources.

### What to Prepare

| Item                             | Purpose                       | When Needed  |
| -------------------------------- | ----------------------------- | ------------ |
| **Background check information** | Background check verification | Before start |
| **Bank details**                 | Payroll setup                 | First week   |
| **Emergency contact**            | Update in our HRIS            | Day 1        |
| **Questions list**               | Reference during onboarding   | Day 1        |

!!! tip "Background check"

    Our screening provider will contact you before your start date. Have your government-issued ID, proof of right to work and address, and previous employer contact details ready.

## First Day 🎉

### Morning Session (9:00 AM - 12:00 PM)

=== "Welcome Meeting (30 min)"

    **With your manager:**

    - Office tour (onsite at our dog-friendly office 🐶) or virtual workspace overview
    - Team introductions
    - First week schedule review
    - Anchor Day expectations (Tue/Wed/Thu onsite) and badge process

=== "IT Setup (60 min)"

    **Getting your workspace ready:**

    - Unbox and configure hardware
    - Join the IT & Compliance onboarding session with the Security & Compliance Team, where your company device is enrolled in our [MDM](../tools/hardware.md#rippling-mdm-mandatory-requirement) and your role-based access is set up
    - Set up Google Workspace, Slack, GitHub
    - Sign up to the [Ultralytics Portal](https://portal.ultralytics.com/signin) post-Slack setup. This is your central operational hub, featuring real-time dashboards, vital onboarding steps, and critical tools.
    - Configure email signature (automated)

    Need help? Post in the `#help-it` Slack channel for fastest response.

=== "People Onboarding (45 min)"

    **Administrative setup:**

    - Complete your HRIS profile
    - Review benefits and PTO policy
    - Sign any remaining documents
    - Set up direct deposit

### Afternoon Session (1:00 PM - 5:00 PM)

=== "Team Lunch (60 min)"

    **Onsite:** Join team at local restaurant or office kitchen
    **Remote:** Virtual coffee chat

=== "Security Training (60 min)"

    !!! warning "Required Compliance"

        Start on Day 1. All modules must be completed within **14 days** of your start date.

    - Complete GDPR, CCPA, and security awareness training via [Vanta](https://app.vanta.com/), plus any role-specific modules (Secure Code, HIPAA)
    - Review [Security Requirements](../security/employee-security-compliance-requirements.md)
    - Read and acknowledge the [Code of Business Conduct and Ethics](../legal/code-of-business-conduct-and-ethics.md) and security policies in Vanta
    - Review [Social Media Policy](../contributions/social-media-policy.md)

=== "Dev Environment (90 min)"

    **For engineering roles:**

    ```bash
    # Clone repositories
    git clone https://github.com/ultralytics/ultralytics.git
    cd ultralytics

    # Install dependencies
    pip install -e .

    # Verify installation
    yolo checks
    ```

    - Set up IDE and tools per [Software Policy](../tools/software.md)

=== "First Assignment"

    **Quick win:**

    - Small starter task or documentation review
    - Submit your first PR (even a typo fix counts!)

## First Week 📚

### Key Objectives

- **Understand the company**: Mission, values, products, and market position
- **Meet the team**: Schedule 30-min coffee chats with key collaborators
- **Learn the tech stack**: Read documentation, explore codebase
- **Embrace AI-First**: Integrate approved AI assistants and automations into your daily toolkit—driving efficiency and accelerating impact
- **Complete required training**: All compliance modules in Vanta
- **Ship your first contribution**: Submit a small PR (documentation fix, test addition, or bug fix)

### Daily Schedule

**High-Resolution Hybrid cadence**:

- **Tue/Wed/Thu (Anchor Days)**: Onsite, synchronous collaboration; attend standups, whiteboard sessions, and pair/debug in person. Default to in-office working hours aligned to your hub’s local time.
- **Mon/Fri**: Flex for deep work and async coordination unless launch weeks require additional onsite collaboration.
- **Daily rituals**: Morning standup (15 min) for progress/blockers; 4-6 hours of focus time; team lunch on Wednesdays (Ultralytics-paid for in-office employees); **1:1 with manager** (Friday, 30 min) to review the week and plan next steps.

### Week 1 Checklist

- [x] Complete all compliance training in Vanta (due within 14 days of your start date)
- [x] Read handbook: Introduction, Mission & Values, Hardware/Software policies, Development workflow
- [x] Set up development environment and run tests successfully
- [x] Meet your immediate team (5-10 people)
- [x] Join key Slack channels: #announcements, #help-it, and your team channel (e.g. #yolo)
- [x] Submit first PR (even if just fixing a typo in docs)
- [x] Schedule coffee chats with 3-5 people from other teams
- [x] Complete your Ultralytics Portal onboarding tasks (e.g., bio/social verification, AI agent enablement if applicable) and bookmark the dashboard

## First Month 🎯

### Key Objectives

- **Contribute meaningfully**: Ship features or fixes that provide real value
- **Build relationships**: Know most people on your direct team and key collaborators
- **Understand workflows**: Git, CI/CD, PR reviews, deployment process
- **Take ownership**: Own a small project or feature area
- **Provide feedback**: Share onboarding improvement ideas

### Month 1 Milestones

**Week 2**:

- Ship your first significant PR (feature, optimization, or meaningful fix)
- Present in engineering standup or demo session
- Attend company all-hands meeting
- Complete coffee chats with 5+ team members across different functions

**Week 3**:

- Take on project ownership with defined scope and timeline
- Participate in code reviews for teammates
- Attend product planning or sprint planning session
- Read [Product Development](../workflows/product-development.md) guide

**Week 4**:

- Ship project or major milestone
- Present work in team demo or all-hands
- Provide onboarding feedback to manager
- Set 90-day goals with manager

### Learning Resources

**Technical**:

- [YOLO Documentation](https://docs.ultralytics.com) - Complete technical guide
- [Development Workflow](../workflows/development.md) - PR process and standards
- [CI/Testing](../workflows/ci-testing.md) - Quality and testing practices
- Internal tech talks (recordings in shared drive)

**Company & Culture**:

- [Company Goals](../goals/company-goals.md) - Strategic priorities
- [OKRs Guide](../goals/okrs.md) - Goal-setting framework
- Previous all-hands presentations
- [Blog](https://www.ultralytics.com/blog) - Company updates and tutorials

## First 90 Days 🚀

### Key Objectives

<div class="grid cards" markdown>

- :material-account-star: **Own Your Domain**

    ***

    Be the go-to person for your area of expertise

- :material-rocket-launch: **Drive Independently**

    ***

    Lead features from design to deployment

- :material-school: **Mentor Others**

    ***

    Help onboard the next new team member

- :material-lightbulb-on: **Shape Direction**

    ***

    Contribute ideas to roadmap and planning

- :material-party-popper: **Celebrate Wins**

    ***

    Ship meaningful improvements users notice

</div>

### 90-Day Goals Framework

Work with your manager to define specific, measurable goals:

=== "Technical Impact"

    - [x] Ship X features or Y bug fixes
    - [x] Improve performance metric by Z%
    - [x] Complete certification or learning objective
    - [x] Contribute to open-source beyond assigned work

=== "Collaboration"

    - [x] Present at team meeting or external event
    - [x] Mentor junior team member or new hire
    - [x] Lead cross-functional project
    - [x] Contribute to documentation or tooling improvements

=== "Personal Growth"

    - [x] Identify development areas and create learning plan
    - [x] Seek feedback from peers and manager
    - [x] Participate in hiring (interview candidates)
    - [x] Propose process or workflow improvements

### End of 90 Days

- **Quarterly performance review** in our HRIS with manager (60 min)
    - Review accomplishments against 90-day goals
    - Discuss what's working well and areas for growth
    - Set next quarter goals and development plan
    - Review [career progression framework](careers/index.md) and level expectations
    - Address any concerns or questions
- **Celebrate**: You're now a full-fledged Ultralytics team member! 🎉

## Role-Specific Onboarding

### Engineering Roles

- **Week 1-2**: Ship first PR, understand CI/CD pipeline, complete test suite
- **Week 3-4**: Own small feature, participate in design reviews
- **Month 2**: Lead feature development, mentor on code reviews
- **Month 3**: Drive architecture decisions, contribute to technical roadmap

### Product/Design Roles

- **Week 1-2**: Shadow customer calls, review product analytics, understand user personas
- **Week 3-4**: Contribute to roadmap planning, create first design/spec
- **Month 2**: Own feature from concept to launch
- **Month 3**: Lead product initiative, influence quarterly planning

### Operations/Business Roles

- **Week 1-2**: Shadow processes, understand workflows, meet key stakeholders
- **Week 3-4**: Take ownership of specific processes or accounts
- **Month 2**: Drive process improvements, automate workflows
- **Month 3**: Lead cross-functional initiative, influence strategy

## Onboarding Resources

### Tools & Access

- **HRIS**: HR records, PTO, and performance reviews
- **[Google Workspace](https://workspace.google.com/)**: Email, calendar, drive, docs
- **[Slack](https://ultralytics-work.slack.com/)**: Team communication and collaboration
- **[GitHub](https://github.com/ultralytics/)**: Code repositories and issues
- **[Notion](https://www.notion.so)** or **Linear**: Project management and documentation
- **[Vanta](https://app.vanta.com/)**: Security and compliance training

### Key Slack Channels

- **#announcements**: Company-wide announcements (must-read)
- **#help-it**: Technical issues and hardware requests
- **#compliance**: Security and legal questions
- **#help-people**: Benefits, payroll, and people questions
- **#help-finance**: Expenses, reimbursements, and budgets
- **#community**: Community chatter and user questions
- **Your team channel** (e.g. **#yolo**, **#design**, **#marketing**): Ask your manager which to join
- **#random**: Casual conversation and team building

### Who to Contact

- **Manager**: Day-to-day questions, project guidance, career development
- **People Team**: Benefits, PTO, policies, personal matters (`#help-people` on Slack)
- **IT Support**: `#help-it` on Slack
- **Legal**: [legal@ultralytics.com](mailto:legal@ultralytics.com) for contracts and compliance
- **Security**: [security@ultralytics.com](mailto:security@ultralytics.com) for incidents

## Tips for Success 💡

!!! tip "First 30 Days"

    === "Ask Questions"

        No question is too small - everyone was new once. Use Slack, schedule 1:1s, and ask during meetings.

    === "Take Notes"

        Document processes, shortcuts, and learnings. Create a personal wiki or notebook.

    === "Be Proactive"

        Don't wait to be told what to do - suggest ideas and volunteer for tasks.

    === "Ship Early, Ship Often"

        Bias toward action and rapid iteration. Perfect is the enemy of done.

    === "Build Relationships"

        Coffee chats are high-value. Schedule 3-5 per week in your first month.

    === "Seek Feedback"

        Ask manager and peers how you're doing weekly. Make adjustments quickly.

!!! success "Long-Term Success"

    | Principle               | Practice                                             |
    | ----------------------- | ---------------------------------------------------- |
    | **Own Outcomes**        | Focus on impact, not just activity                   |
    | **Communicate Clearly** | Over-communicate early, especially async             |
    | **Embrace Feedback**    | View critiques as growth opportunities               |
    | **Stay Curious**        | Always be learning and experimenting                 |
    | **Help Others**         | Best way to learn is teaching                        |
    | **Have Fun**            | We're building the future of AI - enjoy the journey! |

## Feedback & Questions

Have onboarding feedback or questions?

- **Slack DM your manager**: For immediate questions or concerns
- **Submit PR to handbook**: Help us improve onboarding for future team members
- **Email the People team**: For sensitive or personal matters

We're constantly improving onboarding based on new team member feedback. Your input makes the next person's experience better!
