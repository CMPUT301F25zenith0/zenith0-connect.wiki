## Event

| Responsibilities | Collaborators |
|-----------------|---------------|
| Maintain information about the event, ability to get and set the information | WaitingListManager, Entrant, Organizer, QRManager, DisplayActivity, QRCodeActivity |

## Entrant

| Responsibilities | Collaborators |
|-----------------|---------------|
| Maintain personal information, ability to join/unjoin waiting lists, update profile, receive notifications | Event, ProfileManager, NotificationManager, WaitingListManager |

## Organizer

| Responsibilities | Collaborators |
|-----------------|---------------|
| Create and manage events; set registration period and capacity; upload and update event posters; manage entrant lists (waiting, invited, cancelled); send notifications to entrants; perform lottery draw and replacements | Event, NotificationManager, WaitingListManager, QRManager |

## Administrator

| Responsibilities | Collaborators |
|-----------------|---------------|
| Manage and moderate events, users, and organizers; remove inappropriate content (events, posters, profiles); review logs of notifications and activities; revoke organizer privileges | Event, ProfileManager, NotificationManager |


## WaitingListManager

| Responsibilities | Collaborators |
|-----------------|---------------|
| Add or remove entrants from waiting lists; track waiting list counts per event; handle replacement draws when entrants decline; interface with lottery selection system | Event, Entrant, Organizer, NotificationManager |

## ProfileManager

| Responsibilities | Collaborators |
|-----------------|---------------|
| Handle onboarding and profile updates; store entrant and organizer personal info; delete profiles and related data when requested; interface with admin for account removals | Entrant, Organizer, Administrator |

## NotificationManager

| Responsibilities | Collaborators |
|-----------------|---------------|
| Send push/email notifications to entrants and organizers; handle opt-in/opt-out preferences; log notification history for admin review | Entrant, Organizer, Administrator |

## QRManager

| Responsibilities | Collaborators |
|-----------------|---------------|
| Generate and store QR codes for event promotion; enable deep linking to event detail pages via scan | Event, Organizer |

## LotterySystem

| Responsibilities | Collaborators |
|-----------------|---------------|
| Randomly select entrants from waiting lists; manage re-selection if users decline or fail to respond; apply event-specific lottery rules | WaitingListManager, NotificationManager, Event |
| Randomly select entrants from waiting lists; manage re-selection if users decline or fail to respond; apply event-specific lottery rules | WaitingListManager, NotificationManager, Event |


## GeoLocationService

| Responsibilities | Collaborators |
|-----------------|---------------|
| Track entrant geolocation during event sign-up | Entrant, Organizer, Event |
| Provide map-based view for organizers | Entrant, Organizer, Event |
| Allow organizers to enable/disable location tracking | Entrant, Organizer, Event |

## AuditLogger

| Responsibilities | Collaborators |
|-----------------|---------------|
| Record all system-level actions (notifications, deletions, etc.) | Administrator, NotificationManager, ProfileManager |
| Allow admins to view activity history | Administrator, NotificationManager, ProfileManager |