# ───────────────  
# ACTIVITIES  
# ─────────────── 

## Class: AddEventActivity
**Responsibilities:**
* Display form to create a new event.
* Upload poster image.
* Validate inputs and submit data.
* Save event to Firestore.

**Collaborators:**
* Event
* EventRepository
* ImageManager (implicit via posterImage logic)
* QRCodeOrgActivity
* UserProfile

---

## Class: AdmDeleteProfileDiagActivity
**Responsibilities:**
* Show confirmation dialog when admin deletes a profile.
* Call ProfileArrayAdapter callback for deletion.

**Collaborators:**
* ProfileArrayAdapter
* UserProfile
* FirebaseFirestore

---

## Class: AdmEventDetailActivity
**Responsibilities:**
* Show full details of a selected event (admin view).
* Allow delete, inspect, cleanup actions.

**Collaborators:**
* Event
* EventRepository
* UserProfile

---

## Class: AdmEventDialogActivity
**Responsibilities:**
* Display dialog for event management actions.
* Support deletion and modification triggers.

**Collaborators:**
* Event
* AdmEventsActivity
* EventRepository

---

## Class: AdmEventsActivity
**Responsibilities:**
* Display all events to administrators.
* Allow view/delete/filter actions.

**Collaborators:**
* Event
* EventArrayAdapter
* EventRepository
* AdmEventDetailActivity

---

## Class: AdmProfilesActivity
**Responsibilities:**
* Display all user profiles for admin management.
* Allow delete/inspect/filter.

**Collaborators:**
* UserProfile
* ProfileArrayAdapter
* FirebaseFirestore
* AdmDeleteProfileDiagActivity

---

## Class: AdmProfilesFilterActivity
**Responsibilities:**
* Provide filtering UI for profiles.
* Return filtered results to AdmProfilesActivity.

**Collaborators:**
* UserProfile
* AdmProfilesActivity

---

## Class: DrawWinnersPopupActivity
**Responsibilities:**
* Display lottery winners in a popup.
* Show detailed list of selected winner emails.

**Collaborators:**
* OrgMyEventDetailsActivity
* Event
* UserProfile

---

## Class: EntEventDetailActivity
**Responsibilities:**
* Show entrant view of an event.
* Join/leave waiting list.
* Display participation details.
* Accept or decline invitation.

**Collaborators:**
* Event
* UserProfile
* EventRepository
* FCMTokenManager
* Participant
* WaitingListEntry

---

## Class: EntEventHistoryActivity
**Responsibilities:**
* Show list of past events the entrant interacted with.

**Collaborators:**
* Event
* EventArrayAdapter
* UserProfile

---

## Class: EntEventsActivity
**Responsibilities:**
* Display all available events to entrants.
* Allow search/filter, and navigation to event details.

**Collaborators:**
* EventRepository
* EventArrayAdapter
* UserProfile

---

## Class: EventInvitationActivity
**Responsibilities:**
* Display invitation popup.
* Allow accept/decline actions.

**Collaborators:**
* Event
* EventRepository
* UserProfile
* Participant

---

## Class: HomeAdmActivity
**Responsibilities:**
* Admin home screen.
* Navigate to admin functions.

**Collaborators:**
* AdmEventsActivity
* AdmProfilesActivity

---

## Class: HomeEntActivity
**Responsibilities:**
* Entrant home screen.
* Navigate to entrant functions and event lists.

**Collaborators:**
* EntEventsActivity
* UserProfileActivity

---

## Class: HomeOrgActivity
**Responsibilities:**
* Organizer home screen.
* Navigate to organizer functions.

**Collaborators:**
* OrgMyEventsActivity
* UserProfileActivity

---

## Class: LoginActivity
**Responsibilities:**
* Handle user sign-in.
* Verify credentials.
* Route to correct home screen depending on role.

**Collaborators:**
* FirebaseAuth
* UserProfile
* FirebaseFirestore

---

## Class: OrgEditEventActivity
**Responsibilities:**
* Allow organizers to edit poster images.
* Update poster image in Firestore.
* Display current event poster.

**Collaborators:**
* Event
* EventRepository
* ImageManager (implicit via base64 conversion)
* OrgMyEventDetailsActivity

---

