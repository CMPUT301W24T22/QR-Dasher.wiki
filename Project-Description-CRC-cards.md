## Organizer
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Create a new event| Events|
| Generate a unique QR code based on the event (or reuse existing QR codes) and have the ability to email or update other documents with the QR code| ORCode|
|Create a new event and generate a unique promotion QR code that links to the event description and event poster in the app||
| Be able to view list of attendees and see how many times an attendee has checked into an event | Attendees|
| Send notifications to the attendees| Notification|
| Upload posters for visual information ||
| Track real-time attendance using list of attendees||
|See a map where users are checking in from |Map|
| Maintains a track of all Organizers on Firebase||

## Attendee
| Responsibilities | Collaborators |
| -------------    | ------------- |

## Administrator
| Responsibilities | Collaborators |
| -------------    | ------------- |

## Event
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Lets an organizer create/manage an event| Organizer|
| Lets an administrator browse/remove events| Administrator|
| Allows linking an event with QR code | QRcode|
| Maintains a list of attendees of an event| Attendee|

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
| -------------    | ------------- |