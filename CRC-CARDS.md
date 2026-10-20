### Class: Profile

| Responsibilities | Collaborators |
| --- | --- |
| Store personal information (name, email, phone number) and preferences.  | Entrant |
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
|  | Review |
|  | Message |



### Class: Campsite Owner

| Responsibilities | Collaborators |
| --- | --- |
| Register, view and update campsite details | Profile |
| Create and manage lotteries | Campsite |
| View reservations and waitlists | Lottery |
| Reject reservations | Waiting list |
| Send messages | Reservation |
|  | Images |
|  | Message |


### Class: Administrator

| Responsibilities | Collaborators |
| --- | --- |
| Browse all users, campsites, and images | Profile |
| Remove profiles, campsites, owners, or images | Campsite |
| Review logs of notifications and messages | Image |
|  | Notification |
|  | Message |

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
|  | Summary |
|  | QR code |
|  | Entrant |

### Class: Images

| Responsibilities | Collaborators |
| --- | --- |
| Store the URL for uploaded photos (store the image data) | Profile |
|  | Campsite |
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
| Stores the number of winners | Campsite Owner |
| Stores registration and booking periods | Waiting List |
| Automatically draws winners after registration closes | Lottery |
| Updates lottery information | |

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
| Stores messages sent between campsite owners and entrants | Reservation |
| | Waiting List |

### Class: Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Stores lottery results | LotteryManager |
| Identifies winning and losing entrants | Entrant |
| Provides winning and losing results to the Notification class | Notification |
| Allows winners to proceed to campsite reservations | Reservation |


