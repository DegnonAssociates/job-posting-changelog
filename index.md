---
title: Changelog
---

# Changelog

All notable features, updates, fixes, security hardening, infrastructure work, tests, and documentation changes to this app are tracked here in reverse chronological order.

Dates are based on the repository git history. Entries are grouped by development milestone so the progress of the job posting platform can be followed from the current state back to the initial build.

## Unreleased

### Added

- Let administrators send private copies of new posting and renewal receipts, including resends, to their organization’s email address. The new instance setting defaults to off and requires the included database migration.
- Show payment transactions and renewal reminder email details in a chronological log on the admin job edit page.
- Add a Users tab where administrators can filter active users by name and email and edit names, email addresses, company links, and roles within their instance.

### Changed

- Make the Instructions page and its navigation link available to signed-out visitors.

### Fixed

- Reuse legacy tenant users matched by their Neon account ID during Neon sign-in, and recover concurrent-callback uniqueness races so valid job posters are not blocked by duplicate user records.

## 2026-11-18

### Added

- Add nullable `instance.merchant_api_key` storage and a database migration for the server-side Moolah transaction-query credential.
- Include the gateway-reported total paid, card type, and masked card number in MemberClicks posting and renewal receipts, including administrator confirmations and resends.

### Changed

- Omit card details when the instance is not configured for MemberClicks or lacks a merchant key. If a configured gateway lookup fails, still send confirmation with the recorded amount and a card-details-unavailable note.

### Security

- Exclude the merchant key from browser-facing instance data, and mask any unexpectedly unmasked card number before including it in an email.

## 2026-11-12

### Changed

- Include the job ID and richer job and payment details in poster confirmations and administrator verification notifications for new-posting and renewal payments.
- Replace the administrator payment-review filter with a successful-renewal filter, using recorded renewal dates for imported and legacy jobs without native payment history, and make admin job and company columns sortable in a more compact layout with renewal and removal dates and truncated long positions.


## 2026-11-10

### Added

- Configure the main navigation logo destination per instance with the nullable `home_url` field, falling back to the app home route when unset or invalid. Includes a database migration to add the column.

### Fixed

- Request header logo images at resolutions appropriate for their displayed width and high-density screens to avoid stretching undersized downloads.

## 2026-11-09

### Changed

- Activate new and renewed job postings immediately after a successful payment while recording the payment audit and transaction ledger entries atomically.
- Keep administrator verification available for payments that were already awaiting review before the automatic publication flow was introduced.

## 2026-10-28

### Changed

- Replace the dashboard sidebar with a horizontal header, keeping organization logos on white and displaying the primary color in the header divider and active navigation underline.
- Keep public, member, and admin navigation available in a wrapping layout on narrow screens, with the theme toggle in the header.
- Use the light-background organization logo in the white logo area in both themes, with a readable organization-name fallback when no logo is available.
- Standardize the app on light mode and remove the theme toggle; saved dark or system preferences no longer change organization colors, logos, notifications, or editor controls.
- Remove the white header-logo container so transparent organization logos blend into the header background.

## 2026-10-27

### Changed

- Keep mobile navigation labels visible and give job and employer cards smaller logos, readable titles, and keyboard focus indicators on narrow screens.
- Add persistent job-filter labels, clear-filter actions, announced result states, recoverable loading failures, and shareable search URLs that remain available when returning from job details.
- Order newest jobs by their most recent posting or renewal date, with legacy date fallbacks and matching cursor pagination; use an explicit Load more jobs action.
- Add a visible How to apply action, preserve existing employer application instructions, and provide guidance when separate instructions are missing.

### Fixed

- Keep the server-side HTML sanitizer external to Next.js bundles so jsdom can resolve its packaged stylesheet during production builds and server rendering.

## 2026-10-20

### Added

- Added the original posted date to active job rows in the admin dashboard.

## 2026-10-15

### Added

- Added a Recently Expired filter to the admin job dashboard for postings that expired within the last three months.

### Changed

- Send job notifications and renewal reminders directly through Amazon SES using the existing `JobBoardNextJS` credentials, removing the AWS-API mail relay dependency while preserving instance senders, recipients, templates, and cron behavior.
- Include a plain-text email alternative, require an SES message ID before reporting acceptance, and use one SDK attempt with a ten-second timeout and explicit feedback for uncertain delivery outcomes.

## 2026-10-14

### Fixed

- Allow Next.js to validate Server Action identifiers so legitimate admin actions, including payment verification, are no longer rejected with HTTP 400 responses after framework identifier-format changes.

## 2026-10-12

### Fixed

- Reject malformed Server Action requests before Next.js action handling and treat malformed instance cookies as cache misses, reducing production log noise while preserving valid actions and API routes.

## 2026-10-08

### Changed

