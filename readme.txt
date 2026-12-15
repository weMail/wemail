=== weMail – Email Marketing, Newsletters Builder & Email Automations for WooCommerce ===
Contributors: tareq1988, nizamuddinbabu, wedevs, wemail
Donate link: https://getwemail.io
Tags: newsletters, email newsletter, autoresponder, email automation, drip email
Requires at least: 5.6
Tested up to: 7.1
Stable tag: 2.1.10
Requires PHP: 7.4
License: GPLv2 or later
License URL: https://www.gnu.org/licenses/gpl-2.0.html

Email marketing, newsletters & email automation for WordPress. Manage WooCommerce emails & build email newsletter campaigns with weMail.
== Description ==
Most email marketing platforms treat WordPress as an afterthought. weMail is built differently: it delivers professional-grade email marketing natively inside your WordPress dashboard, without the complexity or the runaway cost.

Whether you're sending a weekly campaign to a few hundred loyal readers or running sophisticated drip campaigns for tens of thousands of subscribers, weMail gives you the tools to do it right. Full sending flexibility across eight-plus gateways, a drag-and-drop email newsletter builder, powerful email automation, customizable signup forms, and native WooCommerce integration for transactional and marketing emails: all managed from a single interface.

weMail stores campaign and subscriber data in the cloud, so your WordPress database stays lean regardless of list size. At scale, weMail runs up to 88% cheaper than Mailchimp without sacrificing a single feature.

From building optin forms that capture leads to delivering automated newsletter sequences that convert them, weMail covers the complete subscriber lifecycle inside WordPress.

