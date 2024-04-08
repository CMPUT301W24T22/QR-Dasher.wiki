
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
