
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

## AdminActivity
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Allows admin to choose to view event or user list | AdminEventList |
|  | AdminUserList |

## AdminEventList
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays a list of events on firebase | AdminActivity |
|  | Event |

## AdminEventPage
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays event details | AdminEventList |
| Displays event poster | AdminEventUserListFragment |
| Allows admin to delete event poster | QRImageFragment |
| Allows admin to delete event | Event |
|  | User |


## AdminUserList
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays a list of users on firebase | AdminUserProfile |
|  | AdminActivity |

## AdminUserProfile
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays a user's details for an admin | AdminUserList |
| Allows admin to delete a user's profile picture | AdminUserEventFragment |
| Allows admin to delete a user | User |
|  | EventDetails |


## AdminPinFragment
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Checks if user enters correct pin and starts AdminActivity | RolePage |
|  | AdminActivity |

## AdminEventUserListFragment
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays the list of users who attended an event | AdminEventPage |
| Displays the list of users who signed up for an event | User |
|  | Event |

## AdminUserEventListFragment
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays the list of events a user has created | AdminUserProfile |
| Displays the list of events a user has joined | User |
| Displays the list of events a user has signed-up for | Event |

## Picture
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Stores functions to convert bitmap to string |  |
| Stores functions to convert string to bitmap |  |
| Stores functions to convert bitmap to byte array |  |
| Stores functions to convert byte array to bitmap |  |
| Stores functions to convert string to byte array |  |
| Stores functions to convert byte array to string |  |

## QRImageFragment
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays the Promotional or  Attendee QRCode for Admin | Event |
| Deletes the Promotional or Attendee QRCode | AdminEventPage |
|  | QRCode |

## RolePage
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Gives User Role Options | Activity |
| Starts Organizer Activity | Organizer |
| Starts Activity Activity | AdminPinFragment |
| Starts AdminPinFragment Fragment |  |

## SendAnnouncement
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Sends an announcement to attendees | EventDetails |
|  | EventSignUpPage |
|  | CheckAnnouncement |

## SendNotification
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Sends a push notification to attendees of an event | User |
|  | EventDetails |

## ShareQRFragment
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Shares the QR Code Image to other platforms | Event |
|  | QRCode |
|  | EventDetails |
|  | CreateEventOrganizer |

## MyFirebaseMessagingService
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Fetches the user token from firebase | SendNotification |
| Allows the organizer to send notifications to the attendees | User |

## MapsActivity
| Responsibilities | Collaborators |
| -------------    | ------------- |
| Displays a map | EventDetails |
| Displays a pointer to the attendee | User |


## BrowseEvents
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows attendee to broswe through events | Attendee |
| Allows them to click and sign up for an event | EventSignUpPage |
|  | Event |
|Only Displays those which user has not signed/checked into | User |
|Only displays events which are in future  | DateTime| 

## CheckAnnoucements
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays all the annoucements made by the organizer to attendees | EventSignUpPage |
| Displays a listview  | Attendee |
|  | Organizer |
|  | User |
|  | Event|

## CreateEventOrganizer
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Creates an event for a user | User |
| Generates QR codes for attendee, promotional   | QRCode |
| Generates a random event ID | Event |
| Uploads the event onto firebase |  |
| Allows uploading poster | ImageUploadFragment|
| Allows reusing a QR code| ScanQR|
| Allows setting maximum attendee||
| Allows setting a date and time for the event |DateTime|
| |Organizer|

## DateTime
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows formatting date and time | Event |
| Gets the current date and time | BrowseEvents |
|  | CreateEventOrganizer |
|  | Event|


## EditProfile
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows guest to create a profile for the first time | Attendee |
| Auto generates a profile picture if no profile picture is uploaded |  |
| Allows uploading/deleting profile picture | ImageUploadFragment |
| Allows users to change thier name/email/homepage information | User|



## EventDetails
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows organizer to see details of an event | Organizer |
| Displays list of attendees and signed up users | User |
| Allows sending notifications | Notifications |
| Allows sending annocements | SendAnnouncement|
| Can view Attendee QR and generate Promotional QR | QRCode|
| Organizer can see a map where users are checking in from|MapsActivty|
| Also shows milestones, realtime attendance ||
||AdminUserProfile|

## EventSignUpPage
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows users to see an event and sign up for them | BrowseEvents |
| Displays event poster | |
| Displays event time, event Details|DateTime|
| Also acts as EventPage for signedup/checkedin attendees | Attendees |
| Allows receiving annocements |CheckAnnouncement|

## HomePage
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Creates a profile for the user | User |
| Allows skipping signup for guest login | RolePage |
| Allows uploading profile picture | ImageUploadFragment |
| Allows enabling/disabling geolocation |  |

## ImageUploadFragment
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows users to upload profile picture | HomePage |
| Allows organizer to upload poster | Organizer |

## ListAdapter
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays a list with images |  |
| Used for displaying events on organizer dashboard | Organizer |
| Used for displaying users and events in admin dashboard| Notifications |
| Displays list of events in browse events|BrowseEvents|

## Notification
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Allows Organizer to send a notification to attendees | Organizer |
| Notifications are recieved by the attendees | Attendee |
| Creates a token for the user | MyFirebaseMessagingService|
||EventDetails|
||SendNotification|

## Organizer
| Responsibilities | Collaborators |
| ------------- | ------------- |
| Displays list of created events | Event |
| Allows creation of new events | CreateEventOrganizer |
| Can view more details of event by selecting | EventDetails|
||ListAdapter|