- Require Node.js 22.21.1 or newer within the Node 22 release line for Railway builds and runtime, keeping AWS SDK updates supported after Node 20 support ends.
- Align local development with Node 22 through `.nvmrc`, updated TypeScript definitions, and setup documentation.

## 2026-10-07

### Fixed

- Use a saved job pricing rule only for its own instance and supported posting or renewal action, so renewal pricing remains correct when a job retains its initial posting rule.

## 2026-10-06

### Changed

- Limited instance 7's posting-for membership lookup to new job submissions, saved the checked email with the job, and made renewals determine pricing from that stored email or the posting user's own membership.

## 2026-10-05

### Added

- Added Neon CRM email-based membership verification to instance 7 job posting and renewal forms, defaulting to the signed-in poster's current membership and applying the verified member or non-member rate.

### Fixed

- Fixed Neon Pay submissions failing at the database lock by explicitly casting both lock keys to integers, preserving protection against duplicate payment attempts.
- Fixed Neon membership pricing checks to read current status from individual and company account wrappers, preventing active members from receiving the non-member rate.

### Security

- Server-verify instance 7 membership results before saving a posting or renewal so client-submitted pricing tiers cannot override the Neon CRM result.

### Tests

- Added coverage for active, inactive, missing, and unavailable Neon CRM membership lookups and server-enforced pricing tiers.

## 2026-09-22

### Updated

- Updated Next.js from `16.3.3` to `16.3.6` and refreshed its locked image-processing dependencies.
## 2026-09-16

### Changed

- Standardized company logo display bounds across cards and detail pages while preserving wide, square, and tall logo aspect ratios.

## 2026-09-04

### Added

- Added Canadian provinces and territories to the company location selector, grouped separately from U.S. states.

## 2026-09-03

### Added

- Grant the local `ADMIN` role during MemberClicks login when the issued OAuth token contains the exact `ROLE_ADMIN` authority, while preserving existing roles and preventing duplicates.

### Security

- Moved MemberClicks profile synchronization into the server-side OAuth callback and disabled the legacy public token-bearing synchronization route.

### Tests

- Added regression coverage for MemberClicks authority parsing, role merging, new and existing users, concurrent synchronization, profile failures, callback sessions, and the disabled legacy route.

## 2026-08-25

### Updated

- Updated Next.js from `16.2.11` to `16.3.3` and refreshed its locked image-processing dependencies.

## 2026-08-21

### Added

- Added a tenant-aware Neon CRM SSO flow with signed, expiring OAuth transactions, safe post-login redirects, Neon profile synchronization, and signed application sessions.

### Security

- Restricted Neon CRM login initiation to same-origin requests and validated callback state, tenant, origin, and transaction expiry before authenticating users.

### Tests

- Added coverage for Neon OAuth response parsing, transaction signing, authentication exchange, account synchronization, and route behavior.

## 2026-08-14

### Fixed

- Fixed the first MemberClicks SSO login attempt redirecting to the internal `localhost:8080` address by building the SSO state redirect from the proxy-aware public request origin.
- Preserved safe post-login destinations while rejecting external redirect targets during SSO state initialization.

### Tests

- Added regression coverage for public-origin redirects behind a reverse proxy and unsafe external `next` destinations.

## 2026-08-13

### Added

- Added this changelog to document the app's development history from the initial commit through the current codebase.
- Structured the log in reverse chronological order with dated sections and categorized notes for features, updates, bugfixes, security, tests, docs, and infrastructure.

## 2026-07

### Updated

- Updated Next.js to `16.2.11`, keeping the application framework current with later security and compatibility releases.
- Refined email copy across the job posting and payment workflows.
- Added a payment button to the My Content area so users can continue or complete payment from their own content dashboard.
- Updated email form handling to use `useActionState`, aligning the email-related UI with the app's current React action patterns.
- Resized logos in job and company views to improve consistency and prevent awkward image presentation.

### Added

- Added an admin resend email button so administrators can resend job-related emails from the admin workflow.
- Added stricter email validation checks around resend behavior to reduce invalid or unsafe resend attempts.

## 2026-06

### Added

- Added backend edit logging for job changes so administrative edits can be audited.
- Added a removal date picker to the job editing workflow, giving admins more direct control over expiration timing.
- Added payment attempt records when payment verification runs, improving traceability for attempted payments.
- Reimplemented the payment verification flow after earlier simplification, restoring explicit verification while keeping direct payment publishing behavior where appropriate.
- Added payment verification notifications and supporting application logic.
- Added maintenance/service offline handling through a dedicated service offline gate.

### Updated

