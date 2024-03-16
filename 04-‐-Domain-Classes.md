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