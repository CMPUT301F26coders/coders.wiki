### Class: Profile 
(interface)

| Responsibilities | Collaborators |
| --- | --- |
| Define the personal information (name, email, phone number), and id.  | Entrant |
| Support multiple roles (Admin, Entrant, CampOwner) | CampOwner |
|  | Admin|


### Class: ProfileRepo

| Responsibilities | Collaborators |
| --- | --- |
| Allow the user to delete their account data.  | Profile|
| Search through firebase to find profiles by name, role type or ID| |
| Add new profiles to or updates profiles on firebase | |
| Delete profile records from firestore | |



### Class: Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Represents a user with the entrant role, including ID and contact info | Profile |
| Keep track of entrant's bookings | Reservation |
| Keep track of the waitlists the entrant belongs to | Waitlist |
| Hold notifications associated with the entrant | Notification |


### Class: CampOwner

| Responsibilities | Collaborators |
| --- | --- |
| Represents a user with the campsite owner role, including ID and contact info | Profile |
| Keep track of campsite owner's lotteries | Lottery |
| Keep track of the reservations that have the camp owner as the owner | Reservation |
| Keep track of campsite owner's campsites | Campsite |
| Hold notifications sent and received by the owner| Notification |

### Class: Admin

| Responsibilities | Collaborators |
| --- | --- |
| Represents a user with the admin role, including ID and contact info | Profile |
| Keep track of admin's lotteries | Lottery |
| Keep track of the reservations that have the admin as the owner or entrant| Reservation |
| Keep track of admin's campsites | Campsite |
| Hold notifications associated with the entrant | Notification |

### Class: Waitlist

| Responsibilities | Collaborators |
| --- | --- |
| Hold a list of entrants within a waitlist | Entrant |
|  | Campsite |

### Class: Campsite

| Responsibilities | Collaborators |
| --- | --- |
| Store name, price, rules, cancellation policy, description, location, maximum occupancy, geolocation, and tags | CampOwner |
| Store a rating based on entrant ratings | Images |
| Store image or images uploaded by user into Images | Summary |
| Store a list of reservations and notifications related to campsite | Reservation |
|  | Geolocation |
|  | Notification |

### Class: CampsiteRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search and filter loaded campsites | Campsite |
| List all loaded campsites or those belonging to a given owner | Campsite |
| Add, update, and delete campsite records in Firestore | Campsite |


### Class: QRCodeManager

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for new campsite | QRCode |
| Parse the scanned QR code data and route the device to the correct campsite details screen | Campsite |

### Class: Summary

| Responsibilities | Collaborators |
| --- | --- |
| Store name, location, maximum occupancy and rating for any campsite | Campsite |


### Class: Image

| Responsibilities | Collaborators |
| --- | --- |
| Store URLs and metadata for uploaded photos | Profile |
| Store the location the photo is used | Campsite |
|  | Admin|

### Class: ImageRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add and delete image records in Firestore | Image |
| Keep the local image collection synchronized with Firestore | |

### Class: Geolocation

| Responsibilities | Collaborators |
| --- | --- |
| Store coordinates | Campsite |
| Provide data to map interfaces | Entrant |

### Class: LotteryManager

| Responsibilities | Collaborators |
| --- | --- |
| Create and manage campsite lotteries | Campsite |
| Automatically draw winners after registration closes | Lottery |
| Update lottery information | CampOwner |
| | WaitList |

### Class: Reservation

| Responsibilities | Collaborators |
| --- | --- |
| Store reservation details (entrant, campsite, dates, guest count) | ReservationStatus|
| Store the reservation status | Campsite |

### Class: Notification

| Responsibilities | Collaborators |
| --- | --- |
| Store a notification's title, content, date and ID | |

### Class: NotificationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Save notification records to Firestore | Notification |
| Keep the local notification collection synchronized with Firestore | |

### Class: Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Store the related campsite(s) | LotteryManager |
| Store the lottery date | CampOwnerLotteryStatus |


### Class: Message
| Responsibilities | Collaborators |
| --- | --- |
| Store sender, recipient, timestamp and reservation it relates to | CampsiteOwner |
| Store message content | Entrant |

### Class: Conversation

| Responsibilities | Collaborators |
| --- | --- |
| Identify the owner and entrant participating in the conversation | CampOwner |
| Store the conversation ID and message history | Message |
|  | Entrant |

### Class: ConversationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Save conversation records to Firestore | Conversation |
| Keep the local conversation collection synchronized with Firestore | Conversation |


