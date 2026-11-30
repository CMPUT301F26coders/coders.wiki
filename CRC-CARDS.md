# Current Implementation CRC Cards

These CRC cards describe the model, repository, and supporting service classes in the Kotlin implementation. Each collaborator is listed only once per class, on its own row. Closely related extension functions are attributed to their receiver classes and identified explicitly. Enumerations are listed as collaborators where relevant, rather than given individual cards. Standalone utility functions, constant-only objects, and UI classes are excluded.

## Model, Repository, and Supporting Classes

### Class: Profile
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the user’s name, email, phone number, ID, and account type | UserRole |
| Determine the user’s permission level from their account type | Reservation |
| Store associated reservations and waitlists | Waitlist |
| Store associated campsites and lotteries | Campsite |
| Store received and sent notifications | Lottery |
| Store conversations associated with the user | Notification |
| Store administrative notification and message logs | Conversation |
|  | Message |

### Class: ProfileRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search loaded profiles by name and account role | Profile |
| Retrieve individual profiles or all profiles from Firestore | UserRole |
| Add, update, and delete profile records | Reservation |
| Decode Firestore documents into profiles | ReservationStatus |
| Keep the local profile collection synchronized with Firestore and provide real-time updates | Lottery |
| Create pending lottery reservation offers and corresponding notifications | Campsite |
| Validate a lottery winner’s campsite and date selection | Notification |
| Save lottery bookings and associated profile reservation information transactionally | LotteryClock |
| Release the local cache listener when closed |  |

### Class: Waitlist
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the entrant profiles associated with a waitlist | Profile |
| Store the associated campsite | Campsite |
| Store the waitlist, lottery, campsite, and entrant IDs |  |

### Class: Campsite
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite’s name, description, location, capacity, map location, tags, QR string, and ID | Profile |
| Store the campsite owner’s profile and ID | Image |
| Store associated images, waitlists, reservations, and notifications | Waitlist |
| Store the average rating, total rating score, and rating count | Reservation |
| Expose campsite rules and policies stored within the description through an extension function | Notification |

### Class: CampsiteRepo

| Responsibilities | Collaborators |
| --- | --- |
| Search and filter campsites by location, date availability, and guest capacity | Campsite |
| Retrieve individual campsites, all campsites, or campsites belonging to an owner | Profile |
| Add, update, and delete campsite records in Firestore | Image |
| Register a campsite and its optional image atomically | Reservation |
| Supply a QR deep-link string when adding a campsite if one is missing | ReservationStatus |
| Maintain campsite-owner relationship IDs |  |
| Maintain a synchronized local cache and provide real-time campsite and owner-specific updates |  |
| Release the local cache listener when closed |  |

### Class: Image
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store an image’s URL or encoded image data, description, and ID |  |
| Store the associated campsite ID and uploader profile ID |  |

### Class: ImageRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add, update, and delete image records in Firestore | Image |
| Retrieve individual images, all loaded images, or images associated with a campsite |  |
| Maintain a synchronized local image cache |  |
| Provide real-time updates for all images or campsite-specific images |  |
| Release the local cache listener when closed |  |

### Class: Reservation
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite, owner, and entrant profiles associated with a reservation | Campsite |
| Store reservation dates, guest count, and status | Profile |
| Store reservation, campsite, owner, entrant, and lottery IDs | ReservationStatus |
| Store check-in and checkout dates |  |
| Store campsite rules acknowledgement and its timestamp |  |
| Calculate occupied nights through an extension function |  |
| Validate confirmation eligibility and construct a confirmed reservation through extension functions |  |

### Class: Notification
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store a notification’s title, content, date, and ID |  |
| Store sender and recipient profile IDs |  |
| Store the notification send-group ID |  |

### Class: NotificationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add, update, and delete notification records in Firestore | Notification |
| Retrieve all loaded notifications or notifications for a particular recipient |  |
| Provide real-time updates for received and sent notifications |  |
| Provide real-time updates for all notifications for administrative review |  |
| Maintain a synchronized local notification cache |  |
| Release the local cache listener when closed |  |

