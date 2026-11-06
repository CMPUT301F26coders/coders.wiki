# CODERS — Current Implementation CRC Cards

These CRC cards describe the model and repository classes in the current Kotlin implementation. Each collaborator is listed only once per class, on its own row.

### Class: Profile
*(interface)*

| Responsibilities | Collaborators |
| --- | --- |
| Define shared personal information (name, email, phone number), ID, and role type | Entrant |
| | CampOwner |
| | Admin |

### Class: ProfileRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search loaded profiles by name and role type | Profile |
| Retrieve a profile from Firestore by ID | Entrant |
| Add new profiles to or update existing profiles in Firestore | CampOwner |
| Delete profile records from Firestore | Admin |
| Keep the local profile collection synchronized with Firestore | |
| Convert Firestore documents into the appropriate profile type | |

### Class: Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Represent a user with the entrant role, including ID and contact info | Profile |
| Store a list of the entrant's bookings | Reservation |
| Store a list of waitlists associated with the entrant | Waitlist |
| Store notifications associated with the entrant | Notification |

### Class: CampOwner

| Responsibilities | Collaborators |
| --- | --- |
| Represent a user with the campsite owner role, including ID and contact info | Profile |
| Store a list of lotteries associated with the owner | Lottery |
| Store a list of reservations associated with the owner | Reservation |
| Store a list of campsites associated with the owner | Campsite |
| Store notifications sent and received by the owner | Notification |

### Class: Admin

| Responsibilities | Collaborators |
| --- | --- |
| Represent a user with the admin role, including ID and contact info | Profile |
| Store a list of lotteries associated with the admin | Lottery |
| Store a list of reservations associated with the admin | Reservation |
| Store a list of campsites associated with the admin | Campsite |
| Store a list of waitlists associated with the admin | Waitlist |
| Store notification and message logs | Notification |
| | Message |

### Class: Waitlist

| Responsibilities | Collaborators |
| --- | --- |
| Store a list of entrants within a waitlist | Entrant |
| Store the campsite associated with the waitlist | Campsite |

### Class: Campsite

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite's name, description, location, capacity, map location, rating, tags, QR string, and ID | |
| Store the campsite's owner | CampOwner |
| Store images associated with the campsite | Image |
| Store lists of waitlists, reservations, and notifications associated with the campsite | Waitlist |
| | Reservation |
| | Notification |

### Class: CampsiteRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search and filter loaded campsites by location, date, and guest count | Campsite |
| Return all loaded campsites or those belonging to a given owner | CampOwner |
| Add new campsites to Firestore | |
| Update existing campsite records in Firestore | |
| Delete campsite records from Firestore | |
| Keep the local campsite collection synchronized with Firestore | |

### Class: Image

| Responsibilities | Collaborators |
| --- | --- |
| Store an image's URL, description, and ID | |

### Class: ImageRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add image records to Firestore | Image |
| Delete image records from Firestore | |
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
| Store the campsites associated with the lottery | Campsite |
| Store the lottery date | |
| Store the lottery status | CampOwnerLotteryStatus |

### Class: Message

| Responsibilities | Collaborators |
| --- | --- |
| Store the sender of a message | Profile |
| Store the message content and date | |

### Class: Conversation

| Responsibilities | Collaborators |
| --- | --- |
| Store the camp owner and entrant participating in the conversation | CampOwner |
| | Entrant |
| Store the conversation ID and message history | Message |

### Class: ConversationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Save conversation records to Firestore | Conversation |
| Keep the local conversation collection synchronized with Firestore | |

---

### Class: SignedInProfile

| Responsibilities | Collaborators |
| --- | --- |
| Retrieve the locally saved profile ID of the signed-in user | AuthManager |
| Load the corresponding profile from Firestore | ProfileRepo |
| Expose the loaded profile as observable Compose state | Profile |

### Class: AuthManager

| Responsibilities | Collaborators |
| --- | --- |
| Save the current user's profile ID in local Preferences DataStore | |
| Retrieve the locally saved profile ID | |
| Remove the saved profile ID when clearing the session | |
| Expose changes to the saved profile ID through a Flow | |

### Class: UserSession
(singleton)

| Responsibilities | Collaborators |
| --- | --- |
| Store the current session's owner-role flag as observable Compose state | |

### Class: MessageSummary
| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite name and other participant's name for a conversation preview | |
| Store the latest message and its date | |
| Store the conversation ID for navigation to the full conversation | |


## Future Classes — Not in the current UML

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
