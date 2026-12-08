# Unileft Changelog

All notable public changes to Unileft are documented here in reverse chronological order.

The entries below consolidate the published application update history supplied by the Unileft team. Dates and release descriptions reflect that source. Where the source identifies an item as pending validation or outstanding, that qualification is retained.

## [0.3.00] — 2026-12-07

**Platform Management, Security & Contribution Experience**  
New feature

Expanded administrative management, contribution workflows, company identification, live search, automated lifecycle emails and platform-wide access security.

### Staff accounts, roles and permissions
- Introduced a dedicated staff management interface.
- Added staff invitations with send, resend and cancellation options.
- Implemented role assignment, seat editing and removal.
- Added optional expiration dates for temporary staff access.
- Introduced last-login activity tracking.
- Added a permission matrix for custom roles.

### User management
- Rebuilt the administrative user management interface.
- Added account overview counters for total, active, suspended, Plus, Business, Beta and inactive accounts.
- Introduced advanced filtering, sorting and pagination.
- Added bulk management actions and CSV export.
- Created member profiles with separate tabs for profile, access, subscription, activity, contributions and settings.
- Added internal administrative notes.

### Contribution experience
- Introduced dimension-specific rating guidance with individual 1–5 rating anchors.
- Added a **No view** option for dimensions contributors cannot reasonably assess.
- Implemented automatic draft saving across reloads and closed tabs.

### Company identification and discovery
- Introduced permanent Unileft Company Identification numbers (UCIDs), using the format `UCID-{country}-{YYMM}.{XXX}`.
- Added UCID visibility across company profiles, workspaces and administrative company lists.
- Enabled company searches using the full identifier or shortened `YYMM.XXX` suffix.
- Improved homepage live company suggestions, direct profile navigation, dynamic directory filtering and one-click search clearing.
- Standardised sector and industry selection through canonical lists, with dependent industry options.

### Lifecycle emails
Introduced event-triggered notifications for:
- Contribution received, published and rejected.
- Workspace request received, access granted, request rejected and access revoked.
- Subscription cancelled.

### Access control and additional improvements
- Added denied-access screens for authenticated users without required platform-mode authorisation.
- Introduced a temporary-access banner with live platform-mode updates.
- Restricted sensitive platform access, version, Index and location information to authorised administrators.
- Reinforced separation between authentication and platform access permissions.
- Added account ID visibility and copy control to My Account.
- Standardised page titles using the `|` separator and added a dedicated dashboard Home button.

## [0.2.07] — 2026-12-07

**Company Workspace Redesign & Business Insights**  
New feature

Rebuilt Company Workspace with structured navigation, company analytics, reporting and improved management of company profiles, representatives and permissions.

- Replaced the previous “Unileft Business” naming with **Company Workspace** throughout the application.
- Introduced grouped navigation for Overview, Analytics, Company and Account areas.
- Kept plan-restricted destinations visible with lock indicators and reinforced server-side entitlement checks.
- Redesigned the company overview with company identity, verification status, subscription plan, profile completion, Unileft Index information, approved contribution statistics, recent activity and eight-dimension overview.
- Added twelve-month activity tracking, departure volume, profile requests and quick actions.
- Introduced Workplace Performance, year-by-year Index evolution, Departure Insights and Benchmarking.
- Added data reliability information: sample size, minimum threshold, reporting period, coverage and methodology version.
- Rebuilt Reports with Workplace Performance, Unileft Index, Employee Experience and Departure Insights reports, including print-ready and comprehensive reports.
- Improved company profile change requests and representative management.
- Added consolidated Workspace Settings and clearer onboarding states.
- Verified seven workspace routes render without console errors.

## [0.2.05] — 2026-12-07

**Platform Architecture & Security Enhancements**  
New feature

Expanded platform architecture, administrative governance, access controls and functionality across public, individual, business and administrative environments.

- Consolidated the public company directory, company profiles, comparison, Index methodology, version management and simulator.
- Expanded individual accounts with authentication, email verification, password recovery, two-factor authentication, personal dashboards, contributions, saved companies, watchlists, notifications and subscription management.
- Extended Company Workspace with ownership verification, insights, benchmarking, reporting, public replies subject to entitlements, billing and profile change requests.
- Consolidated administrative company management, moderation, verification, subscriptions, staff, permissions, audit logs, privacy requests, support, broadcasts, methodology and content management.
- Reinforced role-based access control, granular permissions, auditability and row-level security.
- Introduced two-person approval requirements for selected high-risk administrative actions.
- Reinforced separation between contributor identity and anonymised experience records.
- Improved responsive behaviour and support for the native mobile application shell.

