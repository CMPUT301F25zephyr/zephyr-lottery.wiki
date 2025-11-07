## Class: Event
**Responsibilities**:
* Store event details (name, description, time, location, registration window, optional poster image, capacity).
* Maintain a waiting list of interested entrants.
* Maintain a list of confirmed attendees.
* Generate and manage a unique promotional QR code linking to the event.
* Enforce optional geolocation requirement for joining.
* Perform lottery selection of entrants.
* Produce a final list of enrolled participants and export it to CSV.

**Collaborators**:
* UserProfile (organizer, entrants)
* EventManager
* LotteryManager
* NotificationManager
* QRCodeManager
* ImageManager
* CSVExporter
* LocationService

## Class: UserProfile
**Responsibilities**:
* Store personal information (name, email, phone).
* Track user's role (entrant, organizer, administrator).
* Update or delete user profile.
* Manage joining/leaving event waiting lists.
* Keep a history of events participated in.
* Manage notification preferences.

**Collaborators**:
* Event
* EventManager
* NotificationManager
* UserManager

Note: UserProfile remains the canonical user record. Role-specific behavior (Entrant / Organizer / Administrator) is handled by the role classes below which collaborate with UserProfile.

## Class: Entrant (User / Participant) 
**Responsibilities**:
* Register for the system (create account, provide personal details).
* Log in and authenticate identity (collaborate with UserManager).
* View available competitions/events.
* Submit entries where applicable (upload content, fill forms, provide required data).
* Edit or withdraw their submissions before deadlines.
* Track submission/registration status (pending, accepted, rejected, under review, enrolled).
* Receive notifications about results.
* Manage personal profile (update contact info, password, etc.).
* Comply with rules and guidelines set by organizers.
* Provide feedback or report issues to organizers/administrators.

**Collaborators**:
* UserProfile
* UserManager
* EventManager
* SubmissionManager
* NotificationManager
* Administrator

## Class: Organizer (Event Manager)
**Responsibilities**:
* Create and configure events (title, description, rules, deadlines).
* Publish events so entrants can view and participate.
* Manage submissions for their events: view entrant submissions, approve/reject/request modifications, track progress.
* Communicate with entrants (send updates, clarifications, or results).
* Monitor competition timeline (open, ongoing, closed).
* Generate reports on participation and outcomes.
* Ensure fairness and compliance with competition/event rules.
* Escalate technical or policy issues to administrators.

**Collaborators**:
* Event
* EventManager
* SubmissionManager
* NotificationManager
* Administrator

## Class: Submission (supports Organizer / Entrant workflows)
**Responsibilities**:
* Represent a submission/entry for an event (metadata, files, timestamps, status).
* Track submission lifecycle (created, edited, withdrawn, accepted, rejected).
* Store and provide access to submission content for reviewers/judges.

**Collaborators**:
* SubmissionManager
* Entrant
* Organizer
* ReviewManager
* DatabaseManager

## Class: SubmissionManager (orchestrates submission workflows)
**Responsibilities**:
* Accept and persist submissions for events.
* Provide submission listings and status tracking for entrants and organizers.
* Enforce submission rules and deadlines (validation).

**Collaborators**:
* Submission
* Entrant
* Organizer
* ReviewManager
* DatabaseManager
* NotificationManager

## Class: Administrator
**Responsibilities**:
* Perform high-level administration tasks.
* Remove or browse any user profiles.
* Remove or browse any events.
* Remove or browse any uploaded images.
* Remove organizers.
* Review logs of notifications sent by organizers.
* Manage user accounts (entrants and organizers): approve or deactivate accounts, reset credentials, resolve login issues.
* Oversee system security and data integrity.
* Enforce platform-wide policies and compliance (privacy, terms of service).
* Provide technical support for organizers and entrants; handle escalations (disputes, misconduct, inappropriate content).
* Monitor system performance and availability.
* Generate system-wide reports (usage statistics).
* Maintain audit logs for accountability.

**Collaborators**:
* EventManager
* UserManager
* DatabaseManager
* NotificationManager
* Entrant
* Organizer

## Class: EventManager
**Responsibilities**:
* Create events.
* Update events.
* Delete events.
* Coordinate lottery operations (trigger draws, replacements).
* Interface between the app and persistent storage.

**Collaborators**:
* Event
* UserProfile
* LotteryManager
* NotificationManager
* DatabaseManager

## Class: UserManager
**Responsibilities**:
* Create new user profiles.
* Update personal information in profiles.
* Delete profiles (user request or admin action).
* Handle user-specific settings (e.g., notification opt-out).
* Authenticate users and support credential reset flows (collaborates with Administrator responsibilities).

**Collaborators**:
* UserProfile
* DatabaseManager
* Administrator

## Class: LotteryManager
**Responsibilities**:
* Implement lottery-drawing algorithm.
* Randomly select entrants from an event's waiting list.
* Handle subsequent replacement draws.

**Collaborators**:
* Event
* UserProfile (entrants)
* EventManager
* NotificationManager

## Class: NotificationManager
**Responsibilities**:
* Send push notifications to users.
* Notify entrants of lottery results and submission results.
* Send bulk notifications to user categories.
* Respect user notification preferences (opt-out).
* Optionally log notification history.

