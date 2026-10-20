### Class: Profile

| Responsibilities | Collaborators |
| --- | --- |
| Store personal information (name, email, phone number) and preferences.  | Entrant |
| Stores profile image given by user into Images | Images |
| Manage authentication via unique device identification. | Campsite Owner |
| Allow the user to delete their account data.  | Administrator |

### Class: Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Search and filter campsites | Profile |
| Join and leave waiting lists | Campsite |
| Scan QR codes | Summary |
| Accept or decline lottery wins | Waiting list |
| View, manage, and cancel reservations | Lottery |
| Receive notifications | Reservation |
| Able to give campsites ratings | QR code manager |
| Receive messages | Notification |
|  | Rating |
|  | MessageManager |



### Class: Campsite Owner

| Responsibilities | Collaborators |
| --- | --- |
| Register, view and update campsite details | Profile |
| Create and manage lotteries | Campsite |
| View reservations and waitlists | Lottery |
| Reject reservations | Waiting list |
| Send messages | Reservation |
| Send notifications to waitlisted entrants | Notification |
| Hold sent notification history | MessageManager |
### Class: Administrator

| Responsibilities | Collaborators |
| --- | --- |
| Browse all users, campsites, and images | Profile |
| Remove profiles, campsites, owners, or images | Campsite |
| Review logs of notifications and messages | Images |
|  | Notification |
|  | Message |
|  | MessageManager |

### Class: QR Code

| Responsibilities | Collaborators |
| --- | --- |
| Represent the unique QR code that links to the required details | Campsite |
|  | QR Code Manager |



### Class: QR code manager

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for new campsite | QR Code |
| Parse the scanned QR code data and route the device to the correct campsite details screen | Campsite |

### Class: Summary

| Responsibilities | Collaborators |
| --- | --- |
| Store name, location, maximum occupancy and rating for any campsite | Campsite |


### Class: Campsite

| Responsibilities | Collaborators |
| --- | --- |
| Store core data, name, price rules, cancellation policy | Campsite owner |
| Maintains schedule of already booked and available dates | Geolocation |
| Calculates a rating based on entrant ratings | Images |
| Stores image or images uploaded by user into Images | Summary |
|  | QR code |
|  | Entrant |

### Class: Images

| Responsibilities | Collaborators |
| --- | --- |
| Store URLs and metadata for uploaded photos | Profile |
| Stores the location the photo is used | Campsite |
|  | Administrator |


### Class: Geolocation

| Responsibilities | Collaborators |
| --- | --- |
| Store coordinates | Campsite |
| Provide data to map interfaces | Entrant |



### Class: LotteryManager

| Responsibilities | Collaborators |
| --- | --- |
| Creates and manages campsite lotteries | Campsite |
| Automatically draws winners after registration closes | Lottery |
| Updates lottery information | |
| | Campsite Owner |
| | Waiting List |

### Class: Reservation

| Responsibilities | Collaborators |
| --- | --- |
| Stores reservation details (entrant, campsite, dates, status) | Entrant |
| Shows available reservation dates to lottery winners | Campsite |
| Creates and confirms reservations | Campsite Owner |
| Allows entrants to cancel reservations | Lottery |
| Allows campsite owners to reject reservations | Notification |
| Tracks active, past, and cancelled reservations | |
| Generates reservation and cancellation information for CSV downloads | |
| Records confirmation of campsite rules and policies | |

### Class: Notification

| Responsibilities | Collaborators |
| --- | --- |
| Sends lottery winner and loser notifications | Entrant |
| Sends reservation confirmation notifications | Profile |
| Sends reservation cancellation notifications | Campsite Owner |
| Sends notifications from campsite owners to entrants | Administrator |
| Stores notification history and logs | Lottery |
| Checks whether entrants have opted out of notifications | LotteryManager |
| | Reservation |
| | Waiting List |

### Class: Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Stores lottery results, the related campsite, the registration and booking periods, and waitlist capacity | LotteryManager |
| Identifies winning and losing entrants | Entrant |
| Provides winning and losing results to the Notification class | Notification |
| Allows winners to proceed to campsite reservations | Reservation |
| | Campsite |
| | WaitingList |

### Class: WaitingList

| Responsibilities | Collaborators |
| --- | --- |
| Holds a list of entrants who have shown interest in a particular campsite.  | Entrant |
| Enforces capacity of the list, refuses to add individuals if at capacity. | Campsite |
| Adds and removes users when they join/leave.  | Campsite Owner |
| Provides entrants from its list to be chosen for the lottery draw | Lottery Manager |

### Class: Message
| Responsibilities | Collaborators |
| --- | --- |
| Stores sender, recipient, timestamp and reservation it relates to | Campsite Owner |
| Stores message content | |
| | Entrant |

### Class: MessageManager
| Responsibilities | Collaborators |
| --- | --- |
| Sends messages between campsite owners and entrants | Campsite Owner |
| Stores logs of all messages from conversations | Entrant |
| | Message |

### Class: Rating
| Responsibilities | Collaborators |
| --- | --- |
| Stores reviewer (entrant), campsite the rating was for, and a numerical value representing the rating given | Campsite |
| | Entrant |


