# Abstract Classes

## User
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store Username |  |
| Store Password |  |
| Store User Role |  |

## AttendeeProfile
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Store Attendee Name |  |
| Store Attendee Contact Information |  |
| Store Attendee Profile Name |  |

## Event
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Lets an organizer create/manage an event| OrganizerView |
| Lets an administrator browse/remove events| AdministratorView |
| Allows linking an event with QR code | QRcode |
| Maintains a list of attendees of an event| Attendee |

## QRCode
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Generates a unique QR code for attendee check-ins for a particular event on demand of Organizer|Organizer|
| Links QR code to the event description and event poster |Attendee|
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

# App Pages

## Home Screen
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Select Role | Login Screen |
|  | QRScanner |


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


## OrganizerAttendeesView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays the List of Attendees | Attendees |
| Check how many times an Attendee Checked in | Attendees |
| See Attendees on a map | Map |
| Send Push Notifications to Attendees | Notifications |
| Generate new Promotional QRCode | QRCode |
| Reuse QRCode | QRCode |





## AttendeeView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Upload a Profile picture | Attendee |
| Remove Profile picture | Attendee |
| Update Information | Attendee |
| Recieve Notifications | Attendee |
|  | Notifications |
| View Event Details | Event |

## AdministratorView
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Remove Events | Events |
|  | Organizer |
| Remove Profiles | Attendee |
| Remove Images | Events |
| Browse Events | Events |
|  | Organizer |
| Browse Profiles | Attendee |
| Browse Images | Events |

## Promotional
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Display Event Description and Poster | Events |


