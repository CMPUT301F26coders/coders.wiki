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