## Class: OrgEntrantsMapActivity
**Responsibilities:**
* Display map of waiting-list entrants.
* Mark locations of entrants.
* Zoom camera to include all markers.

**Collaborators:**
* EventRepository
* WaitingListEntry
* Mapbox MapView

---

## Class: OrgMyEventDetailsActivity
**Responsibilities:**
* Display full details for organizer view.
* Manage lottery drawing.
* Generate QR code.
* View entrants.
* Edit event.
* Display poster image.

**Collaborators:**
* Event
* EventRepository
* UserProfile
* DrawWinnersPopupActivity
* QRCodeOrgActivity
* OrgEditEventActivity
* WaitingListEntry

---

## Class: OrgMyEventEntrantsActivity
**Responsibilities:**
* Display all entrants currently registered.
* Export entrant list to CSV.

**Collaborators:**
* Event
* UserProfile
* CSVExporter (manual code by your team)
* FirebaseFirestore

---

## Class: OrgMyEventsActivity
**Responsibilities:**
* Display all events created by organizer.
* Navigate to details or creation.

**Collaborators:**
* Event
* EventArrayAdapter
* AddEventActivity
* OrgMyEventDetailsActivity

---

## Class: QRCodeOrgActivity
**Responsibilities:**
* Generate QR code for event.
* Display QR code.
* Navigate back to organizer event details.

**Collaborators:**
* Event
* QRCodeManager
* OrgMyEventDetailsActivity

---

## Class: UserProfileActivity
**Responsibilities:**
* Display and allow update of user profile.
* Update phone/username/password.
* Delete account.
* Modify notification preferences.

**Collaborators:**
* UserProfile
* UserManager
* EventRepository
* NotificationManager

---

# ───────────────  
# MODELS  
# ───────────────  

## Class: Event
**Responsibilities:**
* Store all event details.
* Maintain lists: entrants, winners, waitlist, accepted, rejected.
* Provide weekday helpers.
* Manage sample size and posterImage.

**Collaborators:**
* UserProfile
* Participant
* WaitingListEntry
* EventRepository

---

## Class: Participant
**Responsibilities:**
* Store participant status and timestamps.
* Represent invitation and selection lifecycle.

**Collaborators:**
* Event
* EventRepository

---

## Class: WaitingListEntry
**Responsibilities:**
* Store entrant location + joined timestamp.
* Represent waiting-list items.

**Collaborators:**
* EventRepository
* OrgEntrantsMapActivity

---

## Class: UserProfile
**Responsibilities:**
* Store user info.
* Manage invitation codes.
* Store FCM token.

**Collaborators:**
* Participant
* EventRepository
* NotificationManager

---

# ───────────────  
# REPOSITORY / SERVICES / UTILS  
# ───────────────  

## Class: EventRepository
**Responsibilities:**
* Manage participant status.
* Accept/decline invitations.
* Invite next waiting-list entrant.
* Listen to participant status changes.
* Manage waiting-list locations.

**Collaborators:**
* Event
* Participant
* WaitingListEntry
* FirebaseFirestore

---

## Class: MyFirebaseMessagingService
**Responsibilities:**
* Handle receipt of push notifications.
* Manage notification channel.
* Save FCM token via FCMTokenManager.

**Collaborators:**
* FCMTokenManager
* UserProfile
* NotificationManager

---

## Class: FCMTokenManager
**Responsibilities:**
* Store and update FCM tokens in Firestore.
* Attach token to UserProfile.

**Collaborators:**
* UserProfile
* FirebaseFirestore

---

## Class: ValidationUtil
**Responsibilities:**
* Validate phone numbers.
* Sanitize input.
* Provide error messages.

**Collaborators:**
* UserProfileActivity
* AddEventActivity

---

# ───────────────  
# ADAPTERS  
# ───────────────  

## Class: EventArrayAdapter
**Responsibilities:**
* Convert Event objects into ListView rows.

**Collaborators:**
* Event

---

## Class: ProfileArrayAdapter
**Responsibilities:**
* Convert UserProfile objects into ListView rows.
* Handle delete button callback.

**Collaborators:**
* UserProfile
* AdmProfilesActivity

---

# ───────────────  
# END OF CRC CARDS  
# ───────────────
