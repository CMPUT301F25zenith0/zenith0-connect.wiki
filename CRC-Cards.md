# CRC Cards

---

<details>
<summary><strong>Event</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Maintain information about the event | WaitingListManager, Entrant, Organizer, QRManager, DisplayActivity, QRCodeActivity |
| Get and set event information | WaitingListManager, Entrant, Organizer, QRManager, DisplayActivity, QRCodeActivity |

</details>

---

<details>
<summary><strong>Entrant</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Maintain personal information | Event, ProfileManager, NotificationManager, WaitingListManager |
| Join/unjoin waiting lists | Event, ProfileManager, NotificationManager, WaitingListManager |
| Update profile | Event, ProfileManager, NotificationManager, WaitingListManager |
| Receive notifications | Event, ProfileManager, NotificationManager, WaitingListManager |

</details>

---

<details>
<summary><strong>Organizer</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Create and manage events | Event, NotificationManager, WaitingListManager, QRManager |
| Set registration period and capacity | Event, NotificationManager, WaitingListManager, QRManager |
| Upload and update event posters | Event, NotificationManager, WaitingListManager, QRManager |
| Manage entrant lists (waiting, invited, cancelled) | Event, NotificationManager, WaitingListManager, QRManager |
| Send notifications to entrants | Event, NotificationManager, WaitingListManager, QRManager |
| Perform lottery draw and replacements | Event, NotificationManager, WaitingListManager, QRManager |

</details>

---

<details>
<summary><strong>Administrator</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Manage and moderate events, users, and organizers | Event, ProfileManager, NotificationManager |
| Remove inappropriate content (events, posters, profiles) | Event, ProfileManager, NotificationManager |
| Review logs of notifications and activities | Event, ProfileManager, NotificationManager |
| Revoke organizer privileges | Event, ProfileManager, NotificationManager |

</details>

---

<details>
<summary><strong>WaitingListManager</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Add or remove entrants from waiting lists | Event, Entrant, Organizer, NotificationManager |
| Track waiting list counts per event | Event, Entrant, Organizer, NotificationManager |
| Handle replacement draws when entrants decline | Event, Entrant, Organizer, NotificationManager |
| Interface with lottery selection system | Event, Entrant, Organizer, NotificationManager |

</details>

---

<details>
<summary><strong>ProfileManager</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Handle onboarding and profile updates | Entrant, Organizer, Administrator |
| Store entrant and organizer personal info | Entrant, Organizer, Administrator |
| Delete profiles and related data when requested | Entrant, Organizer, Administrator |
| Interface with admin for account removals | Entrant, Organizer, Administrator |

</details>

---

<details>
<summary><strong>NotificationManager</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Send push/email notifications to entrants and organizers | Entrant, Organizer, Administrator |
| Handle opt-in/opt-out preferences | Entrant, Organizer, Administrator |
| Log notification history for admin review | Entrant, Organizer, Administrator |

</details>

---

<details>
<summary><strong>QRManager</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Generate and store QR codes for event promotion | Event, Organizer |
| Enable deep linking to event detail pages via scan | Event, Organizer |

</details>

---

<details>
<summary><strong>LotterySystem</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Randomly select entrants from waiting lists | WaitingListManager, NotificationManager, Event |
| Manage re-selection if users decline or fail to respond | WaitingListManager, NotificationManager, Event |
| Apply event-specific lottery rules | WaitingListManager, NotificationManager, Event |

</details>

---

<details>
<summary><strong>GeoLocationService</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Track entrant geolocation during event sign-up | Entrant, Organizer, Event |
| Provide map-based view for organizers | Entrant, Organizer, Event |
| Allow organizers to enable/disable location tracking | Entrant, Organizer, Event |

</details>

---

<details>
<summary><strong>AuditLogger</strong></summary>

| **Responsibilities** | **Collaborators** |
|------------------|---------------|
| Record all system-level actions (notifications, deletions, etc.) | Administrator, NotificationManager, ProfileManager |
| Allow admins to view activity history | Administrator, NotificationManager, ProfileManager |

</details>
