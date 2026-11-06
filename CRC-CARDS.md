# CODERS — Proposed Final Design CRC Cards

### Class: Profile
(interface)

| Responsibilities | Collaborators |
| --- | --- |
| Define shared personal information (name, email, phone number), ID, and role type | Entrant |
| | CampOwner |
| | Admin |

### Class: ProfileRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search through Firestore to find profiles by name, role type, or ID | Profile |
| Add new profiles to or update existing profiles in Firestore | |
| Delete profile records from Firestore | |

### Class: Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Represent a user with the entrant role, including ID and contact info | Profile |
| Keep track of entrant's bookings | Reservation |
| Keep track of the waitlists the entrant belongs to | Waitlist |
| Hold notifications associated with the entrant | Notification |

### Class: CampOwner

| Responsibilities | Collaborators |
| --- | --- |
| Represent a user with the campsite owner role, including ID and contact info | Profile |
| Keep track of campsite owner's lotteries | Lottery |
| Keep track of reservations associated with the campsite owner | Reservation |
| Keep track of campsite owner's campsites | Campsite |
| Hold notifications sent and received by the owner | Notification |

### Class: Admin

| Responsibilities | Collaborators |
| --- | --- |
| Represent a user with the admin role, including ID and contact info | Profile |
| Keep track of lotteries associated with the admin | Lottery |
| Keep track of reservations associated with the admin | Reservation |
| Keep track of campsites associated with the admin | Campsite |
| Keep track of waitlists associated with the admin | Waitlist |
| Hold notification and message logs | Notification |
| | Message |

### Class: Waitlist

| Responsibilities | Collaborators |
| --- | --- |
| Hold a list of entrants within a waitlist | Entrant |
| Store the campsite associated with the waitlist | Campsite |

### Class: Campsite

| Responsibilities | Collaborators |
| --- | --- |
| Store name, description, location, capacity, map location, tags, rating, QR code, and ID | |
| Store the campsite's owner | CampOwner |
| Store images associated with the campsite | Image |
| Store a list of waitlists, reservations, and notifications related to the campsite | Waitlist |
| | Reservation |
| | Notification |

### Class: CampsiteRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search and filter loaded campsites | Campsite |
| List all loaded campsites or those belonging to a given owner | CampOwner |
| Add, update, and delete campsite records in Firestore | |

### Class: Image

| Responsibilities | Collaborators |
| --- | --- |
| Store image URLs, descriptions, and IDs | Campsite |

### Class: ImageRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add and delete image records in Firestore | Image |
| Keep the local image collection synchronized with Firestore | |

### Class: Reservation

| Responsibilities | Collaborators |
| --- | --- |
| Store reservation details (campsite, date, guest count) | Campsite |
| Store the reservation status | ReservationStatus |

### Class: Notification

| Responsibilities | Collaborators |
| --- | --- |
| Store a notification's title, content, date, and ID | |

### Class: NotificationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Save notification records to Firestore | Notification |
| Keep the local notification collection synchronized with Firestore | |

### Class: Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Store the related campsite(s) | Campsite |
| Store the lottery date and status | CampOwnerLotteryStatus |

### Class: Message

| Responsibilities | Collaborators |
| --- | --- |
| Store the sender, message content, and date | Profile |
| Represent a message within a conversation | Conversation |

### Class: Conversation

| Responsibilities | Collaborators |
| --- | --- |
| Identify the owner and entrant participating in the conversation | CampOwner |
| | Entrant |
| Store the conversation ID and message history | Message |

### Class: ConversationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Save conversation records to Firestore | Conversation |
| Keep the local conversation collection synchronized with Firestore | |

---

## Planned Classes — Not Yet Represented in the UML

### Class: QRCodeManager

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for a new campsite | Campsite |
| Parse scanned QR code data and route the device to the correct campsite details screen | |

### Class: Summary

| Responsibilities | Collaborators |
| --- | --- |
| Store name, location, maximum occupancy, and rating for any campsite | Campsite |

### Class: Geolocation

| Responsibilities | Collaborators |
| --- | --- |
| Store coordinates | Campsite |
| Provide data to map interfaces | |

### Class: LotteryManager

| Responsibilities | Collaborators |
| --- | --- |
| Create and manage campsite lotteries | Campsite |
| Automatically draw winners after registration closes | Lottery |
| Update lottery information | Waitlist |
| | CampOwner |
