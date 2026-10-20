### Class: Profile

| Responsibilities | Collaborators |
| --- | --- |
| Store personal information (name, email, phone number) and notification preferences.  | Entrant |
| Store profile image given by user into Images | Images |
| Manage authentication via unique device identification. | CampsiteOwner |
| Allow the user to delete their account data.  | Administrator |
| Support multiple roles (Admin, Entrant, CampsiteOwner) |  |

### Class: Entrant

| Responsibilities | Collaborators |
| --- | --- |
| Search and filter campsites | Profile |
| Join and leave waiting lists | Campsite |
| Scan QR codes | Summary |
| Accept or decline lottery wins | WaitingList |
| View, manage, and cancel reservations | Lottery |
| Receive notifications | Reservation |
| Able to give campsites ratings | QRCodeManager |
| Receive messages | Notification |
|  | Rating |
|  | MessageManager |



### Class: CampsiteOwner

| Responsibilities | Collaborators |
| --- | --- |
| Register, view and update campsite details | Profile |
| Create and manage lotteries | Campsite |
| View reservations and waitlists | Lottery |
| Reject reservations | WaitingList |
| Send messages | Reservation |
| Send notifications to waitlisted entrants | Notification |
| View sent notification history | MessageManager |
|  | LotteryManager |

### Class: Administrator

| Responsibilities | Collaborators |
| --- | --- |
| Browse all users, campsites, and images | Profile |
| Remove profiles, campsites, owners, or images | Campsite |
| Review logs of notifications and messages | Images |
|  | Notification |
|  | Message |
|  | MessageManager |

### Class: QRCode

| Responsibilities | Collaborators |
| --- | --- |
| Represent the unique QR code that links to the required details | Campsite |

### Class: QRCodeManager

| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code for new campsite | QRCode |
| Parse the scanned QR code data and route the device to the correct campsite details screen | Campsite |

### Class: Summary

| Responsibilities | Collaborators |
| --- | --- |
| Store name, location, maximum occupancy and rating for any campsite | Campsite |

### Class: Campsite

| Responsibilities | Collaborators |
| --- | --- |
| Store core data, name, price rules, cancellation policy, description, location, maximum occupancy and tags | CampsiteOwner |
| Maintain schedule of already booked and available dates | Geolocation |
| Calculate a rating based on entrant ratings | Images |
| Store image or images uploaded by user into Images | Summary |
|  | QRCode |
|  | Entrant |
|  | Rating |
|  | Reservation |

### Class: Images

| Responsibilities | Collaborators |
| --- | --- |
| Store URLs and metadata for uploaded photos | Profile |
| Store the location the photo is used | Campsite |
|  | Administrator |

### Class: Geolocation

| Responsibilities | Collaborators |
| --- | --- |
| Store coordinates | Campsite |
| Provide data to map interfaces | Entrant |

### Class: LotteryManager

| Responsibilities | Collaborators |
| --- | --- |
| Create and manages campsite lotteries | Campsite |
| Automatically draw winners after registration closes | Lottery |
| Update lottery information | CampsiteOwner |
| | WaitingList |

### Class: Reservation

| Responsibilities | Collaborators |
| --- | --- |
| Store reservation details (entrant, campsite, dates, status) | Entrant |
| Determines available reservation dates for campsite | Campsite |
| Create and confirms reservations | CampsiteOwner |
| Allow entrants to cancel reservations | Lottery |
| Allow campsite owners to reject reservations | Notification |
| Track active, past, and cancelled reservations | |
| Generate reservation and cancellation information for CSV downloads | |
| Record confirmation of campsite rules and policies | |

### Class: Notification

| Responsibilities | Collaborators |
| --- | --- |
| Send lottery winner and loser notifications | Entrant |
| Send reservation confirmation notifications | Profile |
| Send reservation cancellation notifications | CampsiteOwner |
| Send notifications from campsite owners to entrants | Administrator |
| Store notification history and logs | Lottery |
| Check whether entrants have opted out of notifications | LotteryManager |
| | Reservation |
| | WaitingList |

### Class: Lottery

| Responsibilities | Collaborators |
| --- | --- |
| Store lottery results, the related campsite(s), the registration and booking periods, and waitlist capacity | LotteryManager |
| Identify winning and losing entrants | Entrant |
| Provide winning and losing results to the Notification class | Notification |
| Allow winners to proceed to campsite reservations | Reservation |
| Store the number of winners | Campsite |
| | WaitingList |

### Class: WaitingList

| Responsibilities | Collaborators |
| --- | --- |
| Hold a list of entrants who have shown interest in a particular lottery.  | Entrant |
| Enforce capacity of the list, refuses to add individuals if at capacity. | Campsite |
| Add and removes users when they join/leave.  | CampsiteOwner |
| Provide entrants from its list to be chosen for the lottery draw | LotteryManager |
| Associated with a particular lottery | Lottery |

### Class: Message
| Responsibilities | Collaborators |
| --- | --- |
| Store sender, recipient, timestamp and reservation it relates to | CampsiteOwner |
| Store message content | Entrant |

### Class: MessageManager
| Responsibilities | Collaborators |
| --- | --- |
| Sends messages between campsite owners and entrants | CampsiteOwner |
| Store logs of all messages from conversations | Entrant |
| Retrieve conversation history and all message logs for admin review | Message |
| | Administrator |

### Class: Rating
| Responsibilities | Collaborators |
| --- | --- |
| Store reviewer (entrant), campsite the rating was for, and a numerical value representing the rating given | Campsite |
| | Entrant |