### Class: Lottery
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store associated campsites and campsite IDs | Campsite |
| Store the lottery ID, legacy display date, owner ID, and status | CampOwnerLotteryStatus |
| Store registration, availability, and booking periods, including dates, times, and time zone identifier | LotteryClock |
| Store winner count, waitlist capacity, entrant IDs, and joining dates | EntrantWaitlistStatus |
| Store selected winner IDs and whether the draw is complete | Reservation |
| Store invited and participating owner IDs and whether other owners may participate | ReservationStatus |
| Determine registration and booking availability through extension functions | CampsiteDateStatus |
| Validate waitlist joining and leaving and determine entrant waitlist status through extension functions |  |
| Calculate campsite date availability and validate winner booking selections through extension functions |  |
| Construct pending winner reservations through an extension function |  |

### Class: Message
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store message content and date | Profile |
| Store the sender’s ID, type, name, email, and phone number |  |
| Construct a message from a sender profile |  |
| Reconstruct the sender profile from stored sender information |  |

### Class: Conversation
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite owner and entrant participating in the conversation | Profile |
| Store the associated campsite | Campsite |
| Store the conversation ID and message history | Message |
| Store owner, entrant, campsite, and participant IDs |  |

### Class: ConversationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add, update, and delete conversations in Firestore | Conversation |
| Append messages to existing conversations | Message |
| Retrieve individual conversations or all conversations | Reservation |
| Provide real-time updates for individual conversations, user conversations, and all conversations for administrative review | ReservationStatus |
| Maintain participant and campsite relationship IDs |  |
| Create conversations for distinct nonblank entrant IDs in eligible active or past reservations |  |
| Prevent duplicate conversation creation and preserve existing messages using stable IDs and Firestore transactions |  |

### Class: SignedInProfile

| Responsibilities | Collaborators |
| --- | --- |
| Retrieve the locally saved profile ID of the signed-in user | AuthManager |
| Load the corresponding profile from Firestore | ProfileRepo |
| Expose the loaded profile as observable Compose state | Profile |
| Initialize the session’s permission level and selected interface | UserSession |

### Class: AuthManager

| Responsibilities | Collaborators |
| --- | --- |
| Save the current user’s profile ID in local Preferences DataStore |  |
| Retrieve the locally saved profile ID |  |
| Remove the saved profile ID when clearing the session |  |
| Expose changes to the saved profile ID through a Flow |  |

### Class: UserSession
*(singleton)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the current interface and account permission level as observable Compose state | ViewMode |
| Allow switching between entrant and campsite owner interfaces | UserRole |
| Restrict the admin interface to administrators | Profile |
| Initialize the interface and role from the signed-in profile |  |
| Track the currently initialized user ID |  |
| Reset session information when clearing the session |  |

### Class: MessageSummary
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the campsite name and other participant’s name for a conversation preview |  |
| Store the latest message and its date |  |
| Store the conversation ID for navigation to the full conversation |  |

### Class: ReservationRepo

| Responsibilities | Collaborators |
| --- | --- |
| Add, update, and delete reservation records in Firestore | Reservation |
| Retrieve individual reservations or all reservations | ReservationStatus |
| Update reservation status and optionally save an associated notification atomically | Notification |
| Provide real-time updates for all reservations or reservations associated with an entrant, owner, or campsite | ConversationRepo |
| Maintain reservation relationship IDs |  |
| Generate notifications when reservations are created |  |
| Validate reservation confirmation and campsite rules acknowledgement |  |
| Atomically save confirmation status and rules acknowledgement |  |
| Initiate conversation creation when eligible reservations are added or confirmed |  |

### Class: LotteryRepo