## [0.2.04] — 2026-12-07

**Platform Access Control & Experience Improvements**  
New feature

Introduced a centralised Platform Access Control (PAC) framework, temporary access credentials, Beta access management, maintenance scheduling and administrative usability improvements.

### Platform Access Control
Defined five operating modes:
- Public (`SYS-200`).
- Scheduled Maintenance (`SYS-503-SM`).
- Unscheduled Maintenance (`SYS-503-UM`).
- Beta (`SYS-403-BETA`).
- Private (`SYS-403-PRV`).

The framework includes manual mode activation, dedicated access pages, configurable messages, status codes, maintenance scheduling, estimated return times, change logging and server-side enforcement. Maintenance dates do not automatically activate or deactivate a platform mode.

### Temporary access credentials
- Defined credentials independent of standard Unileft accounts.
- Added activation and expiration dates, PAC-mode permissions, activation, deactivation and revocation, connection history and protection against repeated authentication attempts.
- Temporary credentials do not create Unileft user accounts.

### Beta access and security
- Defined Beta access for existing Unileft accounts and external testers using temporary credentials.
- Identified an outstanding authentication issue affecting some accounts marked as Beta Testers.
- Specified PBKDF2 password hashing, unique salts and secure hash storage. Real credential creation and authentication testing remained to be confirmed.

### Administration and scheduling
- Defined a dedicated visual identity and redesigned dashboard for platform modes.
- Improved maintenance date handling using the `Europe/Brussels` timezone, local/UTC conversion, schedule previews and validation.
- Confirmed a winter-time conversion test; seasonal daylight-saving transitions still required testing.
- Restructured the administration sidebar and improved active states, keyboard focus, accessibility indicators, scrolling and breadcrumbs.
- Checked mobile navigation for horizontal overflow; no console errors were reported during the described tests.

### Validation still required at publication
- Server-side PAC enforcement in production.
- PBKDF2 credential creation and authentication.
- Beta Tester account authentication.
- Integration of all PAC visual assets.
- Keyboard accessibility.
- Daylight-saving transitions.
- Full security validation of temporary credentials.

The source release history recorded production in Public mode. It also recorded a maintenance window for 10 December 2026, 22:00 to 02:00 on 11 December (Europe/Brussels), configured but not activated at the time of that entry. This is historical release information, not a statement of current platform status.

## [0.2.03] — 2026-12-06

**Support, Legal & Subscription Management**  
New feature

- Introduced a Support Centre with searchable help content, FAQs, guest and authenticated support requests, unique ticket references, conversations, internal notes, status management and staff assignment.
- Launched an About Unileft page explaining the mission, principles and eight-dimension methodology.
- Added the principle **“Plans that never touch the score.”**
- Added editable team profiles and public navigation integration.
- Introduced versioned Terms of Use, Privacy Policy, Cookie Policy and Legal Notice, with publication and archiving of previous versions.
- Added GDPR rights request management and legal acceptance records during registration.
- Added individual and company subscription cancellation flows, cancellation references, reactivation and a separate statutory withdrawal declaration workflow.
- Kept Stripe operations server-side.
- Added staff permission groups for Support, Content and Privacy.
- Introduced a structured footer and corresponding navigation links.

**Validation notes from the release source:** Actual Stripe cancellation, reactivation and statutory withdrawal were not verified with a paid subscription. Registration legal acceptance and guest ticket submission required end-to-end verification. Cookie consent and renewal reminder emails remained outstanding. Legal documents required professional review before publication.

## [0.2.02] — 2026-12-06

**Improved Contribution Rating Scales & Dimension Guidance**  
Improvement

- Added dimension-specific labels for all five rating levels across the eight dimensions.
- Replaced generic scale wording with dimension-specific language.
- Added definitions beneath dimension titles to clarify what contributors should assess.
- Added persistent endpoint labels and live explanations of selected ratings, including numerical interpretation.
- Updated the contribution form and review summary, with desktop and mobile checks.

## [0.2.01] — 2026-12-06

**Unileft Index 2.0: Eight-Dimension Methodology (8Dm) & Scoring Engine**  
New feature

Introduced a unified, versioned eight-dimension scoring engine and methodology management system.

### Eight dimensions
- Management
- Workload
- Work-life Balance
- Recognition
- Salary & Benefits
- Career Development
- Communication
- Other Factors

The release source recorded configurable weights of 25%, 20%, 15%, 10%, 10%, 10%, 5% and 5%, respectively, and a shared calculation engine used across public Index results, company profiles, directory, comparison, Company Workspace, reports and administration.