[youtube https://www.youtube.com/watch?v=vp56CIPXHq4]

== External services ==

This plugin connects to the weMail cloud platform, which stores campaigns and subscriber data and delivers your emails. The following third-party services are used:

* **weMail API (api.getwemail.io)** – connects your site to weMail when you link the site with your weMail account. Your site URL, site name and administrator email are sent during the connection, and campaign, subscriber and store data are exchanged with the cloud while you use the plugin's sending features.
* **weMail app and CDN (app.getwemail.io, cdn.getwemail.io)** – the weMail dashboard, campaign builder and front-end form assets are loaded from the weMail CDN on the pages where the weMail interface runs. The other third-party JavaScript and CSS libraries the plugin needs (such as moment.js, Popper.js, jQuery UI, jQuery Timepicker and the TinyMCE plugins) are bundled inside the plugin itself and load from your own site, not from any third-party CDN.
* **Appsero (appsero.com)** – collects non-sensitive telemetry data upon user confirmation, to troubleshoot problems faster and make product improvements.
* **icanhazip.com** – when a site administrator opens the plugin's Help > System Status screen, or when site information is sent to the support team, the plugin sends a request to icanhazip.com to look up the site's own public IP address, and shows it on that screen to help with troubleshooting. No site data is sent to icanhazip.com beyond the standard request headers (the site URL appears in WordPress's default User-Agent header). (Separately, the Appsero integration above may make the same kind of request to icanhazip.com as part of its own telemetry; that is Appsero's own call, not this plugin's.)

These services are used for the plugin's email sending, campaign management and troubleshooting features. Their Privacy Policy and Terms of Service pages (Appsero does not publish separate terms):
* weMail: [Privacy Policy](https://getwemail.io/privacy-policy/) | [Terms of Service](https://getwemail.io/terms-of-service/)
* weDevs: [Privacy Policy](https://wedevs.com/privacy-policy/) | [Terms of Service](https://wedevs.com/terms-of-service/)
* Appsero: [Privacy Policy](https://appsero.com/privacy-policy/)
* Cloudflare (operator of icanhazip.com): [Privacy Policy](https://www.cloudflare.com/privacypolicy/) | [Terms of Use](https://www.cloudflare.com/website-terms/)

== Explore: ==
[Official Website](https://getwemail.io/)
[Facebook Community](https://www.facebook.com/groups/getwemail)

### Useful Links
[Docs](https://getwemail.io/docs/wemail/) | [Videos Tutorials](https://www.youtube.com/@getwemail/videos) | [Support](https://getwemail.io/contact/) | [Get Started](https://getwemail.io/pricing/)
## SMTP Flexibility: Send From Any Gateway You Trust
Email deliverability starts with your SMTP configuration; a poorly wired setup guarantees campaigns land in spam, not inboxes. weMail supports eight-plus email gateways, giving you complete control over delivery.

**Supported SMTP providers:**

* [Amazon SES](https://aws.amazon.com/ses/)
* [SendGrid](https://www.twilio.com/en-us/sendgrid)
* [Mailgun](https://www.mailgun.com/)
* [SparkPost](https://developers.sparkpost.com/)
* [Postmark](https://postmarkapp.com/)
* [Elastic Email](https://elasticemail.com/)
* [Brevo](https://www.brevo.com/)

**Custom SMTP**

Configure your gateway directly inside weMail's settings: no third-party SMTP plugins required. Authentication, TLS/SSL, and connection management are handled natively, and the sending layer is decoupled from your campaigns, lists, and automation, so switching providers never breaks anything. Agencies can run separate or shared SMTP setups across multisite installations.

## Email Campaigns: Build Beautiful Campaigns That Convert
An email newsletter lives or dies on design and trust. weMail's drag-and-drop builder makes it easy to create professional campaigns without code: choose pre-built templates or start from a blank canvas.

**The visual editor supports:**

* **Block-based editing:** arrange text, images, buttons, dividers, and social links on a canvas
* **Responsive layouts:** every newsletter renders correctly on desktop, tablet, and mobile
* **Brand customization:** apply your colors, fonts, and logo across campaigns
* **Dynamic personalization:** address subscribers by name or insert any custom field
* **Preview and test send:** confirm rendering before a campaign reaches anyone's inbox
* **Scheduling is timezone-aware:** queue a campaign today and deliver at peak engagement time tomorrow, in each subscriber's local hour.

The builder generates both HTML and plain-text versions of every campaign, improving deliverability and reaching recipients who prefer plain text. All newsletter data, opens, clicks, bounces, unsubscribes — is stored in weMail's cloud, so history stays accessible through hosting migrations and WordPress updates.

## Email Automation: Nurture Subscribers on Autopilot
Manual campaigns create results; email automation creates compounding results. weMail's automation engine works as a complete autoresponder platform, building sequences that engage subscribers at every stage of their journey, executing automatically based on behavior, time, or external triggers with no ongoing manual effort.

Trigger-based automation fires campaigns the moment conditions are met: list signup, purchase completion, link clicks, email opens, date conditions, or inactivity. Define the logic once; weMail runs it continuously.

**Core automation capabilities:**

**Drip email sequences:** a series of emails over days or weeks — an introduction on day one, a walkthrough on day three, a case study on day seven, an offer on day fourteen — mapped visually in the node-based builder.

**Welcome email:** every new subscriber gets a personalized onboarding email immediately, your highest-opened touchpoint, with tailored content or an introductory offer.

**Behavioral automation:** branch sequences based on what contacts do — different follow-ups depending on opens, clicks, or 30 days of inactivity.

**Date-based automation:** trigger campaigns on fixed dates, anniversaries, or expiration events without manual scheduling.

**Post notification:** automatically send a newsletter when new content goes live — configure once, and every published post fires a broadcast to your chosen list.

**Re-engagement automation:** systematically win back dormant contacts with targeted sequences before removing them from active lists.

The visual builder uses a node-based canvas where each node is a step (send, wait, or evaluate a condition), with branching paths for different behaviors, so complex flows are easy to build, read, and adjust as your strategy evolves.

## A/B Testing: Optimize Every Campaign With Data
Gut instinct has a ceiling; A/B testing removes it. weMail's built-in testing tools let you validate campaign decisions, systematically improving open rates, click rates, and conversions over time.

Subject line testing is the most impactful starting point: send variant A to 20% of your list and variant B to another 20%; let weMail measure performance, then automatically deliver the winner to the remaining 60%.

Content testing goes further, comparing layouts, calls to action, or offers, short versus long subject lines, emoji versus plain text, preheader variations, image-heavy versus text-first designs, and CTA color, copy, or placement.

weMail declares a winner based on your chosen metric (open rate, click-through rate, or attributed revenue) and stores every result in your analytics dashboard, building institutional knowledge about what works for your audience.

## Optin Forms: Grow Your List From Every Corner of Your Site
Your subscriber list is only as strong as the systems feeding it. weMail's optin form builder lets you create, customize, and place forms throughout your site without code, adapting to any WordPress theme.

**Supported form types:**

* Inline forms: embedded within post content, sidebars, or any widget area
* Popup forms: timed or exit-intent overlays that capture leaving visitors
* Slide-in forms: subtle panels appearing from the corner without interrupting reading
* Top bar banners: sticky strips that stay visible as visitors scroll

Every form is fully customizable — colors, fonts, field labels, button text — with custom fields to collect attributes like location, company, or preferences at signup.

Double optin keeps lists healthy and compliant: each new subscriber receives a confirmation email before being added, creating a documented consent trail and better long-term engagement.

weMail's forms connect natively to weMail lists and to 18-plus third-party integrations, so leads from any optin touchpoint flow automatically into the right segments, across all WordPress themes including block-based Gutenberg layouts.

## Subscriber Management: Organize, Segment, and Target
Building a list is step one. How you organize, qualify, and communicate with subscribers determines whether email becomes a real revenue channel or just noise. weMail includes a complete subscriber management system built directly into WordPress.

**List management:** unlimited lists for different audiences, products, or campaigns. A contact can belong to multiple lists, and moving contacts between lists is handled through bulk actions.

**Tagging and segmentation:** tag based on behavior, purchase history, signup source, or any custom attribute, and build dynamic segments that update automatically as data changes.

**Custom fields:** store any subscriber attribute your campaigns need; these sync with optin forms and become personalization tokens in every email.

**Subscription status:** view active, unsubscribed, bounced, and pending contacts at a glance, and update records individually or in bulk for cleaner deliverability.

**Activity timeline:** each contact's history of emails received, opens, clicks, and signup events, to inform re-engagement and segmentation.

**Bulk operations:** import, export, tag, move, or delete contacts en masse, and merge duplicates to keep lists authoritative.

Because weMail stores subscriber data in the cloud, your database never carries the weight of large lists — hosting performance stays consistent whether you manage 500 subscribers or 500,000.

## WordPress Integration: Email Marketing That Feels Native
weMail feels like a natural extension of WordPress, not a bolted-on tool. Every major WordPress feature connects without extra configuration.

**WordPress user sync:** automatically add new registrations to subscriber lists based on role, turning registration into a signup event.

**Gutenberg block:** add signup forms to any page or post using weMail's native block, live without shortcodes.

**Post notification:** configure a list once, and every published post goes out as a formatted email notification automatically.

**Widget support:** place signup forms in any widget area, compatible with classic and block-based themes.

**Shortcode support:** embed forms with a simple shortcode in any theme or page builder.

## WooCommerce Integration: Turn Customers Into Loyal Subscribers
For WooCommerce stores, weMail connects store data directly to email campaigns, delivering full subscriber lifecycle management powered by real purchase behavior.

**Branded WooCommerce emails:** design transactional messages — order confirmations, shipping notifications, post-purchase follow-ups — using the same drag-and-drop builder as marketing campaigns.

**Customer-to-subscriber sync:** when a purchase completes, weMail can add the buyer to a list, tag them by product category, and trigger a post-purchase automation, turning every customer into an addressable contact.

**Abandoned cart recovery:** one of the highest-ROI applications of WooCommerce email automation. weMail detects an abandoned cart and sends a timed sequence of recovery emails, consistently recovering 10-15% of lost revenue with no ongoing effort.

**Product-based segmentation:** segment subscribers by what they've purchased, browsed, or spent, sending targeted promotions to specific-product buyers or re-engagement messages to customers inactive for 90 days.

**Revenue attribution:** see which newsletter drove the most purchases, which automation sequence produces the highest lifetime value, and which segments convert best.

The integration is native, with no bridge plugins needed. Connect your store in minutes from weMail Integrations and start turning order data into targeted campaigns immediately.

## Contact Form Integrations: Capture Leads at Every Touchpoint
Not every visitor converts through a dedicated registration form. Many engage first through your site's inquiry form, quote request form, or support page. weMail integrates with the most popular WordPress form plugins to ensure those touchpoints also grow your subscriber list.

**Supported contact form plugins:**

* Contact Form 7
* Ninja Forms
* Caldera Forms
* WPForms
* weForms
* Gravity Forms
* Happy Forms
* Formidable Forms
* Fluent Forms
* Forminator Froms
* Everest Forms
* Elementor Forms

For each integration, you control which fields map to subscriber attributes and whether a consent checkbox is required, keeping consent transparent and auditable.

When a visitor submits the form and opts in, they're added to your specified list immediately, ready for your welcome sequence and subsequent campaigns.

## Team Management: Collaborate Without Chaos
Collaborate with your marketing team without granting everyone full admin access. weMail includes built-in team management with role-based permissions to keep your account secure and productive.

weMail leverages WordPress's native role system. By default, only Administrator and Editor roles have access:

Administrator: full access to all weMail features
Editor: full access to campaigns, subscribers, and settings

Admins can grant access to additional roles (Author, Contributor, etc.) from weMail Settings → General. Users without an accessible role cannot see or interact with weMail features.

## Analytics & Reporting: Measure What Actually Matters
Every campaign generates detailed performance data in a clean, actionable dashboard, with no separate analytics tool required.

**Campaign reports:** delivery, open, click-through, bounce, and unsubscribe rates for every newsletter or automation step, plus geographic distribution of engagement.

**List reports:** subscriber growth over time, signup source breakdown, and list health metrics, helping identify which forms produce the highest-quality leads based on engagement, not volume.

**Automation reports:** step-by-step performance across every sequence, showing where subscribers drop off and which branch or step performs best.

**Link tracking:** click maps for individual emails show exactly which links contacts clicked most, helping optimize placement and CTA copy in future campaigns.

All analytics data is stored in weMail's cloud, so historical reports remain accessible even after WordPress updates or server migrations.

## Import & Export: Migrate Without the Headache
Switching email platforms is notoriously painful. weMail makes it as smooth as possible.

Import subscribers from any CSV file. The import wizard maps your columns to weMail fields, handles duplicates, and respects existing opt-in status, so previously unsubscribed contacts aren't re-added to active lists.

Platform-specific guides walk through migrating from Mailchimp, ActiveCampaign, ConvertKit, and others, with tags, custom fields, and history transferring cleanly where the source platform allows export.

Export at any time: pull any list or segment to CSV on demand. Your data is never locked in, whether auditing, syncing to a CRM, or evaluating alternatives.

## GDPR Compliance: Built-In Privacy Tools
Privacy regulations require verifiable consent for email marketing. weMail includes the tools to keep your subscriber collection compliant without custom development.

**Double optin:** each new contact receives a confirmation email before activation, creating a documented consent record for every signup.

**Consent logging:** weMail records the date, time, IP address, and form ID for each subscription, exportable for regulatory review under GDPR, CCPA, or similar frameworks.

**One-click unsubscribe:** every email includes a compliant unsubscribe link, processed instantly and respected across all future sends and automations.

**Data access and deletion:** export or delete individual subscriber records directly from the management panel, fulfilling access and erasure requests without third-party tools.

## Installation & Setup
Getting started with weMail takes under ten minutes.

1. Install and activate weMail from the WordPress plugin directory.
2. Create a free weMail account or connect an existing one from the plugin dashboard.
3. Go to **weMail → Settings → SMTP** and connect your preferred gateway. weMail walks through API key setup for each supported sending provider step by step.
4. Create your first subscriber list.
5. Build a lead form using the optin form builder and publish it to your site.
6. Set up a welcome email in the email automation builder to greet every new subscriber automatically.

The onboarding wizard guides you through each step. Most users complete initial setup (including sending setup and first optin form) in a single session. For WooCommerce stores, enable the integration under **weMail → Integrations** to begin syncing customers and configuring store-related emails.

## 🔒 Privacy Policy

weMail collects telemetry data upon user confirmation to troubleshoot problems faster and make product improvements.

Learn more about how [weMail collects and uses data](https://getwemail.io/privacy-policy/).

Additionally, review [weDevs privacy policy](https://wedevs.com/privacy-policy/) for complete information.

## More Products from weDevs
* [**Dokan**](https://wordpress.org/plugins/dokan-lite/) – WooCommerce multivendor marketplace solution

* [**WP User Frontend**](https://wordpress.org/plugins/wp-user-frontend/) – Frontend post submission, user registration, profile builder

* [**Happy Addons for Elementor**](https://wordpress.org/plugins/happy-elementor-addons/) – 143+ free & pro Elementor widgets

* [**WP Project Manager**](https://wordpress.org/plugins/wedevs-project-manager/) – Project management with Kanban board, Gantt charts

* [**weDocs**](https://wordpress.org/plugins/wedocs/) – Self-hosted knowledge base plugin

* [**WP ERP**](https://wordpress.org/plugins/erp/) – Complete ERP with HR, CRM, and accounting

* [**Texty**](https://wordpress.org/plugins/texty/) – Lightweight SMS notification plugin

* [**wePOS**](https://wordpress.org/plugins/wepos/) – WooCommerce point of sale solution

== Frequently Asked Questions ==

= How is weMail different from other email marketing plugins? =

Most WordPress email marketing plugins store subscriber and campaign data locally, bloating your database and slowing your site as lists grow. Others fully offload to a third-party service but remove control from your WordPress workflow. weMail combines both strengths: a native WordPress interface with cloud-based data storage, full SMTP flexibility, and pricing up to 88% cheaper than Mailchimp at equivalent subscriber volumes. For teams evaluating weMail as a Mailchimp alternative, the cost difference compounds quickly at scale.

= Does weMail work with my existing SMTP provider? =

Yes. weMail supports **Amazon SES**, **SendGrid**, **Mailgun**, **SparkPost**, **Postmark**, **Elastic Email**, **SparkPost EU**, and **SMTP.com**. If you have an account with any of these SMTP providers, connecting it takes only a few minutes using an API key or SMTP credentials. No extra plugins needed.

= Can I migrate my subscribers from Mailchimp or another platform? =

Yes. weMail's import wizard accepts any standard CSV file and includes guided import flows for common platforms. Tags, custom fields, and subscription status transfer cleanly. Previously unsubscribed contacts are respected and will not be re-added to active lists.

= Is double optin required? =

**Double optin** is optional and configured per list. Enable it for compliance-sensitive audiences where list quality matters most. Disable it to maximize registration conversion rates for traffic you've already warmed through other channels.

= Does weMail slow down my WordPress site? =

No. Subscriber data, campaign history, and analytics live in weMail's cloud infrastructure, not your WordPress database. The plugin footprint is lightweight and subscriber operations do not run heavy server queries. Site performance is unaffected at any list size.

= What happens to my data if I cancel? =

Your subscriber data is always yours. CSV export is available on every plan, including before cancellation. weMail does not lock lists, templates, or historical reports behind a paywall at the moment of export.

= Does weMail support WooCommerce abandoned cart recovery? =

Yes. With the WooCommerce integration active, weMail detects abandoned carts and triggers a recovery sequence of transactional emails on a schedule you define. Timing, number of messages, and content are all configured in the email automation builder. This feature is available on paid plans and delivers strong ROI with no ongoing manual effort.

weMail development repository on [GitHub](https://github.com/weDevsOfficial/wemail/)

== Screenshots ==

1. Dashboard Overview
2. Subscriber Lists
3. Subscriber Overview
4. Campaign Report
5. Drag & Drop Builder
6. A/B Testing
7. Automation
8. Template Library
9. Email Sending Gateways
10. Import Data
11. Forms
12. Team Management
13. Integrations
14. New Post Notification


== Changelog ==
= v2.1.10 - (15th Dec, 2026) =
* Fix: the WooCommerce checkout signup checkbox now shows on stores that use the block checkout (the default since WooCommerce 8.3), and ticking it subscribes the buyer to the chosen list. Needs WooCommerce 8.9 or later

= v2.1.9 - (11th Nov, 2026) =
* Fix: campaigns written in the Writing Focused Editor now keep their links and formatting when saved and sent, instead of links turning into plain text
* Fix: in the Writing Focused Editor, numbers stay exactly as typed (19.99 was being saved as 19) and code blocks keep their line breaks
* Fix: the e-commerce integration settings are restored when a site reconnects after the plugin was deleted, so the screen no longer shows sync as on while no orders are being sent
* Fix: the abandoned cart recovery link now applies the coupon from the email for guest shoppers, instead of WooCommerce refusing it with "Please enter a valid email at checkout"

= v2.1.8 - (6th Nov, 2026) =
* Fix: importing subscribers from an uploaded CSV now reads the file directly from the server instead of downloading it from its own URL, so imports work on sites that block loopback requests, sit behind HTTP authentication or use a certificate WordPress does not trust
* Fix: a CSV file that cannot be read, is empty, or has a missing or duplicated column header is now rejected with a clear error message instead of causing a PHP fatal error or importing broken data

= v2.1.7 - (29th Oct, 2026) =
* Fix: site visitors who are not logged in to WordPress can subscribe through weMail forms again (the form submit and visitor count requests were being refused for them)
* Fix: a malformed form submission request no longer causes a PHP fatal error — the plugin now rejects invalid form data with a clear 4xx response and sends nothing to the weMail cloud
* Security fix: tightened REST route permissions so unprivileged users can no longer read private data (including WooCommerce coupon codes)
* Security fix: blocked an unauthenticated fatal error caused by the Popup Builder integration on sites where that plugin is not active
* Security fix: campaign customizer routes no longer crash when the weMail cloud is unreachable
* Security fix: saving accessible roles now keeps the saved state consistent with the response
* Security fix: save-options route now reports refused keys instead of always reporting success
* WordPress.org readiness: stopped the third-party Headway changelog widget from loading in the weMail admin, bundled the Lato font locally in the email customizer instead of Google Fonts, and documented all external services in the readme
* WordPress.org readiness: release packaging, plugin header and readme metadata fixes
* Fix: the video thumbnail route now rejects invalid source and video_id values instead of forwarding them to the weMail cloud request path
* Fix: the site disconnect route no longer accepts an empty key, and a failed site connection no longer stores an empty key

= v2.1.6 - (26th Sep, 2026) =
* Tested compatibility with WordPress 7.1

= v2.1.5 - (17th Jun, 2026) =
* Enhance readme file

= v2.1.4 - (17th Jun, 2026) =
* Enhance readme file

= v2.1.3 - (23th May, 2026) =
* Fix reflected XSS vulnerability in form preview AJAX handler

= v2.1.2 - (13th May, 2026) =
* Fix Fluent Forms 6.x compatibility issues

= v2.1.1 - (28th April, 2026) =
* Add WooCommerce Subscriptions integration with triggers for subscription created, cancelled, renewed, and expired events

= v2.1.0 - (31st March, 2026) =
* Abandoned cart feature

= v2.0.14 - (16th March, 2026) =
* Enhance readme file

= v2.0.13 - (5th March, 2026) =
* Added null handling for order creation and modification dates to prevent errors when date values are missing.

= v2.0.12 - (25th Feb, 2026) =
* Added purchased product category wise segmentation
* Added customer lifetime summary for wooCommerce
* Enhance date picker
* Improve automation searching
* Fix automation created at duplication issue

= v2.0.11 - (20th Feb, 2026) =
* Added support for WooCommerce 'order-create' and 'pending-payment' order statuses

= v2.0.10 - (10th Feb, 2026) =
* Fixed issue for csv import

= v2.0.9 - (22nd Jan, 2026) =
* Fixed issue for csv import

= v2.0.8 - (19th Jan, 2026) =
* Refactor permission callbacks for form and CSV handling
* Fix Wordfence security scan issues

= v2.0.7 - (19th Dec, 2025) =
* Handle API calls when the API key is missing
* Update plugin uri

= v2.0.6 - (18th Nov, 2025) =
* Improve handling of WP_Error on remote calls

= v2.0.5 - (12th Nov, 2025) =
* Fixed permisison checking to access rest api

= v2.0.4 - (6th Nov, 2025) =
* Prevents disconnection after updating the plugin

= v2.0.3 - (20th Oct, 2025) =
* Improved mail deliverability
* Email tracking using wp site domain
* Prevent disconnection after updating the plugin

= v2.0.2 - (15th Oct, 2025) =
* Fixed RSS campaign issue

= v2.0.1 - (17th June, 2025) =
* Fixed permission checking for remote calling

= v2.0.0 - (11th Sept, 2025) =
* Introduced yearly subscription plans.
* Added one-click onboarding setup
* Free and Pro plans now support unlimited subscribers
* Redesigned onboarding system for a smoother user experience.
* Enhanced API security by implementing a proxy layer.

= v1.14.16 - (27th June, 2025) =
* **Fix** Resolved the issue with CSV importing for remote media URLs

= v1.14.15 - (23rd June, 2025) =
* **Fix** Resolved CSV import issues on PHP 8.1 and 8.2.

= v1.14.14 - (25th Apr, 2025) =
* **Fix** Fix vulnerability issue for access admin user

= v1.14.13 - (15th Apr, 2025) =
* **Enhancement**: Added functionality to send transaction disable notification emails to all admin users, with a compatibility layer for both updated and legacy plugin versions

= v1.14.12 - (5th Mar, 2025) =
* Updated tested up to WordPress 5.6 or higher
* Updated tested up to PHP 7.4 or higher

= v1.14.11 - (5th Mar, 2025) =
* **New**: Add lists subscribers endpoint to client api
* **Enhancement**: Added a pre-send validation to ensure campaigns are properly saved and configured before initiating the sending process.
* **Fix**: Enable transactional email settings where deleting a list used in settings would cause an error. Now, the system checks for list usage and displays active settings before allowing deletion.
* **Fix**: Blank page when accessing automation email templates, ensuring proper template rendering.
* **Fix**: Tags were not displaying correctly in the automation trigger field, improving tag selection and visibility.
* **Fix**: Form builder where header text color settings were not being applied correctly

= v1.14.10 - (24th Dec, 2024) =
* Fix translation loading triggered too early notice

= v1.14.9 - (14th Nov, 2024) =
* WordPress 6.7 compatibility

= v1.14.8 - (14th Nov, 2024) =
* WordPress 6.4.7 compatibility

= v1.14.7 - (4th Oct, 2024) =
* Editor enhancement
* Update team feature

= v1.14.6 - (15th Aug, 2024) =
* Fix vulnerability issue for form preview

= v1.14.5 - (21st May, 2024) =
* Remove deprecated library danielsjules/stringy

= v1.14.4 - (25th Mar, 2024) =
* WordPress 6.4.3 compatibility

= v1.14.3 - (25th Mar, 2024) =
* Fix notice vulnerability issue
* Fix help tools permission checking

= v1.14.2 - (11th Sep, 2023) =
* Update appsero apk version

= v1.14.1 - (10th Aug, 2023) =
* WordPress 6.3 compatibility

= v1.14.0 - (13th Jul, 2023) =
* **New:** Added Elementor Form integration
* **Fixed** Fluent Form integration mapping field issue

 = v1.13.1 - (8th May, 2023) =
 * Fix variant product for woocommerce
 * Fix product type for edd
 * Fix wpforms and gravity forms issue

= v1.13.0 - (28th March, 2023) =
 * Added A/B testing campaign
 * Added Custom field for subscribers
 * Added support for all Amazon AWS Regions
 * Added block temporary/fake emails
 * Added Suppression List (Blacklisting emails)
 * Fix wooCommerce product re-sync with weMail Automation

 = v1.12.1 - (06th January, 2023) =
 * Fixed AffiliateWP <> weMail Integration

= v1.12.0 - (22th October, 2022) =
 * Fixed order completed status on EDD

 = v1.11.0 - (30th August, 2022) =
 * Added settings tab on Image block
 * Enhance and fixed ecommerce stats issue

= v1.10.5 - (19th August, 2022) =
 * Ignore sticky posts on **New Post Notification**

= v1.10.4 - (16th August, 2022) =
 * **Fixed** HTML entity decoding issue on **New Post Notification**

= v1.10.3 - (19th July, 2022) =
 * **Fixed:** Install script

= v1.10.2 - (20th June, 2022) =
 * **Fixed:** Ignored subscription item of WooCommerce order
 * Reorder **Automations** menu item

= v1.10.1 - (10th June, 2022) =
 * **Fixed:** Form opt-in loading issue

= v1.10.0 - (9th June, 2022) =
 * **New:** Added Everest Form Integration
 * **New:** Added New Post Notification Campaign
 * Support IMAP for SMTP bounce handling
 * **New** Added Sendinblue email gateway
 * Added **Unsubscribe from lists** action

= v1.9.0 - (15th February, 2022) =
 * **New:** Advanced Automation

= v1.8.0 - (8th December, 2021) =
 * **Enhanced:** Ecommerce feature
 * **Fixed:** To email address on list export complete mail
 * **Fixed:** Mailchimp sync issue
 * **Added:** CTA button on transactional email failed mail

= v1.7.0 - (30th September, 2021) =
 * **Enhanced:** weMail Gutenberg block
 * **Enhanced:** New site connection
 * **Fixed:** WordPress 5.8 compatibility
 * **Fixed:** weMail widget issues


= v1.6.1 - (16th April, 2021) =
* WordPress 5.7 compatibility

= v1.6.0 - (18th February, 2021) =
 * **New:** Added Sendinblue importer.
 * **New:** Added GetResponse importer.
 * **New:** AffiliateWP integration.
 * **New:** Added minute frequency on automatic campaign.
 * **New:** send test mail from Email sending settings section.
 * **New:** Mailjet integration.
 * **New:** Calculate & display revenue per campaign.
 * **Fixed:** Refactor importer.
 * **Fixed:** Fix MailPoet Importer.
 * **Fixed:** Fixed event name show on automatic campaign.

= v1.5.0 - (28th January, 2021) =
 * **New:** Stripe integration.
 * **New:** Paypal integration.
 * **New:** Convertkit integration.
 * **New:** Mailjet integration.
 * **Fixed:** Ecommerce sync optimization.
 * **Fixed:** form integration UI & settings.

= v1.4.1 - (1st January, 2021) =
 * **Fixed:** Handled fatal error on post update.

= v1.4.0 - (30th December, 2020) =
 * **New:** Added opt-in form prebuilt template.
 * **New:** Added elementor integration.
 * **Fixed:** weMail test connection check from help menu.
 * **New:** CRM integration moved from settings to integrations page.

= v1.3.0 - (7th December, 2020) =
 * **New:** Remove site info from plugin and wemail on site delete.
 * **New:** Lato font support.
 * **New:** ERP existing contact sync.
 * **New:** Added columns in form builder.
 * **New:** Added image block in form builder.
 * **New:** Send campaign failed error to campaign creator.
 * **New:** Integrations tab/menu & group all integrations.

= v1.2.0 - (10th November, 2020) =
 * **New:** Easy Digital Downloads(EDD) integration.
 * **New:** Popup Maker integration.
 * **New:** Added Mailerlite importer.
 * **New:** Added Active Campaign importer.
 * **New:** API Key Masking for email gateways.
 * **New:** Fastspring Webhook Support.
 * **New:** Create segments while creating campaign.
 * **New:** Added tinyMCE Editor on HTML Field of the form opt-in Builder.
 * **New:** Added Play Button on Video Thumbnail.
 * **New:** Added Option forms "except pages" option.
 * **Fixed:** Fixed double opt-in redirection.
 * **Fixed:** Help Menu improvements.
 * **Fixed:** Form integrations UI improvement.
 * **Fixed:** Fixed text block switching issue on Email Customizer.
 * **Fixed:** Fixed Drag & Drop editor white text white background.
 * **Fixed:** Fixed Double opt-in message customization.
 * **Fixed:** Fixed Email Template not loading issue.

= v1.1.2 - (2nd November, 2020) =
 * **Fixed:** Fixed weMail teams issue on adding/updating new user.
 * **Fixed:** Fixed forms button initialization error on classic block.

= v1.1.1 - (7th October, 2020) =
 * **Fixed:** Fixed woocommerce order permalink.

= v1.1 - (30rd September, 2020) =
 * **New:** WooCommerce Integration, Auto append opt-in forms after blog posts, Help Menu.
 * **Integrations:** Fluent Forms, Formidable Forms, HappyForms.
 * **Fixed:** Setup wizard issue, Automatic campaign unsubscribe, weMail Forms Table Creation Issue, Handle Reply-To, CC, and BCC Address on Transactional Email.

= v1.0.8 - (23rd August, 2020) =
 * **Fixed:** Fixed missing table form creation issue when installing the plugin.

= v1.0.7 - (26th August, 2020) =
 * **Fixed:** Fix missing permission callback for Mailpoet rest api.

= v1.0.6 - (19th August, 2020) =
 * **Fixed:** Redirect to weMail setup page after installation.

= v1.0.5 - (18th August, 2020) =
 * **Fixed:** onBoard new or existing sites from the plugin during the setup process.

= v1.0.4 - (14th August, 2020) =
 * **Fixed:** Load forms from the local database on classic editor.

= v1.0.3 - (14th August, 2020) =
 * **Fixed:** Fixed PHPMailer issue in wp version 5.5.

= v1.0.2 - (14th July, 2020) =
 * **Fixed:** Fixed api error during connecting.

= v1.0.1 - (02nd July, 2020) =
 * **New:** Onboard sites that have not already been onboarded.
 * **New:** Added billing menu & pricing plan
 * **New:** Global padding support in customizer
 * **New:** Added more email templates

= v1.0.0 - (04th June, 2020) =
 * **Fixed:** Gutenberg form block issue fixed.
 * **Fixed:** Load forms and opt-in form settings from wp database
 * **Fixed:** Remove transactional rest endpoint

= v0.15.0 - (04th May, 2020) =
 * **New:** Onboard new users.

= v0.14.0 - (30th March, 2020) =
 * **Fixed:** Fixed WP User deletion Error.
 * **Update:** Divider Content Type width property.
 * **Update:** Shortcode from [user:email] to [subscriber:email] on template footer.

= v0.13.0 - (24th February, 2020) =
 * **New:** Added additional links for wemail plugin in plugins page.
 * **New:** Added group description to the exporter.
 * **Fixed:** Updated policy guide format.
 * **Fixed:** Override phpmailer to send transactional emails using wemail.
 * **Fixed:** Fixed failing on failed email responses.

= v0.12.0 - (7th February, 2020) =
 * **Fixed:** Updated null response to solve loading issue.

= v0.11.0 - (4th December, 2019) =
 * **New:** Added support for sending site transactional emails using weMail.

= v0.10.0 - (30th October, 2019) =
 * **New:** Added teams section to manage weMail users.

= v0.9.0 - (15th October, 2019) =
 * **Fixed:** Updated plugin description.

= v0.8.0 - (10th October, 2019) =
 * **Fixed:** Fixed WP Post Block issue in campaign builder

= v0.7.0 - (1st October, 2019) =
 * **Fixed:** Fixed issue on my-account page
 * **Fixed:** Fixed "site is experiencing technical difficulties" issue

= v0.6.0 - (10th September, 2019) =
 * **New:** Added support for preview on Gutenberg wemail block
 * **Fixed:** Fixed issue on import using mailpoet

= v0.5.0 - (27th August, 2019) =
 * **New:** Added support for Woocommerce product block in campaign builder
 * **New:** Added  support for woocommerce, comment, and registration form opt-in
 * **New:** Added  support for type and conversion metrics on forms listing

= v0.4.0 - (22th August, 2019) =
 * **New:** Added support for specific page redirection in double opt-in settings

= v0.3.0 - (24th July, 2019) =
 * **New:** Added support for guttenberg block
 * **New:** Added support for countdown timer in template builder
 * **New:** Added support for Segmentation & tagging
 * **Fixed:** Fixed some issue in form builder

= v0.2.0 - (19th June, 2019) =
 * **New:** Added support for multiple buttons in campaign builder
 * **Fixed:** Fixed WP Post Block issue in campaign builder

= v0.1.0 =
 * Initial release

== Upgrade Notice ==

Nothing here right now.