- Refined edit tracking and removal date behavior after the first edit-log implementation.
- Updated Prisma schema and migrations to support edit tracking, posted date display, payment verification, payment attempts, and related database changes.
- Restored direct payment publishing after the first payment verification removal, then brought verification back with a revised implementation.
- Set `original_id` to `0` for new job submissions to clarify the difference between new postings and renewal-derived postings.
- Updated job posting form wording.
- Improved tenant-aware dashboard links and authentication redirects.
- Removed noisy runtime logging after production troubleshooting.
- Removed the old Coolify deployment workflow after deployment strategy changes.
- Updated and locked build dependencies, including Next.js security updates and `esbuild` compatibility for Railway builds.

### Fixed

- Fixed high-risk security findings identified in the security review.
- Fixed tenant-aware auth redirects and dashboard links.
- Fixed optimized image failures for company logos by avoiding Next.js optimization paths that could break remote or tenant-specific logo assets.
- Fixed dynamic route behavior by awaiting route params before querying.
- Fixed TypeScript and build issues related to dependency and framework updates.

### Security

- Secured auth cookies.
- Added stronger admin tenant checks so admin actions remain scoped to the correct organization instance.
- Applied framework and dependency security updates.

## 2026-05

### Added

- Added a configurable admin dashboard and updated the app to use instance-level configuration.
- Added a posted date display toggle so tenants can control whether posted dates appear.
- Added instance-specific rich text instructions with proper HTML rendering.
- Added enhanced admin approval flow capabilities, including edit and preview behavior during review.
- Added a service offline maintenance gate.
- Added newest jobs stabilization work and an expiration cron endpoint.
- Added debugging for newest job logo rendering while diagnosing asset issues.

### Updated

- Applied the first round of SDBP-specific app edits.
- Updated text on company pages for SDBP requirements.
- Made company descriptions optional.
- Updated approval flow behavior and merged approval-related improvements.
- Updated rich text instruction handling.
- Updated application configuration patterns for tenant-specific display and admin settings.

### Fixed

- Fixed the MemberClicks SSO login flow.
- Fixed newest job logo rendering by bypassing image optimization where needed.
- Stabilized newest jobs ordering and display.

## 2026-04

### Added

- Added scheduled renewal reminder emails.
- Added visibility into sent renewal reminder emails so renewal communication can be reviewed.
- Added a conditional Create Account button.
- Added auto-deploy support for Coolify before later deployment changes removed the workflow.

### Updated

- Documented cron setup for renewal reminder and job expiration tasks in the README.

## 2026-03

### Added

- Added an instructions dashboard page.
- Added a default login redirect.
- Added expiration date display to My Content so users can see when their postings expire.
- Added company editing to both content and admin dashboards.
- Added expanded unit test coverage for payment flows and server actions.
- Added a payment porting guide for abstracting payment behavior.

### Updated

- Updated removal date handling and included active records that do not have an associated account.
- Ordered newest jobs by removal date.
- Removed posted date display from job listing and detail views before the later configurable toggle was introduced.

### Fixed

- Fixed admin company pagination.
- Fixed instance scoping in admin company views.

## 2026-02

### Added

- Added rich text editing in phases, including editor extensions, extension cleanup, and rollout of the richer editing experience.
- Added lazy loading for job cards and related loading skeleton updates.
- Added stacked card layouts and hover state enhancements for the landing page job display.
- Added filtering-based job discovery to replace the earlier posting search behavior.

### Updated

- Tweaked HTML rendering in job postings.
- Updated job card layouts for fixed height and long-title ellipsis handling.
- Updated logo sizing on the entry page and aligned entry page logo behavior with the sidebar logo.
- Simplified the dark mode switcher.
- Moved login/logout to the last menu position regardless of which navigation options are visible.
- Updated login/logout wording.
- Made jobs viewable without requiring login.
- Made both featured sections conditional so they only display when content exists.
- Updated Contact Us section visibility.

### Fixed

- Fixed a Load More bug in job filtering.
- Fixed job card rounded corner clipping.
- Fixed skeleton presentation for differing job card states.

## 2026-01

### Added

- Added pricing rules for job postings and renewals.
- Added pending and awaiting payment status filters to the admin table.
- Added additional admin table filtering and created-date filtering.
- Added transaction ID handling in payment status logging and payment routes.
- Added login redirects back to the payment page for users who start payment while logged out.

### Updated

- Updated pricing rule logic and fixed TypeScript errors in pricing rules.
- Touched up admin, posting, company, and job card views.
- Updated job card ordering.
- Added an instance-level choice for company logo fallback behavior.
- Made `created_ts` optional to support backfill and legacy data handling.
- Updated posting and renewal routes to use `{TRANSACTION_ID}`.

### Fixed

- Fixed transaction ID return behavior.
- Improved long job title handling while keeping card heights consistent.

## 2025-12

### Added

