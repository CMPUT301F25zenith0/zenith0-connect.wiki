[⬅️ Back](architecture-main)

## Event

| Responsibilities | Collaborators |
| --- | --- |
| Persist event metadata (title, description, schedule, location lat/long, price, images, labels) and registration window. | CreateEvent, EventDetails, OrganizerActivity |
| Track capacity metrics, waiting-list metadata, draw settings (`draw_capacity`, `draw_completed`, `draw_date`, `selected_count`). | LotteryManager, ManageDrawActivity, WaitingListEntry |
| Store geolocation requirements & organizer-defined unresponsive hours for enforcement. | EventDetails, LocationHelper |
| Provide data for entrant maps and CSV exports. | EntrantMapActivity, CsvUtils |

---

## Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Maintain profile info, interests, profile image, remember-me flag, device masking, and active status. | ProfileActivity, UserActivityTracker |
| Join/leave waiting lists, including geo-verified joins. | EventDetails, LocationHelper |
| Receive notifications and manage opt-in/out preferences. | NotificationHelper, NotificationListenerService |
| View history (enrolled/selected/canceled status) via waiting list entries. | WaitingListEntry, ManageDrawActivity |

---

## Organizer

| Responsibilities | Collaborators |
| --- | --- |
| Create/edit events, upload posters, configure draw & geolocation rules. | CreateEvent, ImageService |
| View/manage events dashboard with filters, launch draw management, and view event details. | OrganizerActivity, ManageDrawActivity, EventDetails |
| Export enrolled entrants to CSV and open entrant map views. | CsvUtils, EntrantMapActivity |
| Communicate with entrants (bulk notifications, custom messages). | NotificationHelper, ManageDrawActivity |

---

## Administrator

| Responsibilities | Collaborators |
| --- | --- |
| Moderate events/users/images: disable accounts, delete associated events/waitlists, and notify affected entrants. | AdminProfileListActivity, NotificationHelper, ImageService |
| Review notification logs and user reports; resolve or remove content. | AdminNotificationLogActivity, AdminReportActivity, AuditLogger |
| Browse/search events, profiles, and images in consolidated admin lists. | AdminEventListActivity, AdminImageListActivity, AdminProfileListActivity |
| Revoke organizer privileges and enforce policy actions. | ProfileActivity, FirebaseFirestore |
| **Promote/demote users by updating profile role flags (e.g., `isAdmin`, `isOrganizer`) via ProfileManager.** | ProfileManager, FirebaseFirestore |

---

## WaitingListManager

| Responsibilities | Collaborators |
| --- | --- |
| Enforce join rules (registration open, organizer cannot join, waitlist capacity, geo radius). | EventDetails, LocationHelper, Event |
| Create/update waiting list docs, track entrant statuses (waiting, selected, enrolled, canceled). | WaitingListEntry, FirebaseFirestore |
| Provide real-time counts and feeds for organizers/draw UI. | ManageDrawActivity, EventDetails |
| Clean up entries when entrants leave or admins disable accounts. | AdminProfileListActivity, ProfileActivity |

---

## ProfileManager

| Responsibilities | Collaborators |
| --- | --- |
| Onboard and update entrant/organizer/admin profiles, interests, and profile images (Base64 conversion). | ProfileActivity, ImageService |
| Handle admin read-only views and device ID masking. | AdminProfileListActivity |
| Support full account deletion cascade (events, waiting lists, auth). | ProfileActivity, FirebaseAuth, FirebaseFirestore |
| Track remember-me/active flags for login flows. | LoginActivity, UserActivityTracker |
| **Manage role flags on profiles (e.g., `isAdmin`, `isOrganizer`) used to distinguish admins, organizers, and regular entrants at login and in authorization checks.** | FirebaseFirestore, LoginActivity |
| **Expose admin/organizer role information to UI flows (e.g., showing admin-only screens and organizer dashboards).** | OrganizerActivity, AdminProfileListActivity, MainActivity |

---

## NotificationManager

| Responsibilities | Collaborators |
| --- | --- |
| Send targeted/bulk notifications (chosen, not chosen, waiting, canceled, custom) respecting opt-out preferences. | NotificationHelper, ManageDrawActivity |
| Log every outbound notification for audit review. | AuditLogger, `notification_logs` collection |
| Deliver device notifications via foreground listener and mark them read. | NotificationListenerService, MainActivity |

---

## QRManager

| Responsibilities | Collaborators |
| --- | --- |
| Generate QR codes encoding event deep links. | QRGeneration, CreateEvent |
| Scan/validate QR codes and route entrants to event pages. | QRCodeScanner, EventDetails |

---

## LotterySystem

| Responsibilities | Collaborators |
| --- | --- |
| Perform automatic and replacement draws, ensuring deduped random selection up to draw capacity. | LotteryManager, WaitingListEntry, Event |
| Update entrant statuses, selected timestamps, and event draw metadata. | FirebaseFirestore, ManageDrawActivity |
| Notify selected & waiting entrants and handle unresponsive cancellations/replacements. | NotificationHelper, ManageDrawActivity |
| Schedule draws once registration closes or via manual trigger. | LotteryScheduler, OrganizerActivity |

---

## GeoLocationService

| Responsibilities | Collaborators |
| --- | --- |
| Resolve event coordinates (stored lat/long or geocode) and validate entrant proximity before joining. | EventDetails, LocationHelper |
| Capture entrant coordinates at join time for geofencing proof. | LocationHelper, WaitingListEntry |
| Visualize entrant distribution on organizer maps. | EntrantMapActivity, Google Maps API |

---

## AuditLogger

| Responsibilities | Collaborators |
| --- | --- |
| Persist notification records (title, body, recipient, timestamp) for admin inspection. | NotificationHelper, `notification_logs` |
| Provide chronological view for moderators. | AdminNotificationLogActivity |

---

## Invitation

| Responsibilities | Collaborators |
| --- | --- |
| Represent invitation lifecycle via waiting list status transitions (selected → enrolled/canceled). | WaitingListEntry, ManageDrawActivity |
| Allow entrants to accept/decline directly from notifications. | NotificationActionsHelper, NotificationHelper |
| Trigger replacement draws when declined/canceled. | LotteryManager, ManageDrawActivity |

---

## Enrollment

| Responsibilities | Collaborators |
| --- | --- |
| Track final enrolled participants via waiting list entries (status = "enrolled", timestamps). | WaitingListEntry, FirebaseFirestore |
| Supply data for organizer dashboards and CSV exports. | OrganizerActivity, CsvUtils |
| Allow organizers/admins to cancel enrollments when needed. | ManageDrawActivity, AdminProfileListActivity |

---

## CSVExporter

| Responsibilities | Collaborators |
| --- | --- |
| Gather enrolled entrants, enrich with user contact info, and format rows with event metadata. | OrganizerActivity, CsvUtils, WaitingListEntry |
| Write CSV files to public Downloads with safe filenames and user feedback. | OrganizerActivity, FileOutputStream |

---

## DeviceIdAuth

| Responsibilities | Collaborators |
| --- | --- |
| Display masked Android device IDs in profile views for transparency. | ProfileActivity, Settings.Secure |
| (Future) Basis for device-based identity / duplicate-join prevention (not yet enforced). | EventDetails, FirebaseFirestore |

---

## ImageService

| Responsibilities | Collaborators |
| --- | --- |
| Upload/update event posters & profile images (URL or Base64) for creation/editing flows. | CreateEvent, ProfileActivity |
| Provide previews and maintain image data across the app. | EventDetails, RecyclerView adapters |
| Allow admins to search, view, and remove event/profile images. | AdminImageListActivity, AdminImageAdapter |