| Responsibilities | Collaborators |
| --- | --- |
| Validate lottery settings | Lottery |
| Add, update, retrieve, and delete lottery records in Firestore | CampOwnerLotteryStatus |
| Provide real-time updates for all lotteries or lotteries associated with owners, entrants, or campsites | LotteryClock |
| Allow additional owners to join eligible lotteries with their own campsites | Notification |
| Validate campsite ownership when owners join lotteries |  |
| Manage entrant waitlist joining and leaving transactionally |  |
| Enforce registration periods, waitlist capacity, and eligibility for joining or leaving |  |
| Randomly select winners when the lottery owner initiates an eligible draw after registration closes |  |
| Prevent repeated draws and save results with entrant notifications atomically |  |
| Send grouped notifications to lottery waitlist participants |  |
| Maintain lottery relationship IDs |  |

### Class: ReservationRating
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the reservation, entrant, and campsite IDs associated with a rating |  |
| Store the numerical rating score |  |

### Class: ReservationRatingRepo

| Responsibilities | Collaborators |
| --- | --- |
| Validate ratings between 1 and 5 | ReservationRating |
| Verify that the entrant belongs to a past reservation | Reservation |
| Prevent duplicate ratings for the same reservation | ReservationStatus |
| Save ratings in Firestore | Campsite |
| Retrieve ratings by campsite or reservation |  |
| Delete ratings |  |
| Atomically update campsite rating totals, counts, and averages when ratings are submitted or deleted |  |

### Class: ReservationReview
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the reservation, entrant, and campsite IDs associated with a review |  |
| Store written review content |  |

### Class: ReservationReviewRepo

| Responsibilities | Collaborators |
| --- | --- |
| Validate nonblank review content | ReservationReview |
| Verify that the entrant belongs to a past reservation | Reservation |
| Prevent duplicate reviews for the same reservation | ReservationStatus |
| Save reviews in Firestore |  |
| Retrieve reviews by campsite or reservation |  |
| Delete reviews |  |

### Class: ProfileImageRepo

| Responsibilities | Collaborators |
| --- | --- |
| Generate stable profile image IDs | Image |
| Identify and construct profile image records |  |
| Add or replace profile images in Firestore |  |
| Remove profile images |  |
| Retrieve profile images |  |
| Provide real-time profile image updates |  |

### Class: CampsiteListingImageRepo

| Responsibilities | Collaborators |
| --- | --- |
| Generate stable campsite listing image IDs | Image |
| Construct campsite listing image records |  |
| Add or replace campsite listing images in Firestore |  |
| Provide real-time campsite listing image updates |  |

### Class: LotteryClock
*(singleton)*

| Responsibilities | Collaborators |
| --- | --- |
| Retrieve and synchronize with a network-based time sample |  |
| Track elapsed time using the Android monotonic clock |  |
| Provide estimated synchronized time in the configured lottery time zone independently of the adjustable device wall clock |  |
| Indicate when synchronized time is unavailable |  |

### Class: DateSelection
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store selected check-in and checkout dates |  |
| Calculate the number of selected nights |  |
| Determine whether a date is covered by the selection |  |
| Update the selected date range in response to calendar taps and selectable nights through an extension function |  |

### Class: CampsiteRegistrationAccess
*(sealed interface)*

| Responsibilities | Collaborators |
| --- | --- |
| Represent the loading, allowed, or rejected state of campsite registration access | Profile |
| Carry the associated profile when registration is allowed |  |
| Indicate whether a saved account exists when access is rejected |  |

### Class: CampsiteTagResult
*(sealed interface)*

| Responsibilities | Collaborators |
| --- | --- |
| Represent the outcome of adding a campsite tag |  |
| Carry the updated ordered tag list after successful addition |  |
| Represent rejection due to blank, excessively long, or duplicate tags, or the maximum tag limit |  |

## Administrative Deletion Classes

### Class: Deletion
*(data class)*

| Responsibilities | Collaborators |
| --- | --- |
| Store the deleted object ID and its Firestore collection name |  |
| Store the reason for deletion |  |
| Store the administrator ID and original creator ID |  |
| Store the deletion timestamp supplied by Firestore using @ServerTimestamp |  |

### Class: DeletionRepo

| Responsibilities | Collaborators |
| --- | --- |
| Save administrative deletion records in Firestore | Deletion |
| Report successful or failed deletion-log writes through a completion callback |  |
