
## User
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store Username |  |
| Store Password | Login Screen |
| Store User Role |  |
| Connected to firebase database |  |

## AttendeeProfile
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store Attendee Name |  |
| Store Attendee Contact Information |  |
| Store Attendee Profile Name |  |
| Connected to firebase database |  |

## Event
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Lets an organizer create/manage an event| OrganizerView |
| Lets an administrator browse/remove events| AdministratorView |
| Allows linking an event with QR code | QRcode |
| Maintains a list of attendees of an event| User |
| Connected to firebase database |  |

## QRCode
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Generates a unique QR code for attendee check-ins for a particular event on demand of Organizer| OrganizerView |
| Links QR code to the event description and event poster | Events |
| Generates a QR code image that can be emailed/attached in documents ||
| Maintains all the existing QR codes on firebase database ||

## Notification
| Responsibilities | Collaborators |
| -------------    | ------------- |
|Provides important milestones updates to organizer|Organizer|
|Lets organizer send a notification to the attendees|Attendee|


## Map
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Display the Map of Attendees | Attendees |
|  | OrganizerView |


## HomeScreen
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Select Role | LoginScreen |
|  | QRScanner |

## LoginScreen
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Login User Based on Role | User |
| Sign Up User Based on Role |  |
| Directs Attendees to QRScanner | QRScanner |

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
| Upload a Profile picture | AttendeeProfile |
| Remove Profile picture | AttendeeProfile |
| Update Information | AttendeeProfile |
| Recieve Notifications | AttendeeProfile |
|  | Notifications |
| View Event Details | Event |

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