**Collaborators**:
* UserProfile (recipients)
* Event (context)
* UserManager
* SubmissionManager

## Class: DatabaseManager
**Responsibilities**:
* Handle all Firebase interactions.
* Store and retrieve events.
* Store and retrieve user profiles.
* Store and retrieve images.
* Store and retrieve submissions, reviews, and real-time status updates.
* Ensure data is kept in sync.

**Collaborators**:
* EventManager
* UserManager
* ImageManager
* SubmissionManager
* ReviewManager

## Class: QRCodeManager
**Responsibilities**:
* Generate unique QR codes for events.
* Decode scanned QR codes with QRCodeScannerActivity
* Launch corresponding event details view.

**Collaborators**:
* Event
* EventManager
* QRCodeScannerActivity

## Class: ImageManager
**Responsibilities**:
* Handle uploading event poster images.
* Handle retrieving event poster images.
* Store images in Firebase storage.
* Maintain references in event data.

**Collaborators**:
* Event
* DatabaseManager

## Class: CSVExporter
**Responsibilities**:
* Export data to CSV.
* Generate a CSV file of entrants for an event's final enrollment list.

**Collaborators**:
* Event
* EventManager

## Class: LocationService
**Responsibilities**:
* Check user's geolocation when joining an event if required.

**Collaborators**:
* Event
* QRCodeManager (implied interaction with event joining process)

## Class: EventListActivity
**Responsibilities**:
* Display a scrollable list of available events.
* Provide options to filter events (delegates to FilterActivity / inline simple filters).
* Allow user to tap an event for details.
* Optionally show map or filter controls.

**Collaborators**:
* EventManager
* FilterActivity / FilterFragment
* FilterService
* UserProfile (for filters)
* EventDetailActivity

## Class: EventDetailActivity
**Responsibilities**:
* Show full details of a selected event.
* Allow entrant to join or leave waiting list.
* Allow scanning event's QR code to confirm identity.
* Allow user to sign up (confirm participation).
* Display counts of current entrants/attendees.
* Provide access to submission actions when an event accepts submissions.

**Collaborators**:
* Event
* UserProfile
* EventManager
* NotificationManager
* QRCodeManager
* LotteryManager
* SubmissionManager

## Class: CreateEventActivity
**Responsibilities**:
* Provide form for organizers to create a new event.
* Input all event fields.
* Upload or update poster image.
* Automatically generate and display event's QR code.

**Collaborators**:
* EventManager
* ImageManager
* QRCodeManager
* UserProfile (organizer)

## Class: ProfileActivity
**Responsibilities**:
* Display current user's profile information.
* Allow user to edit their info.
* Allow user to delete their profile.
* Provide toggle for notification preferences.

**Collaborators**:
* UserManager
* NotificationManager
* UserProfile

## Class: QRCodeScannerActivity
**Responsibilities**:
* Activate device camera to scan a QR code.
* Interpret scanned code.
* Send the correct event to QRCodeManager

**Collaborators**:
* QRCodeManager
* EventManager

## Class: MapActivity
**Responsibilities**:
* Show a map view of all entrants' locations for an event.
* Mark each waiting-list user's join location.
* Allow map-bounds or radius filtering (uses FilterActivity UI to set filters).

**Collaborators**:
* EventManager
* FilterActivity / FilterFragment
* FilterService
* UserProfile (entrants)

## Class: AdminActivity
**Responsibilities**:
* Provide administration dashboard.
* Allow admin to browse and remove events.
* Allow admin to browse and remove user profiles.
* Allow admin to browse and remove uploaded images.
* Allow admin to disable/remove organizers.
* Allow admin to review logs of notifications.
* Provide advanced search/filtering for moderation and reporting (uses FilterActivity).

**Collaborators**:
* EventManager
* UserManager
* DatabaseManager
* NotificationManager
* FilterActivity / FilterFragment
* FilterService

## Class: FilterActivity / FilterFragment
**Responsibilities**:
* Provide a reusable UI for building and editing event filter criteria (date range, time, capacity, keywords, price range).
* Let users apply filters directly to the listing.
* Save / load filter presets (user-specific).
* Provide "Apply" and “Reset" actions.
* Expose filter changes via callback/events to host activities (e.g., EventListActivity, MapActivity, AdminActivity).
* Validate filter inputs (date ranges, numeric limits).
* Persist last-used filters per user (optional) and restore them on next visit.

**Collaborators**:
* FilterService
* EventListActivity
* MapActivity
* AdminActivity
* UserProfile
* DatabaseManager / NetworkLayer
* LocationService
* UI components (date pickers, sliders, tag selectors, map widget)

## Class: FilterService
**Responsibilities**:
* Accept FilterCriteria and return paginated EventSummary results.
* Support server-side filtering (preferred for large datasets) or local filtering (for small offline caches).
* Combine filters efficiently: date range, text search, price range.
* Expose an API for preview (e.g., countMatches(criteria)), and for pagination (getPage(criteria, page, pageSize)).
* Cache recent filter results for responsiveness.

**Collaborators**:
* DatabaseManager / Search index (Elasticsearch / Firestore queries)
* EventManager
* LocationService
* UserManager
* CacheService (optional)
* AuditService (optional: record large exports / heavy queries)