### Methodology management
- Added versioned methodology records, starting with v2.0.
- Added dimension and weight editing with 100% validation.
- Added category range validation, aggregation, reliability and missing-data policy settings.
- Added preview, duplication, archiving, comparison and publication controls.
- Added an audit trail for methodology changes.

### Transparency and historical compatibility
- Launched an interactive Index simulator and public methodology page.
- Stored results against the methodology version used for calculation.
- Recalculations create historical records rather than overwriting previous results.
- Preserved existing six-dimension contributions; newly introduced dimensions were marked as having no data and excluded rather than treated as zero.

**Publication qualification:** The source states that v2.0 was initially stored as a draft and that the missing-data policy remained unapproved. Results therefore remained provisional until an authorised administrator approved the policy and published the methodology. The weights and configuration above are recorded as release-history details and should not be interpreted as a replacement for the currently published methodology.

## [0.1.19] — 2026-12-06

**Multiple Requests Handling Fix**  
Bug fix

Fixed an issue affecting multiple simultaneous or consecutive requests, improving request processing reliability and platform stability.

## [0.1.18] — 2026-12-06

**Company Expansion, Advanced Filters & Security Enhancements**  
Improvement

- Expanded company directory coverage.
- Improved directory filtering to make company discovery easier.
- Introduced additional platform security measures and data-access controls.

## [0.1.17] — 2026-12-06

**UI Fixes and Improvements**  
Improvement

General user-interface improvements.

## [0.1.16] — 2026-12-06

**Production Build Memory Optimization**  
Maintenance

- Diagnosed production build exit code 137 as a resource-related termination.
- Disabled server-side source map generation to reduce memory consumption during production builds.
- Updated Vite build configuration.
- Recorded the trade-off that server error stack traces reference built code rather than original source files.

## [0.1.15] — 2026-12-06

**Changelog Category Filtering**  
Improvement

- Added filters for All Updates, New Feature, Improvement, Bug Fix, Security and Maintenance.
- Displayed only categories containing published entries.
- Added category counters, filtered timeline, result counts and active filter states.
- Tested category selection and return to all updates.

## [0.1.14] — 2026-12-06

**Public Changelog & Application Version Management**  
New feature

- Introduced a public What's New page at `/updates`, accessible without authentication.
- Added chronological version history, release dates, titles, descriptions and categories.
- Kept drafts hidden from public visitors.
- Added an administration interface to create, edit, publish, unpublish and delete updates.
- Centralised current application version configuration.
- Separated editing a release note from changing the displayed current version.
- Added one-time in-app notifications when a new release is published.
- Enforced administrator permissions server-side and integrated management actions with Admin Logs.

## [0.1.13] — 2026-12-06

**Internal Admin Announcements**  
New feature

- Added an internal announcement system for administrators.
- Added a dedicated Admin Panel interface.
- Integrated announcements with the in-app notification bell.
- Announcements include a title and plain-text message.
- Announcements are in-app only and do not trigger email notifications.

## [0.1.12] — 2026-12-05

**Global Unileft Brand Identity & UI/UX Redesign**  
Improvement

- Applied the Unileft palette: Navy `#0B1B2B`, Teal `#0EA5A3`, Mist `#E6EEF5`, White, Slate and Amber.
- Standardised Inter typography and official logo assets.
- Redesigned public pages, directory, company profiles, individual dashboards, Company Workspace, pricing and shared navigation.
- Improved layouts, information hierarchy, cards, statistics, charts, forms, tables and responsive behaviour.

## [0.1.11] — 2026-12-05

**Notification Center & Admin Review Alerts**  
New feature

- Added a central notification page accessible from the application header.
- Added account-level notification preferences.
- Added administrative indicators for new requests and pending reviews.
- Added review queue counters for submissions, moderation, claims, reports, change requests and company verification.
- Added explicit seen status; opening a notification does not automatically clear it.
- Added automatic counter refresh when navigating between administrative sections.

## [0.1.10] — 2026-12-05

**International Company Country Selection**  
Improvement

- Added 250 country and territory options.
- Standardised country labels using ISO two-letter codes and full names.
- Extended country selection to registration country, company location and office-location forms.
- Converted existing values to the standard display format.

## [0.1.9] — 2026-12-05

**Pricing Accuracy & Subscription Experience Improvements**  
Improvement

- Updated Individual Plus pricing to €2.99 monthly and €26.99 annually, as recorded in this release entry.
- Synchronized Stripe prices and archived previous configurations.
- Added transparent cost breakdowns, monthly equivalents and savings.
- Updated pricing cards, registration, upgrade dialogs and subscription pages.
- Added current-plan indicators and Business upgrade paths.
- Added a Business Custom enquiry route.

