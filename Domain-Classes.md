# User:
## Attributes:
* id: int (primary key)
* username: str
* password: str (hashed)
* role: str (customer, technician, manager)
* email: str
## Methods:
* authenticate(username: str, password: str) -> User: Authenticates a user with the provided username and password.
* register(username: str, password: str, email: str, role: str) -> User: Registers a new user with the specified details.

# Ticket:
## Attributes:
* id: int (primary key)
* title: str
* description: str
* status: str (open, in progress, resolved)
* created: datetime
* updated: datetime
* closed: datetime (nullable)
* customer_id: int (foreign key to User)
* technician_id: int (foreign key to User)
## Methods:
* create_ticket(title: str, description: str, customer_id: int) -> Ticket: Creates a new ticket with the specified details.
* assign_technician(technician_id: int) -> None: Assigns a technician to the ticket.
* update_status(status: str) -> None: Updates the status of the ticket.

# Feedback:
## Attributes:
* id: int (primary key)
* rating: int
* comment: str
* ticket_id: int (foreign key to Ticket)
* customer_id: int (foreign key to User)
## Methods:
* create_feedback(rating: int, comment: str, ticket_id: int, customer_id: int) -> Feedback: Creates feedback for a ticket.