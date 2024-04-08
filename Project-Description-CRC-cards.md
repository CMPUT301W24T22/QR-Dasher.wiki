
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

## AttendeeProfile
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store Attendee Name | AttendeeView |
| Store Attendee Contact Information |  |
| Store Attendee Profile Name |  |
| Connected to firebase database |  |

## Event
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Lets an organizer create/manage an event| OrganizerEventsView |
| Lets an administrator browse/remove events| AdministratorView |
| Allows linking an event with QR code | QRcode |
| Maintains a list of attendees of an event| User |
| Connected to firebase database |  |

## QRCode
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Generates a unique QR code for attendee check-ins for a particular event on demand of Organizer| OrganizerEventsView |
| Links QR code to the event description and event poster | Events |
| Generates a QR code image that can be emailed/attached in documents ||
| Maintains all the existing QR codes on firebase database ||

## Notification
| Responsibilities | Collaborators |
| -------------    | ------------- |
|Provides important milestones updates to organizer| User |
|Lets organizer send a notification to the attendees| AttendeeView |


## Map
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display the Map of Attendees | User |
|  | OrganizerAttendeesView |


## HomeScreen
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Enter Profile Details | OrganizerAttendeesView |
| Select Role | OrganizerEventsView |
|  | AttendeeView |

## QRScanner
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Generate QR Code for Event | QRCode |
| Direct Attendee to Login/Profile | AttendeeView |
| Display Event Promotion | Promotional |


## OrganizerEventsView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays the List of Events | Events |
| Create new Events | Events |
| Upload an Event Poster | Events |
| Generate new Promotional QRCode | QRCode |
| Reuse QRCode | QRCode |

## OrganizerAttendeesView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays the List of Attendees | AttendeeProfiles |
| Check how many times an Attendee Checked in | QRCode |
| See Attendees on a map | Map |
| Send Push Notifications to Attendees | Notifications |


## AttendeeView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Update/Upload a Profile picture | AttendeeProfile |
| Remove Profile picture | AttendeeProfile |
| Update Information | AttendeeProfile |
| Recieve and View Notifications | AttendeeProfile |
| Check into Event | Notifications |
| View Event Details | Event |
|  | QRScanner |

## AdministratorView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Remove Events | Events |
|  | Organizer |
| Remove Profiles | AttendeeProfile |
| Remove Images | Events |
| Browse Events | Events |
| Browse Profiles | AttendeeProfiles |
| Browse Images | Events |

## Promotional
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Display Event Description and Poster | Events |