## [0.1.8] — 2026-12-05

**Complete Pricing & Subscription Management System**  
New feature

- Introduced Individual Free, Individual Plus, Business Free, Business Standard and Business Custom plan definitions.
- Added monthly and annual billing for Individual Plus.
- Added subscription overview, payment history, invoices, renewal dates and Stripe Customer Portal.
- Added plan-based comparison and saved-company limits and upgrade prompts.
- Defined company subscriptions as belonging to the company rather than an individual representative.
- Added Business Standard insights, benchmarking, reporting and contribution replies subject to entitlements.
- Added administrative plan overrides, optional expiry, internal reasons, revocation and audit logs.
- Added Stripe lifecycle webhook synchronization, duplicate-event protection and server-side payment confirmation.

The release entry recorded the following plan prices at that time: Individual Plus €2.99/month or €26.91/year, Business Standard €19/month and Business Custom by quotation. These are historical figures, not a statement of current pricing.

## [0.1.7] — 2026-12-05

**Open Registration & User Account Management**  
New feature

- Introduced public registration and email verification.
- Added personal profile creation and account management.
- Added plan selection after email verification.
- Added account deletion and administrative account controls.
- Recorded that account deletion removes personal records while preserving anonymised data used by the Index.
- Removed the invitation requirement after email verification.

## [0.1.6] — 2026-12-05

**Public Company Submission Form**  
New feature

- Added a company submission form for representatives.
- Added administrative review before company inclusion in the directory.
- Separated private company record creation from public publication.
- Linked the submitter to the company as its representative.
- Added duplicate-name prevention, rejection explanations and logo uploads.

## [0.1.5] — 2026-12-05

**Company Demo Status Display Fix**  
Bug fix

Corrected company profile demonstration labels so that they reflect each company's actual demo status.

## [0.1.4] — 2026-12-05

**Stripe Payments Integration**  
New feature

- Connected Unileft to Stripe for payment processing.
- Added recurring price configurations for initial individual and business plans.
- Added Stripe Checkout for Individual Plus.
- Added webhook-based payment confirmation and automatic subscription activation.
- Added webhook signature verification.
- Connected test and live environments.

The source entry records historical price configurations. Refer to current in-product pricing for current commercial terms.

## [0.1.3] — 2026-12-05

**Contributions Management & Moderation System**  
New feature

- Added a centralised contribution administration area for pending, approved and rejected submissions.
- Added contribution review and management, search and filtering.
- Added approval, rejection, editing and deletion actions.
- Added bulk selection and deletion.
- Added moderation before publication or eligibility for the Unileft Index.
- Added audit logging for moderation and management actions.

## [0.1.2] — 2026-12-05

**Advanced Company Directory & Profile Management**  
New feature

- Added company profiles covering legal identity, registration, VAT, industry, size, contacts and descriptions.
- Added company logos, cover images and profile icons.
- Added headquarters, offices and additional locations.
- Added company creation, editing, duplication, publication, unpublication, archiving and restoration in the Admin Panel.
- Separated company visibility from verification status.
- Added demonstration-company identification and featured company selection.
- Improved directory search, filters and company cards.

## [0.1.1] — 2026-12-05

**Advanced Administration & Super Admin**  
New feature

- Introduced the Super Admin role.
- Added internal employee invitations and account management.
- Added custom administrative roles and granular permissions.
- Added company and user management, subscription controls and audit logs.
- Added platform analytics.
- Enforced permissions server-side.

## [0.1.0] — 2026-12-05

**Initial Unileft Beta Release**  
New feature

The first beta release established the foundations of Unileft:
- Authentication, registration, login and personal accounts.
- Individual Dashboard.
- Searchable Company Directory and company profiles.
- Initial Unileft Index framework.
- Structured, anonymised workplace experience contributions.
- Company Workspace.
- Initial administrative back office.

The original release described an initial six-dimension Index. Later releases document the transition to an eight-dimension framework.

---

## Notes on historical source data

- The supplied application history labels the current release as **v0.3.00** and reports 28 published updates.
- The supplied history skips version numbers in places (for example, v0.2.06 is not present in the supplied entries). Missing releases have not been invented.
- Some historical entries contain dates, prices, configuration details or validation notes that may no longer describe the current product. They are retained as historical release statements, not current guarantees.
- One source entry labels v0.1.12 with a 5 December 2026 release heading but its detail text displayed a 5 December 2025 date. The date has been represented as 5 December 2025 in the heading above to match the detail line; confirm this discrepancy before treating the date as authoritative.