- Added instance-based favicons and dynamic favicon handling.
- Added the instance logo as a placeholder on additional pages.
- Added on-the-fly company logo image sizing.
- Added instance logo fallback behavior for job images.

### Updated

- Removed unused badge features and all badge references from forms, emails, and related UI.
- Removed resume UI surfacing from My Content.
- Updated job card sliders to fill the viewport rather than showing only three cards at a time.
- Improved favicon production behavior after logging and diagnosis.

## 2025-11

### Added

- Added a resume upload switcher.

### Updated

- Updated navigation links.

## 2025-10

### Added

- Added an improved job posting flow that supports admin approval before payment.
- Added renewal and initial posting length configuration.
- Added a login text variable for tenant-specific login page messaging.
- Added dashboard empty states for sections without content.
- Added a state dropdown to job/company flows.
- Added sanitization for HTML tags in legacy job descriptions.
- Added renewal route support and data import work.
- Added sender configuration so both email flows can use `instance.email_address`.
- Added a reusable `sendMail.tsx` framework for email work.

### Updated

- Abstracted the public checkout key.
- Updated the renewal flow and renewal public checkout behavior.
- Updated resume actions to use the current logged-in user.
- Removed the image from the login page.
- Fixed logo and login text display.
- Improved no-logo display handling.
- Refined login behavior when using `original_id`.
- Continued `original_id` handling updates for initial versus renewal posting relationships.

## 2025-09

### Added

- Added renewal route support and data import work.
- Added sanitization for legacy HTML job descriptions.

## 2025-08

### Added

- Added a transaction table to the Prisma schema.
- Added documentation comparing initial posting and renewal behavior.

### Fixed

- Fixed renewal form population for fields that were not carrying over correctly.

## 2025-07

### Added

- Added job renewal options.
- Added a developer walkthrough document.
- Added tenant/instance configuration support.
- Added initial Payscape payment setup and later expanded the flow with amount and SKU payload details.
- Added production logging while diagnosing domain, host, and instance lookup issues.

### Updated

- Updated Payscape SKU handling, payment flow behavior, and processing URL configuration.
- Updated middleware for tenant detection and instance handling.
- Moved deployment toward `inetpub`.
- Cleaned up the tenant flow after initial implementation.
- Updated SKU data type.

### Fixed

- Fixed TypeScript build errors.
- Fixed build issues after payment and instance configuration changes.
- Removed Prisma from middleware edge functions to avoid edge runtime incompatibility.
- Fixed bugs discovered during tenant and payment rollout.

## 2025-06

### Added

- Added MemberClicks authentication completion work.
- Added initial Payscape setup.
- Added instance configuration groundwork.

### Updated

- Updated authentication implementation.
- Updated package configuration and deployment setup for Coolify.

### Fixed

- Fixed build issues during authentication and payment rollout.

## 2025-05

### Added

- Added a non-SSO login flow.

### Updated

- Removed the Neon login flow.

## 2025-04

### Added

- Added a seed script for database setup.

### Security

- Locked down the dashboard so only logged-in users can access protected areas.

## 2025-03

### Added

- Added initial emails to job posters and admins.
- Added an approval button to the job posting admin section.

## 2025-02

### Added

- Added an admin page.
- Added dark mode.
- Added admin role authentication.
- Added payment flow work and completed credit card form implementation.
- Added type definitions and updated the content component.

### Updated

- Updated radio group styles.
- Removed the Neon API version from fetch headers.
- Resolved pnpm and build issues during payment implementation.

### Fixed

- Fixed multiple build issues during the payment rollout.

## 2024-11

### Added

- Added S3 uploads for resumes and company logos.
- Added a My Content section backed by real user data.
- Added search functionality.
- Added file upload support.

### Updated

- Restructured actions.
- Updated content and search components.

## 2024-10

### Added

- Added job cards for each main page display type.
- Added dummy images for early UI development.
- Added company information routes.
- Added different card components and job routes.
- Added the renamed submit job route.
- Added server-side validation for resume upload.
- Added skeleton loading states.
- Added company form, validation, skeleton, and actions.
- Added a job type badge field to the job submission form.
- Added company pages that display jobs belonging to the company.

### Updated

- Moved date formatting helpers into the helpers directory.
- Updated the MemberClicks helper function.
- Removed the export from the Neon route.
- Updated form state handling from `useFormState` to `useActionState` to address React version compatibility.
- Updated job form submission to pull validation errors from the Zod schema.

### Fixed

- Fixed a TypeScript error on the jobs page.
- Fixed TypeScript warnings in action routes.

## 2024-09

### Added

- Created the initial Next.js job posting application.
- Added the first hooks folder.
- Added initial database-backed card display.

### Updated

- Cleaned up the `components/ui` folder.

### Fixed

- Fixed early hook issues, including user role hook behavior.
