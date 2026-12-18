---
published: false
---

# Privacy Policy

<nav aria-label="Legal information">
<a href="https://sprintrunapp.github.io/SprintRun-Android/PRIVACY_POLICY.html">Privacy Policy</a> · <a href="https://sprintrunapp.github.io/SprintRun-Android/delete-account.html">Account Deletion</a>
</nav>

**Effective date: December 18, 2026.**

SprintRun is operated by **Krzysztof Schramm, SprintRunApp — Netherlands**. This policy explains how we process account information, fitness records, location-related information, purchases and technical data.

**Data controller:** Krzysztof Schramm. The controller is responsible for deciding why and how your personal data is processed.

**Privacy contact:** [contact@sprintrunapp.com](mailto:contact@sprintrunapp.com). You can use this address for privacy questions and to exercise your data protection rights.

### Privacy at a glance

- SprintRun uses account details and fitness records to provide the features you choose. Private sprint history stays on your device; cloud-backed features send the records described below.
- Public competition is optional, requires Premium and is limited to declared ages 16+. Public exact age in Sprint rankings is a separate choice you can withdraw.
- Location supports workouts and maps. Google services also process technical data; advertising and analytics have separate privacy choices.
- You can request access, correction or deletion, withdraw public participation, or contact contact@sprintrunapp.com. Limited security and legal retention exceptions are explained below.

### Contents

