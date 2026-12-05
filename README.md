# SafeBuilding BD 🏢

**A Building Safety, Inspection & Maintenance Coordination Platform for Bangladesh**

SafeBuilding BD is a bilingual web application prototype designed to make building defect reporting, professional inspection, maintenance coordination and building record management more accessible in Bangladesh.

The platform connects tenants, landlords, engineers, maintenance workers, service companies and administrators through a centralized system. It demonstrates how building-related issues can be reported, reviewed, assigned, repaired and documented through coordinated workflows.

> **Project:** AetherMind 2026 — Category 2.5  
> **Developed by:** Team Powerpuff Girls  
> **Project type:** Interactive web application prototype

---

## 1. Key Features

### 🏠 Role-Based Dashboards

The platform provides six role-based experiences:

- **Tenant:** Report building defects, track complaints, view building information and follow maintenance progress.
- **Landlord / Owner:** Manage building information, review tenant complaints, approve repair quotations and coordinate maintenance.
- **Engineer:** Review assigned cases, conduct inspections, document findings and provide professional assessment reports.
- **Maintenance Worker:** Receive assigned work, submit quotations and update repair progress.
- **Service Company:** Manage service requests, submit quotations and coordinate assigned repair work.
- **Administrator:** Coordinate platform activities, review professional applications, manage complaints and oversee building-related workflows.

### 🔍 Building Defect Reporting & Preliminary Screening

- Guided defect reporting process.
- Report common problems such as wall cracks, water leakage, falling plaster, exposed reinforcement and column or beam concerns.
- Select the affected building location, floor and area.
- Describe observed changes and provide supporting photographs.
- Record relevant warning signs and urgency information.
- Receive preliminary, rule-based screening guidance.
- View suggested next steps and appropriate professional review routes.

**Important:** The screening system uses predefined rules and user-provided answers. It is not an AI-powered image classifier, structural diagnosis or building safety certification.

### 👷 Professional Inspection & Verification

- Professional registration and application workflows.
- Separate professional application process for engineers, maintenance workers and service companies.
- Administrator review and approval workflows.
- Engineer inspection assignments.
- Inspection findings and supporting evidence.
- Documentation of observations, measurements, likely causes and assessment limitations.
- Professional recommendations and repair scope records.

### 🔧 Maintenance & Repair Coordination

- Browse relevant maintenance professionals and service providers.
- View service categories and provider profiles.
- Submit and manage repair requests.
- Receive and compare repair quotations.
- Allow landlords to review and approve proposed work.
- Track repair progress through different workflow stages.
- Record repair completion and verification activities.

### 🏢 Building Management & Permanent Records

- Building registration and onboarding workflows.
- Building information and facilities management.
- Tenant membership and building access requests.
- Landlord approval of tenant membership.
- Building information correction requests.
- Building inspection and maintenance history.
- Records of reported defects, inspection findings and repair activities.
- Building-level accountability and historical documentation.

### 📋 Tenant Complaint & Landlord Accountability

- Tenants can submit and track building-related complaints.
- Landlords receive complaint notifications and can record actions taken.
- Administrators can monitor landlord compliance.
- Demonstration of a seven-day complaint accountability timeline.
- Reminder, formal warning and committee escalation workflows.

### 🔔 Notifications & Emergency Guidance

- Role-specific in-app notifications.
- Case-related status updates.
- Maintenance and inspection workflow notifications.
- Emergency guidance accessible through the application.
- Safety instructions for situations involving potentially serious building defects.

### 🌐 Bilingual & Accessible Interface

- English and Bangla language support.
- Responsive mobile and desktop layouts.
- Accessible interface elements and clear navigation.
- Light and dark appearance options.
- Text-size accessibility option.

---

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure and interface |
| CSS3 | Styling, layouts and responsive design |
| JavaScript (Vanilla JS) | Application logic, navigation and interactive workflows |
| Browser Local Storage | Local persistence of prototype data |
| Google Fonts | Typography using Inter, Hind Siliguri and Space Grotesk |
| SVG | Interface icons and visual elements |

### Application Architecture

SafeBuilding BD is currently implemented as a self-contained frontend prototype.

- HTML, CSS and JavaScript are embedded in the application.
- No separate frontend framework or backend server is required.
- Application state and demo records are stored locally in the browser.
- No remote database synchronization is implemented.

---

## 3. Getting Started

### Requirements

- Google Chrome, Microsoft Edge, Firefox or another modern browser.
- No additional runtime or backend installation is required.

### Installation

1. Download or clone this repository:

   ```bash
   git clone <repository-url>
   ```

