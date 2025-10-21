## Event Card


| Responsibilities | Collaborators |
| --- | --- |
| Maintain event details (name, description, time/place, capacity, poster ref, QR token, organizer) | Organizer, QRManager, ImageService |
| Manage registration period (open/close) | Organizer, WaitingListManager |
| Track capacity (remaining spots / full) | WaitingListManager |
| Enforce optional waitlist size limit | WaitingListManager |


---


## Entrant
| Responsibilities | Collaborators |
| --- | --- |
| Maintain personal information (profile data) | ProfileManager |
| Join/unjoin waiting lists | WaitingListManager, Event |
| Receive and respond to notifications (accept/decline invitations) | NotificationManager, Invitation |
| View event history (past registrations and outcomes) | ProfileManager |

---


## Organizer
| Responsibilities | Collaborators |
| --- | --- |
| Create and manage events | Event, QRManager |
| Set registration period and capacity | Event |
| Upload and update event posters | ImageService |
| Manage entrant lists (waiting, invited, cancelled) | WaitingListManager, Invitation |
| Trigger lottery draws and replacements (not perform directly) | LotterySystem |
| Send notifications to entrants | NotificationManager |
| Export final list of participants  | CSVExporter |

---
## Administrator
| Responsibilities | Collaborators |
| --- | --- |
| Add or remove entrants from waiting lists | Event, Entrant |
| Track waiting list counts per event | Event |
| Enforce event rules (registration open, waitlist limit) | Event |
| Provide entrants to the lottery system for selection | LotterySystem |

---
## WaitingListManager
| Responsibilities | Collaborators |
| --- | --- |
| Add or remove entrants from waiting lists | Event, Entrant |
| Track waiting list counts per event | Event |
| Enforce event rules (registration open, waitlist limit) | Event |
| Provide entrants to the lottery system for selection | LotterySystem |

---
## ProfileManager
| Responsibilities | Collaborators |
| --- | --- |
| Handle onboarding and profile updates | Entrant, Organizer, Administrator |
| Store entrant, organizer, and admin personal info | Entrant, Organizer, Administrator |
| Delete profiles and related data on request | Entrant, Administrator |
| Manage device-based identity (create/verify device ID) | DeviceIdAuth |
| Support admin-initiated account removals | Administrator |

---

## NotificationManager
| Responsibilities | Collaborators |
| --- | --- |
| Send notifications (win/lose, broadcasts) | Entrant, Organizer |
| Handle opt-in/opt-out preferences | Entrant |
| Notify groups (waiting, invited, cancelled) | Organizer, LotterySystem |
| Log notification history | AuditLogger |

---
## QRManager
| Responsibilities | Collaborators |
| --- | --- |
| Generate QR code and token for event | Event, Organizer |
| Resolve scanned QR to event details (deep link) | Event |

---
## LotterySystem
| Responsibilities | Collaborators |
| --- | --- |
| Randomly select entrants from waiting list | WaitingListManager |
| Create invitations for selected entrants | Invitation |
| Run replacement draws when declined/cancelled | Invitation |
| Provide lottery policy/criteria text | Event |
| Record draw results in logs | AuditLogger |

---