- [1. Account and profile information](#section-1)
- [2. Fitness records and content you provide](#section-2)
- [3. Public rankings](#section-3)
- [4. GPS, location and maps](#section-4)
- [5. Premium purchases and Google Play](#section-5)
- [6. Firebase, analytics, advertising and other SDKs](#section-6)
- [7. When information is disclosed](#section-7)
- [8. Retention and deletion limits](#section-8)
- [9. Request deletion or contact us about your data](#section-9)
- [10. Legal bases for processing](#section-10)
- [11. Your GDPR rights and complaints](#section-11)
- [12. Security and policy updates](#section-12)

<a id="section-1"></a>

## 1. Account and profile information

Registration uses your email address, chosen username, selected country and declared age. Version 112 does not ask you to provide gender. Firebase Authentication processes your sign-in credentials and provides an account identifier. We use account information to operate your account, protect access, associate your records with you and provide account-related support.

Existing registered users can continue to sign in. During the initial transition, the older registration flow remains available and can still save gender. That unnecessary collection is being ended. At the registration cutover, requests from older clients that write gender are rejected; update to the supported flow. New registration through the version 112 service becomes available only after its account and username safeguards are confirmed. A short registration interruption may occur between closing the old writer and opening the supported flow; it does not disable existing account sign-in. You do not have to buy Premium to keep an existing Free account. Registration is not forced when you open the app; some account-linked features require a registered account.

Version 112 does not request or newly save gender in its registration form, local settings, new workout records or Sprint submissions. The updated server registration and result services do not copy this field from compatibility requests into records. The registration cutover blocks direct gender writes and identified profile aliases from older clients before historical field removal. Older offline installations may still hold or locally request information until updated. After cutover, they cannot upload it through the blocked paths.

Historical gender values may still be present in protected profiles, older Sprint records, local storage and backups. Selective removal follows the registration cutover and writer restrictions described above, preserving account identifiers, names, results, progress and Premium. The fields are not public ranking fields and are not used for marketing or new features. Neither publication of this policy nor release of version 112 confirms that cleanup has finished. Section 8 explains local copies and backup limits.

We use declared age for the private profile and eligibility for public participation from age 16. You separately choose whether your exact age is public in Sprint rankings. Participants with and without public age share the same ranking, times, positions and rules. We do not use age or historical gender for our own marketing targeting. Google SDK processing is described separately in section 6.

Account-profile information and public competition records are separate records. Direct client access to your cloud profile and its subcollections is restricted to the account owner. Other app users cannot read your profile through those direct database requests. Authorized backend and administrative services have separate server permissions to process information for the purposes described in this policy. Local app settings are a separate device-held copy; they are not themselves a public ranking.

These access restrictions also protect direct client reads of underlying Sprint result documents, including their subcollections and user entries in the leaderboard collections: reads are restricted to the account owner. Public ranking information remains available through the ranking service as explained in section 3. Older app versions using unrestricted direct database queries may no longer be able to load some profiles or rankings. Access restrictions do not by themselves migrate or delete profile or result data, and historical gender can remain stored pending selective removal.

The country you select is a profile and ranking field used to display a country and flag. It is not a request for your race or ethnicity, proof of citizenship, or your current physical location. We do not use this field to classify race or ethnicity.

The Arena, including Sprint Challenges and The World Challenge, requires Premium. Free Zone is a separate, free area of the app. A Free account does not itself grant entry to The Arena. The privacy choices in this policy do not change subscription requirements, the availability of other modules, or event rules. You can use the private training features available to your access level without joining public rankings or publishing your age.

Free features can use an anonymous Firebase account without a registered profile. Anonymous sign-in still creates an account identifier; it does not mean that no information leaves your device or that all activity is anonymous. Analytics, advertising and other service SDKs can also process technical information without a registered account.

<a id="section-2"></a>

## 2. Fitness records and content you provide

SprintRun supports sports training and recreational competition. Your private sprint-workout history, including individual training records, is stored locally on your device. For the four public Sprint distances (60, 100, 200 and 400 metres), the cloud ranking record keeps your best result for each distance, with the related profile and result metadata described in section 3; it is not an upload of your complete private sprint history.

True Strength sends a compact, account-linked progress snapshot to Firebase so you can restore and continue your progress. It contains the programme day index, whether the elite stage is unlocked, an update timestamp and progress by exercise group. Each group contains the current level and step, success streak, best repetition count, best duration in seconds, and whether mastery is unlocked and passed. This is not a detailed diary of every exercise, set or repetition, but it does include those best-performance measures. Separate operation records hold account and attempt identifiers, attempt type and state, admission/completion/abandonment times where applicable, progress versions, free-workout usage and security fingerprints used to validate completion and avoid duplicates.

Other enabled features, including High Kicks, Challenge Yourself and World Challenges, can process their own exercise results, repetitions, durations, goals, progression and competition scores. Names you give to challenges or custom exercises are also information you provide. Their cloud-backed operations and pending submissions are separate from device-only sprint history. A pending local outbox for a cloud-backed feature can send its data when a connection returns.

**Challenge Yourself appearance:** your selected visual theme describes appearance, not gender or health. Local copies support display. A saved theme, where available with your private challenge, follows that challenge’s retention and deletion. It is not a public Sprint or World ranking field.

**Challenge Yourself daily reminders:** the reminder setting, selected local time and a date marker used to prevent repeat reminders are stored on your device for the relevant signed-in account. The local scheduler uses the account identifier and locally held challenge progress to decide whether there are unfinished daily goals and to avoid duplicate reminders. These reminder preferences are not uploaded by the reminder mechanism, and it does not use a separate Firebase push notification to deliver this daily reminder. The notice uses generic wording and opens Challenge Yourself, rather than displaying detailed exercises or results. You can change or disable reminders in Challenge Yourself; delivery also requires the applicable Android notification permission and enabled notification channel. The stored preference does not override a system refusal. Android may delay delivery. These local reminders are separate from World Challenge notifications and from normal authentication, synchronization and SDK communications.

We use these records to provide the workout, progression, recovery or competition feature you request. SprintRun does not intentionally collect medical diagnoses or information about illnesses and does not provide a medical diagnosis. Please do not put medical information in challenge or exercise names or send it unnecessarily to support. Information stored only on your device is not thereby transmitted to SprintRun; this does not mean that operational SDKs, maps, analytics or advertising make no separate transmissions.

<a id="section-3"></a>

## 3. Public rankings

### What other people can see

The new participation and withdrawal controls below become available as the service rollout and compatible version 112 reach you. This edition is available before the service accepts the new ranking choices. Older versions can use the support route described below; an older acknowledgement does not authorize public exact age. This rollout does not itself mean that historical gender fields have been removed.

Public ranking entries are visible to other people who access the public ranking service, not just to your contacts or other people you know. They may copy the displayed information. Making selected results public does not grant access to the private account profile or grant Premium participation rights.

Public Sprint Challenges and The World Challenge are available only to participants aged 16 and over. We use the age declared for your SprintRun account; this is not independently verified age. If that age is below 16, missing, invalid or inconsistent, you cannot start a public attempt or publish new results until the issue is resolved. You can still use private training and features that do not publish public results. Client apps cannot change an existing account age to unlock participation; contact support if your recorded age needs correction. This restriction does not introduce parental authorisation or family accounts. It does not automatically delete historical results; the removal procedure below remains available.

Public competition participation is optional and remains subject to Premium and the applicable sports rules. Sprint Challenges cover 60, 100, 200 and 400 metres. Public Top Five rows include your username, selected country, sprint time and ranking position. Your exact declared age is included only when your current server-recorded choice permits it; otherwise the age field is omitted. Refusing or withdrawing age publication does not change your time or position or place you in a different ranking. The app can show a country flag and speed calculated from the distance and time. The service also indicates whether a result belongs to the current signed-in viewer. It does not return gender, email, the full profile or the underlying account identifier in those public rows. The separate Premium position service returns the authenticated participant's own account identifier and position after checking their entitlement; it does not provide other participants' profiles. Do not enter a real name as your username if you do not want it associated with public results.

Protected Sprint result documents hold the account identifier, result date and performance metadata needed for the ranking. Historical records can still contain gender pending selective removal; new submissions through the updated backend do not copy that field. Those documents are not publicly readable through direct client database access: reads are restricted to their owner. Authorized server services have separate permissions to produce ranking responses and operate the service. Keeping data in these protected documents is separate from making selected ranking fields public. The restrictions cannot remotely erase copies other people obtained before they took effect.

The World Challenge in The Arena publishes your username, selected country, competition score, position and a pseudonymous participant identifier. It does not publish your age or gender. Results can appear in global and country rankings. Final Top 5 results may appear in historical rankings and the Hall of Fame. A pseudonymous identifier is not necessarily anonymous.

The PUBLIC RANKINGS screen separates sports rules from the optional Sprint age choice. It offers **PARTICIPATE WITH MY AGE**, **PARTICIPATE WITHOUT MY AGE**, or **NOT NOW**, with no choice preselected. Both participation choices enter the same ranking under the same sporting and Premium requirements. NOT NOW leaves the private training features available to your access level intact. Confirmation of sports rules is not automatically GDPR consent to disclose age. World participation does not publish age and has no age-publication choice. Each World event remains your choice.

We record your participation and age-publication choices with your account identifier, the notice and its version, the scope and time of the decision, and safeguards against outdated submissions. Earlier acknowledgements do not authorize age disclosure. A qualifying Sprint result may update your best result when accepted. World publication follows acceptance and the event schedule.

### Stop future participation or remove existing results

Version 112 provides two authenticated actions in **Settings → Public Rankings Privacy**:

- **WITHDRAW PUBLIC AGE:** stops the server returning your exact age. Your public result, position, account and private training remain. Your current choice applies when ranking information is returned.
- **WITHDRAW PUBLIC PARTICIPATION:** after your confirmation, blocks further Sprint and World publication across devices and removes the public results, including historical World rankings and the Hall of Fame. Old pending operations cannot restore them. Removal can finish in stages, while the accepted withdrawal immediately prevents public display and further publication. You do not need to email support merely to withdraw while signed in to your account.

The backend must confirm the request before the app reports success. A failed or offline request is not confirmation of withdrawal. You can later make a new explicit choice; this does not restore removed results or re-enter a retired World event.

The current version also provides **CONTACT SUPPORT** in Public Rankings Privacy. Older versions may instead show **REQUEST REMOVAL OF PUBLIC RESULTS / OBJECT**. You can always email [contact@sprintrunapp.com](mailto:contact@sprintrunapp.com?subject=Remove%20public%20SprintRun%20results). Tell us whether your request concerns Sprint rankings, World rankings including the Hall of Fame, particular World events, or both. The email route remains available, including when you cannot use the app. Sending an email does not itself remove results. We verify account ownership and confirm the scope before carrying out removal. For this email-based process, we may send a verification code to the address linked to your Firebase account; it expires after 48 hours. Do not send passwords, purchase tokens or identity documents.

**Version 111 and other older clients:** they may not show the age-choice buttons or authenticated withdrawal actions available in version 112. An old acknowledgement does not authorize public age disclosure. The new publication protections block earlier direct Sprint publication, so an older client may need an update to publish a new public result. At registration cutover, older requests containing gender are rejected as described in section 1. Older clients requiring removed profile fields may also need an update after cleanup. Existing accounts, private records and Premium are not deleted by these restrictions. If your installed version does not offer the controls, use a compatible version 112 build when available or contact support. Do not rely on an older device-only switch as confirmation of a server withdrawal.

After effective removal, we do not keep the removed public results for an additional retention period. We also prevent old pending submissions from restoring those results. Minimal private security markers remain as explained in section 8. Removal of public results alone leaves your account, profile, private workout history, Premium and Google Play subscriptions intact. Whole-account deletion is a separate request described in section 9.

Choosing to participate again can create new results; it does not restore removed results. A removed World event cannot be re-entered or used to regain attempts; future events remain available. Historical positions of other participants are not automatically recalculated, so a ranking can contain a gap. We cannot remotely erase screenshots or copies already downloaded by other people. Online results and refreshed World rankings reflect the removal.

<a id="section-4"></a>

## 4. GPS, location and maps

With your Android location permission, SprintRun uses GPS and precise location to measure your movement and calculate workout time, speed and distance on your device. SprintRun does not store GPS coordinates or routes in its Firebase workout-result records; those records contain performance measurements and timestamps.

Google Maps is a visual aid showing your current position. Google Maps and Google Play services may separately process location and technical data when providing their services. Map requests, the viewed area and camera interactions can convey location-related information to Google. The data processed depends on the services used and your device and account settings. We do not claim that all location information stays on your device. See [Google's Privacy Policy](https://policies.google.com/privacy) and [Maps SDK data disclosure](https://developers.google.com/maps/documentation/android-sdk/play-data-disclosure).

Google Maps also processes technical information such as device and network details, IP address, a Maps identifier, crash information and map interactions. Analytics and advertising services can estimate your general area from an IP address. This is separate from the country you choose for your profile and flag.

You can restrict or revoke location permission in Android settings. GPS-dependent measurements and map features may then stop working. Changing this permission does not turn off all analytics or advertising data processing.

<a id="section-5"></a>

## 5. Premium purchases and Google Play

Google Play handles Premium purchases and subscriptions. SprintRun receives purchase-related information such as a purchase token, product and entitlement status, and uses account-related purchase binding to verify access, prevent misuse and restore appropriate access. The backend may retain purchase ownership and status records as described below. Referral information may be used for purchase attribution where applicable.

The Google Play payment interface handles payment details directly. SprintRun does not receive your payment card number through this billing integration. Purchase history and purchase identifiers are still data processed by SprintRun and its services.

Analytics can also record purchase and subscription events. Deleting your SprintRun account does not cancel a Google Play subscription, issue a refund or automatically transfer an old purchase to a new account. Manage or cancel subscriptions separately in [Google Play](https://play.google.com/store/account/subscriptions). Cancellation is not required to request account deletion.

<a id="section-6"></a>

## 6. Firebase, analytics, advertising and other SDKs

### Firebase services

We use Firebase Authentication, cloud data services and backend functions for account access, storage, synchronization and app features. Requests can carry an account identifier. Firebase App Check and Play Integrity are used to protect backend access and detect unauthorized or abusive requests. Firebase Cloud Messaging supports opted-in notifications and related service identifiers.

See [Firebase privacy information](https://firebase.google.com/support/privacy).

### Google Analytics for Firebase

SprintRun includes Google Analytics for Firebase. When enabled for the applicable purposes, it can collect an app-instance identifier, advertising identifiers where available, approximate location derived from IP, screen and session activity, and purchase-related events. We use analytics to understand app usage and performance. Some events are collected automatically once collection is enabled; the SprintRun 112 controls are explained below.

The Analytics settings confirmed on December 14, 2026 have Google Signals disabled and user-provided data collection not activated. These settings do not turn off Analytics itself. Granular location and device data collection remains enabled: where Analytics collection is permitted, this can include city-level information derived from IP and device details such as model and operating system. This is separate from permission to use precise GPS location for a workout. See Google's [Analytics location and device controls](https://support.google.com/analytics/answer/12017362).

Analytics uses an app-instance identifier, which is different from the identifier used to sign in to your SprintRun account. Version 112 does not assign the optional Analytics User-ID.

There are no direct Google Analytics-to-AdMob links configured in the Analytics property as confirmed on December 14, 2026. This does not disable the AdMob SDK or its independent processing of advertising data. The separate Analytics retention settings are explained in section 8.

Additional processing can depend on Google service settings and integrations. We do not represent every Google service as processing information only on our behalf. See [Google Analytics data privacy information](https://support.google.com/analytics/answer/6004245).

### Google AdMob

SprintRun uses Google AdMob to load and display rewarded advertisements. The advertising service collects and shares information such as approximate location derived from IP, advertising or app identifiers, ad interactions and technical diagnostics, including crash information. This information supports advertising, measurement, analytics and fraud prevention. Data may be processed when an ad is requested or loaded, even if you do not watch it.

An English-language European privacy message is published for SprintRun through AdMob, last changed on December 11, 2026. The message and privacy-options interface provide the applicable choices. Where advertising partners are used, recipients can include advertising technology providers involved in ad delivery, measurement and fraud prevention, subject to the applicable choices and terms. This policy does not imply that a particular mediation partner is enabled or that all such processing depends on a direct Analytics-to-AdMob link.

SprintRun 112 uses Google's User Messaging Platform (UMP) to request applicable advertising and analytics choices and offer privacy options in Settings where Google requires them. Advertising, advertising personalization and analytics are separate purposes. The app starts with Analytics collection and the relevant consent signals disabled, then updates them from Google's available purpose signals. It does not treat permission to request an ad as permission for Analytics.

Where offered, you can refuse consent and revisit **Settings → Privacy Choices** or **Privacy choices** on the rewarded-ad screen. Version 112 requires both UMP eligibility and the applicable advertising-purpose and Google-vendor choices before initializing or requesting ads. Missing or denied required choices prevent the request; refusing personalization alone can still allow a non-personalized ad when its other requirements are met. Non-personalized requests explicitly disable personalization. SprintRun 112 does not use Limited Ads or programmatic limited ads to work around refusal. Consent Mode communicates choices; it is not a legal basis. Older app versions may have different controls.

In version 112, a denied Analytics-storage signal keeps Analytics collection disabled. Refusing personalization alone does not necessarily refuse Analytics or every advertising purpose. Non-personalized ads still involve technical data, identifiers where permitted and advertising reporting; they are not data-free ads. Required device-access consent and the applicable provider-purpose choices must be respected. Necessary authentication, workout synchronization, purchase verification, Maps and backend security continue under their separate purposes and bases; they do not depend on advertising consent.

Choosing to watch a rewarded ad is separate from consent to personalization, analytics or other data processing. For a session behind an advertising gate, completing the stated ad earns access to that session; skipping, declining or an unavailable ad does not earn the reward. Premium provides the applicable access without an ad. You can leave the gate and use the features otherwise available to your access level: starter sessions 1-3, the separate Free Zone, free Challenge Yourself with a registered account, and the full free Sprint For Life programme with a registered account. True Strength offers its existing 21 completed free workouts before Premium is required. These features do not require advertising consent; account, ownership and ordinary feature requirements still apply. Daily Quest is not currently enabled. Existing access already earned is not revoked because you withdraw a data-processing choice. The Arena remains Premium-only. Advertising choices do not grant Premium or change sports rules.

Advertising choices are separate from the public-competition participation notice. Agreeing to compete is not advertising consent, and refusing advertising consent does not itself remove public results. This policy explains processing; reading it does not grant consent.

Android settings may let you delete or reset an advertising identifier and control location permissions. These settings limit particular uses of data, but do not stop every identifier or all service communications. See [AdMob privacy information](https://developers.google.com/admob/android/privacy) and [Google's Privacy Policy](https://policies.google.com/privacy).

### Maps and connected-device features

Google Maps processing is described in section 4 and [Google Maps Platform policies](https://developers.google.com/maps/documentation/android-sdk/policies). Version 112 disables Garmin integration: it does not initialize its connection adapter or start Garmin discovery, receivers or communications. Older active builds containing an enabled receiver may still use installed Garmin services to discover paired devices and receive device identifiers, names, connection status and watch-application presence messages while their main screen is open. Updating to version 112 stops that SprintRun receiver. This is not Garmin workout import, workout control or heart-rate reading; separate watch prototypes are not offered features of version 112.

<a id="section-7"></a>

## 7. When information is disclosed

Information leaves your device when you use cloud-backed features or when included SDKs communicate with their services. We use Google/Firebase for hosting, authentication and backend operations. Google Play handles billing; Google services provide analytics, advertising, maps and integrity checks as described above. Our support address, contact@sprintrunapp.com, is a standalone Namecheap Private Email mailbox. We do not forward incoming support mail to another email provider. Processing includes sender and recipient addresses, message contents, attachments you choose to send and mail-delivery metadata. Advertising, analytics and maps providers can process information under their own terms and privacy policies; not every such transfer is limited to acting solely on our instructions.

We disclose public ranking information as explained in section 3. We may also disclose limited information where necessary to meet an applicable legal obligation or protect against fraud and abuse. We do not promise that no data is shared with third parties.

Some SprintRun backend functions operate in the United States and others in the European Union. Google services can process information outside the European Economic Area (EEA), including in the United States. An EU service region does not establish that all authentication, support, advertising, analytics or other provider processing stays within the EEA.

The arrangements differ by service. The following links explain the providers' transfer safeguards; they do not mean that all providers act as our processors:

- **Firebase operational services:** Google's [Firebase service terms](https://firebase.google.com/terms) allocate services to different agreements. Cloud Firestore, Cloud Functions and App Check fall under the Cloud terms and [Cloud Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum); the published terms also place non-Starter Tier Firebase Authentication under the Cloud terms. Cloud Messaging falls under the [Firebase Data Processing and Security Terms](https://firebase.google.com/terms/data-processing-terms). Those arrangements provide for covered adequacy mechanisms, including the EU–US Data Privacy Framework (DPF) for covered certified US recipients, and applicable standard contractual clauses (SCCs) for restricted transfers where needed. Starter Tier or separately agreed service arrangements can have different coverage; a transfer mechanism applies only within its actual scope.
- **Analytics and advertising:** Google Analytics for Firebase is listed under Google's [Ads processor services](https://business.safety.google/adsservices/) and [Ads Data Processing Terms](https://business.safety.google/adsprocessorterms/). Ordinary AdMob advertising is listed under the separate [Ads controller terms](https://business.safety.google/adscontrollerterms/); specific processor features have different coverage. Google's [advertising and analytics transfer information](https://business.safety.google/adsdatatransfers/) describes DPF coverage and SCC arrangements. Other advertising partners require their own applicable safeguards.
- **Maps and Play:** Google lists Maps APIs and Google Play under its [controller services](https://business.safety.google/services/), subject to the [Controller-Controller Data Protection Terms](https://business.safety.google/controllerterms/). Google's [transfer frameworks](https://policies.google.com/privacy/frameworks) describe adequacy, DPF certification and SCCs. These services are separate from Firebase hosting.
- **Support email:** Namecheap Private Email falls within the covered services in its [Universal Terms of Service](https://www.namecheap.com/legal/universal/universal-tos/), which incorporate the [Controller-to-Processor Data Processing Addendum](https://www.namecheap.com/legal/universal/data-processing-addendum/). The DPA governs covered personal data processed on our behalf and addresses instructions, security, subprocessors and applicable SCC safeguards for restricted transfers. It permits processing in the United States; it does not establish this mailbox's storage country. We do not claim a specific storage country, a bespoke agreement or DPF certification for this mailbox.

Contact [contact@sprintrunapp.com](mailto:contact@sprintrunapp.com) for information about the safeguards applicable to your data and how to obtain a copy, subject to necessary redactions. We do not promise storage exclusively in your country or the EEA.

<a id="section-8"></a>

## 8. Retention and deletion limits

Ordinary account and fitness information is kept to provide the features you use and is covered by our account deletion process. We do not retain the deleted account's profile as an administrative statistics archive.

Limited private technical and purchase-ownership records may remain to prevent erased information from being restored, incorrect completion acknowledgements, unauthorized purchase reassignment, or misuse of existing name or referral-code reservations. These can contain account or operation identifiers, hashes, deletion state and necessary ownership or status metadata. They are pseudonymous, not necessarily anonymous. They remain only while the specific need is justified; necessity is reviewed at least every 12 months and after relevant system changes. This review interval is not an automatic deletion deadline.

Actual financial evidence is retained only where individually justified and for its applicable defined period. A documented legal hold may require limited additional retention and is reviewed at least every 30 days. There is no blanket accounting retention period applied to all Premium accounts.

**Whole-account deletion requests:** accessible request correspondence is normally deleted when the case is closed and no later than seven calendar days after closure, unless a specific justified exception applies. Minimal records of completed support cases become eligible for deletion seven days after the completion notification is recorded; expired cases become eligible seven days after expiry is processed. Routine cleanup removes eligible records; this is not a guarantee of deletion at an exact minute.

**Email-based public-results removal requests have a separate, manual schedule:**

- Removed public results have no additional retention period after effective removal. The periods below concern request handling, not retained copies of results.
- Completed request documentation and accessible correspondence are deleted manually after 30 full days from the completion notification. We send that notification in the same handling session, or within 24 hours after completion, and record the deletion deadline. The operator purges completed email-case documentation on the due day. This manual case-retention task is separate from the bounded execution and resumption of an in-app withdrawal.
- A verification code is valid for 48 hours from opening the case. Confirmation does not extend that deadline. An unconfirmed request, or a confirmed request whose execution did not start before expiry, is closed without removing results; its documentation and accessible correspondence are deleted 30 days after that original expiry, normally 32 days from opening. An expired code's stored verification hash can remain until that cleanup; this does not extend code validity.
- If no verification case was opened, accessible correspondence is deleted 30 days after closure. If essential information is requested but not received, we close the enquiry after 48 hours and count the 30 days from closure.
- An interrupted removal remains unfinished and is resumed with the safety protection intact. We escalate a detected problem within 24 hours and set a resolution deadline; we do not report completion or start the completed-case retention period prematurely.

**Minimal public-ranking security markers:** private account-related identifiers, operation identifiers and version or retired-participation markers prevent old submissions or operations from restoring deleted results. They are not a retained public profile or archive of removed scores. Unnecessary Sprint submission verification records are cleared before removal is completed. These markers remain only while a specific restoration or replay risk requires them. We review necessity at intervals of no more than 12 months and after relevant system changes. We remove or reduce them when old clients, pending operations and restore paths can no longer recreate the removed information without them, or equivalent protection replaces them. A 12-month review is not permission for indefinite retention or a promise to delete a still-needed protection on that date. These markers can remain personal data; they are not described as anonymous.

We limit routine Firestore backup retention to a maximum of 90 days. The limited security and legal retention described above does not create a general extension of that backup limit. This is not a promise that every independent provider-held backup, log or other copy is erased on the same schedule. Restoring data must preserve deletion safeguards and must not silently restore deleted accounts, withdrawn public results or request documentation beyond its applicable retention period.

**In-app withdrawal and decision records:** withdrawal verified through your signed-in account uses the existing result-removal safeguards, separately from the email-code process. A completed operational withdrawal case is assigned a cleanup deadline 30 days after completion. It does not require the email verification-code process or retain removed results for those 30 days. An unfinished in-app withdrawal can resume; this is not a promise of automatic deletion of completed case records at an exact minute. Necessary safeguards against repeated old operations remain under the limited security criteria above. Versioned decision evidence records the choice, notice and handling of withdrawal, not an unlimited archive of sports results. It is retained only while needed to demonstrate and honour the applicable decision or meet a justified legal or security need; necessity is reviewed at intervals of no more than 12 months and after relevant changes. The review interval is not permission for indefinite retention or a new fixed purge date.

**Historical gender:** selective removal follows the registration cutover and writer restrictions, without undue delay, and is complete only after verification. Compatibility or future personalization is not a reason to retain an unnecessary field. No new retention period is established by this transition. Version 112 removes identified gender keys from its saved session, registration-recovery archives and profile cache at startup. Existing sprint-history gender values are cleared when the local database opens, without deleting workouts or changing the database schema. Cleanup repeats after restoration; it does not depend on a once-only migration marker. An unreadable or unknown recovery record is preserved for review rather than erased along with ownership or purchase information. Older offline installations cannot be remotely cleaned and need an update or selective local removal. A previously cached cloud copy can remain on an offline device until refreshed; version 112 does not reuse that field. Routine Firestore backup retention remains at most 90 days. Restores must remove gender before returning data to the active service and preserve deletion safeguards; a backup is not permission to reintroduce the field. No indefinite compatibility retention is claimed.

**Local preferences:** Challenge Yourself reminder settings and last-reminder dates stay on the device. Disabling reminders does not delete cloud challenges. Signing out or changing accounts stops that account’s reminders but does not necessarily erase local preferences. A theme saved with a private challenge follows the retention and deletion of that challenge.

**Analytics retention:** the settings confirmed on December 14, 2026 are two months for event data and 14 months for user data. Reset on new activity is enabled for user data, so new activity can renew the retention period for a user identifier; it does not renew the retention of each old event. These controls do not determine retention of standard aggregated Analytics reports, Firestore records, your SprintRun account, or independent AdMob processing. Google's [Analytics retention information](https://support.google.com/analytics/answer/7667196) explains the scope and deletion cycle of these settings.

We have not confirmed a single retention or deletion period covering every Google, advertising, email-provider or other independent service system. Their processing is governed by the relevant service arrangements and policies. Deleting a SprintRun account is not a guarantee that every identifier or record held independently by those services is deleted. Legacy history stored only on a device, offline copies on other devices and copies retained by other people cannot be remotely erased by an email request.

<a id="section-9"></a>

## 9. Request deletion or contact us about your data

In the app, use **Settings → Delete Account** and complete the required ownership verification and explicit confirmation. You can also request deletion without installing SprintRun or signing in to a website by emailing [contact@sprintrunapp.com](mailto:contact@sprintrunapp.com?subject=SprintRun%20Account%20Deletion%20Request).

When your email reaches our support address, it constitutes a request for account deletion. Receiving the request does not automatically erase the account: carrying out deletion requires verification of account ownership, the necessary confirmation and appropriate authorization. Support handles this verification before an operator authorizes the deletion. If you have lost access to your account email, explain this to support. Do not send passwords, payment card details or Google Play purchase tokens.

See [How to Delete Your SprintRun Account](https://sprintrunapp.github.io/SprintRun-Android/delete-account.html) for the full instructions, scope and retention exceptions. You can use the same contact address for the rights described below.

<a id="section-10"></a>

## 10. Legal bases for processing

Where the General Data Protection Regulation (GDPR) applies, the legal basis depends on the purpose of the processing:

- **Providing the service you request — Article 6(1)(b):** processing that is objectively necessary to operate your account, deliver requested workout features, save and synchronise your records, or provide purchased access. This basis does not automatically cover every profile field, public disclosure, analytics or advertising operation merely because it appears in the app.
- **Meeting legal obligations — Article 6(1)(c):** responding to applicable data protection rights and other specific legal duties. This basis applies to the information needed for the particular obligation, not to blanket retention of all account or purchase data.
- **Protecting accounts and preventing abuse — Article 6(1)(f):** our legitimate interests, and those of users, in protecting accounts, preventing fraud, avoiding unauthorised reassignment of purchases and preventing deleted data from being restored. Processing must be necessary and proportionate, with your rights and interests taken into account. These interests also explain the limited security records described in section 8.
- **Consent — Article 6(1)(a), where applicable:** processing that requires consent must have a valid, separate consent basis. Reading this policy, granting an Android permission or using the app is not a statement that all required consents have been obtained. You can withdraw consent where processing relies on it, without affecting the lawfulness of processing before withdrawal.

These bases apply by purpose, rather than by the name of a supplier:

- **Accounts and private sports records:** Article 6(1)(b) covers necessary authentication, requested workout measurements, history, synchronization and requested progression features. It does not by itself establish necessity for every collected profile field. Applying a visual theme you choose and providing your requested local reminder settings support the relevant Challenge Yourself feature; they do not justify unrelated profiling, public disclosure, advertising or analytics. An Android notification permission controls delivery and is not consent for those separate purposes.
- **Purchases:** Article 6(1)(b) covers purchase verification, delivery and restoration of purchased access; Article 6(1)(f) covers necessary, proportionate anti-fraud and ownership safeguards. Article 6(1)(c) applies only to records required by an identified legal duty, not all purchase metadata indefinitely.
- **Firebase:** authentication, storage and functions supporting the requested service follow Article 6(1)(b); necessary security and abuse prevention follow Article 6(1)(f). Firebase Analytics is assessed separately from those operational services.
- **Location, maps and notifications:** Article 6(1)(b) covers location measurements and map display needed for the workout or map feature you request, and delivery of notifications you request. Necessary protection of these services against abuse follows Article 6(1)(f). Android permissions control access to device capabilities; they do not supply a GDPR basis for unrelated provider analytics or advertising.
- **Advertising and analytics:** Article 6(1)(a) covers consent-dependent analytics, personalization and device-identifier processing where consent is required; refusal and withdrawal stop the dependent requests in version 112. Agreeing to watch for a reward is not that consent, and personalization is not required merely to watch an otherwise eligible non-personalized ad. Google describes consent or its legitimate interests for specific basic-ad selection, measurement, research and product-improvement purposes; those provider purposes require the corresponding disclosed basis and must respect objections. A recorded TCF choice communicates that choice, not proof by itself that processing is lawful. SprintRun does not claim advertising is necessary to perform the user contract or infer a new legitimate-interest basis merely from SDK permission. Necessary, proportionate account and service security may rely on Article 6(1)(f), subject to necessity and balancing, without authorizing unrelated advertising. Device access independently requires consent unless a particular applicable exception is established; version 112 does not rely on a Limited Ads exception to bypass refusal. The consent and provider notices identify the applicable advertising recipients and choices.

- **Optional public competitions — Article 6(1)(b):** accepting, comparing and displaying a participant's pseudonym, result and position provides the recreational competition they request. Selected country supports country-based presentation and World country rankings. This basis does not automatically cover every profile field or indefinite publication. The participation acknowledgement records the choice to compete; it is not GDPR consent. Result-removal and objection procedures remain available as described in section 3.
- **Age eligibility — Article 6(1)(f):** declared age supports our legitimate interest in restricting public participation to age 16 and above and protecting younger users. This private check does not require public age disclosure and is not independent age verification.
- **Optional public exact age - Article 6(1)(a):** your separate, affirmative choice authorizes this disclosure for Sprint rankings. Refusal does not prevent participation in the same ranking, subject to the same Premium and sports requirements. You may withdraw it in Settings without losing your result or position. Withdrawal stops future age disclosure without changing the lawfulness of processing before withdrawal; we do not switch to another basis merely to continue the same disclosure. Server-held versioned evidence demonstrates the choice. This basis is not claimed retrospectively for old acknowledgements. The declared-age eligibility check is separate from permission to publish that age.
- **Gender:** version 112 and the updated service writers do not save new gender. The initial older registration path can still collect it until the registration cutover described in section 1. This is a transition issue being closed, not a new purpose or a legal basis supplied by this policy. No legal basis is claimed for unnecessary collection or for keeping this field for compatibility or planned features. The duty to minimize and erase data does not create an indefinite retention permission. Field removal follows writer restrictions and preserves the other records and rights described in this policy; it is not complete merely because the policy or version 112 is published.
- **Privacy requests and restoration protection:** Article 6(1)(c) applies where necessary to fulfil the applicable data-protection duty. Necessary identity verification and limited case handling support that purpose. Article 6(1)(f) supports proportionate safeguards against restoring deleted results or reusing an old operation. Keeping limited request-handling evidence briefly also serves the legitimate interest in resolving discrepancies; it is subject to the separate periods in section 8.

### Fitness information and Article 9

For the uses described here, four best sprint times and their distance/result metadata describe recreational sports performance, not a medical assessment. The True Strength snapshot restores programme level, steps, achievements and best-performance measures; it is not used to diagnose illness, estimate medical risk or build a medical history. On that factual basis, these cloud records have not been identified as health data merely because they measure sporting ability. Age, country and historical gender do not by themselves change that conclusion. No Article 9 exception is claimed simply because a result is public.

This assessment has limits. Device-only sprint history can be more detailed and potentially sensitive, even though it is not sent to SprintRun as a cloud workout diary. Repeated best results, progression snapshots and operation timestamps can also reveal changes over time. If records, their combination or their actual interpretation reveal a person's physical or mental health status, illness, injury or health risk, they are health data regardless of the app's recreational label. User-written names and support messages can themselves reveal medical information. Local storage does not make such information intrinsically non-sensitive, and public visibility does not remove its protection.

For processing that actually reveals health information, an Article 6 basis alone is insufficient: an applicable Article 9(2) condition must also be established for that specific use. The described sporting uses do not establish a general medical-data purpose or a blanket exception. We do not assume explicit health-data consent, a medical-treatment exception or that a user has manifestly made all such information public. Android permissions, UMP choices and the competition acknowledgement are not explicit health-data consent.

<a id="section-11"></a>

## 11. Your GDPR rights and complaints

Where the GDPR applies, you may request access to your personal data and a copy, correction of inaccurate or incomplete information, erasure, restriction of processing, and portability where its conditions are met.

You may object, on grounds relating to your situation, to processing based on legitimate interests. You may object to direct marketing at any time. Where we rely on consent, you may withdraw it. Rights relating to solely automated decisions with legal or similarly significant effects apply where the GDPR's conditions are met.

Send requests to [contact@sprintrunapp.com](mailto:contact@sprintrunapp.com). We may ask for information reasonably needed to verify your identity. We respond without undue delay, normally within one month; a permitted extension will be explained within that first month. Rights are subject to applicable conditions and exceptions, including justified retention described above.

You may complain to a data protection supervisory authority, particularly where you habitually live, work, or believe an infringement occurred. The [European Data Protection Board lists the authorities and their contact details](https://www.edpb.europa.eu/about-edpb/our-members_en).

<a id="section-12"></a>

## 12. Security and policy updates

SprintRun uses encrypted network connections for its Firebase and supported service communications, with account ownership checks and access controls in its account flows. Transport encryption is not a claim of end-to-end encryption or complete anonymity. No system can guarantee absolute security.

We may update this policy to reflect app or service changes. Updated versions will be posted at this same Privacy Policy address with an updated date.