2. Open the downloaded project folder.

3. Open `index.html` in a modern web browser.

   Alternatively, open `SafeBuildingBD.html`.

4. The application starts at the public welcome screen.

No `npm install`, backend configuration or database setup is required.

---

## 4. Demo Access

The application includes preconfigured demonstration accounts for exploring its role-based workflows.

### Available Demo Roles

| Role | Demo account |
|---|---|
| Tenant | `01700000001` |
| Landlord / Owner | `01700000002` |
| Engineer | `01700000003` |
| Maintenance Worker | `01700000004` |
| Service Company | `01700000005` |
| Administrator | `01700000006` |

### Demo Login Instructions

1. Open the application.
2. Select the demo account option.
3. Choose the role you want to explore.

Alternatively, use the demo login form with one of the phone numbers above and any password containing at least six characters.

**Do not enter a real password.**

### OTP Demonstration

- OTP verification is simulated.
- Use `1234` as the demonstration verification code.
- No actual SMS is sent.

The prototype starts at the public welcome screen when reopened. Previously saved demonstration data is retained in the browser, but the previous signed-in session is cleared.

---

## 5. External APIs & Third-Party Services

### External API Integration

No external backend APIs, authentication services, cloud databases, payment gateways or AI inference APIs are currently integrated into the prototype.

### External Resources

- **Google Fonts:** Used to load Inter, Hind Siliguri and Space Grotesk typography.

  https://fonts.googleapis.com/

The application does not require a remote API to perform its core demonstration workflows.

---

## 6. AI Tools Used During Development

**Claude (Anthropic)**

Claude was used as an AI-assisted development tool to support:

- Project ideation and feature planning.
- User interface and experience design.
- HTML, CSS and JavaScript implementation assistance.
- Refinement of application workflows and functionality.
- Iterative improvements to the prototype.

AI assistance was used during development. No external generative AI model is currently integrated into the running application.

### AI & Screening Transparency

The current preliminary defect-screening feature is rule-based. It uses predefined conditions and user-submitted information to suggest possible next steps.

It does not perform automated crack detection from photographs, predict structural failure or determine whether a building is safe.

Professional inspection and qualified engineering assessment remain necessary for building safety decisions.

---

## 7. Data Storage & Prototype Limitations

SafeBuilding BD currently operates as a frontend demonstration prototype.

- Demo application data is stored in the browser using `localStorage`.
- Data is not synchronized across different devices or users.
- There is no connected production database or backend server.
- Account creation and professional applications are simulated.
- OTP verification does not send real SMS messages.
- Professional identity, qualifications and registration are not independently verified.
- Notifications and administrative coordination are demonstrated within the prototype.
- Payment and transaction records are simulations, not actual financial transactions.
- Sample people, companies, prices, ratings and records are fictional demonstration data.

**Privacy notice:** Do not submit real National ID details, confidential building records, personal documents or sensitive information when exploring this prototype.

---

## 8. Safety Disclaimer

SafeBuilding BD is an early-stage demonstration prototype intended to illustrate digital building safety and maintenance workflows.

It does not provide:

- Official building safety certification.
- Structural engineering diagnosis.
- Automated structural failure prediction.
- Emergency response or rescue services.
- Guaranteed verification of professional qualifications.

Preliminary screening results are informational only and must not replace an assessment by a qualified engineer.

For potentially serious structural concerns, users should seek appropriate professional assistance and follow relevant emergency safety guidance. Do not delay necessary action while using the application.

---

## 9. Open Source & Licensing

This project is distributed under the **MIT License**. See the [`LICENSE`](LICENSE) file for details.

Third-party resources remain subject to their respective licenses and terms.

---

## 10. Project Transparency

SafeBuilding BD aims to distinguish implemented prototype functionality from simulated workflows and future development possibilities.

The current version demonstrates the proposed user experience and coordinated workflows without claiming that a production backend, real professional verification, automated AI detection or live transactions are operational.

Future development possibilities include:

- Supabase-backed authentication and database persistence.
- Verified professional onboarding.
- AI-assisted defect image screening with a properly trained and evaluated model.
- Secure document and inspection report storage.
- Real-time notifications.
- Integration with actual service providers.
- More comprehensive building inspection and maintenance analytics.

---

## 11. Project Team

**Team Powerpuff Girls**

Developed for **AetherMind 2026 — Category 2.5**.

---

**SafeBuilding BD — Making building safety and maintenance more accessible in Bangladesh.**
**SafeBuilding BD — Making building safety and maintenance more accessible in Bangladesh.**
