### Part 4 UML Diagrams


### UML Diagram for major UI screens
[![CMPUT 301 UML](https://github.com/user-attachments/assets/50997856-84cb-4cc0-b366-e39deb913e1f)](https://github.com/user-attachments/assets/50997856-84cb-4cc0-b366-e39deb913e1f)

### Design Patterns for UI screens

- **Observer Pattern:** Composable screens observe repository updates and maintain reactive state using Jetpack Compose. Changes to observed state trigger a recomposition of the affected user interface.

- **Repository Pattern:** Composable screens interact with repository classes rather than directly managing Firestore operations, separating presentation logic from data access.

### UML Diagram for data and repository classes
[![CMPUT 301 UML](https://github.com/user-attachments/assets/d644fd13-fcf7-48e5-9a46-4cacd0e89c75)](https://github.com/user-attachments/assets/d644fd13-fcf7-48e5-9a46-4cacd0e89c75)

### Design Patterns for data and repository classes

- **Repository Pattern:** Repository classes such as `ProfileRepo`, `CampsiteRepo`, `ReservationRepo`, and `ConversationRepo` encapsulate Firestore operations. This separates data persistence and retrieval from the presentation layer.

- **Singleton Pattern:** `UserSession`, `SignedInProfile`, and `LotteryClock` are implemented as Kotlin objects, providing a single shared instance for application-wide functionality.

- **Observer Pattern:** Repositories use Firestore snapshot listeners to observe changes to stored data. Registered callbacks are notified when data changes, allowing application state and user interfaces to update automatically.