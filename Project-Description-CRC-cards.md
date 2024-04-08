
## User
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store Name | ScanQR |
| Store Email | Event |
| Store Details | HomePage |
| Store List of events created | CreateEventOrganizer |
| Store List of events joined and signed up | EventSignUpPage |
| Store User Location | AdminUserList |
|  | AdminUserProfile |
|  | EventDetails |

## Event
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Stores name of an event | DateTime |
| Stores event details | CreateEventOrganizer |
| Stores event date and time | ScanQR |
| Stores event poster | BrowseEvents |
| Creates and stores Attendee and Promotional QR Codes | QRcode |
| Maintains a list of attendees attending and signed up for an event | User |
|  | EventDetails |
|  | Organizer |
|  | Attendee |
|  | AdminEventList |
|  | AdminEventPage |

## QRCode
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Generates a unique QR code for attendee check-ins for a particular event on demand of Organizer | CreateEventOrganizer |
| Links QR code to the event description and event poster | Events |
| Stores UserID of the user who created QRCode | ScanQR |
| Stores EventID of event which created for | ShareQRFragment |
| Stores if promotional or attendee qr | QRImageFragment |

## Notification
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Provides important milestones updates to organizer | User |
| Lets organizer send a notification to the attendees | SendNotification |

## ScanQR
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Scans QR Code | QRCode |
| Returns if promotional or attendee qr | Attendee |
| Opens EventDetails Activity or adds a user to an event | CreateEventOrganizer |
