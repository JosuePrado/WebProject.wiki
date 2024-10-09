# Event Driven Architecture
## 1. Project OverView
Real-time messaging project, where users will receive notifications every time they have a new message, they will be able to see the status of another user.
## 2. Documentation
- **[Trello](https://trello.com/b/Qcrr0Vcs/webproject)**: Will be used to manage tasks and track the progress of the project in an organized way.
- **[Diagram](Diagram)**: The general diagram of the project
- **[Figma](https://www.figma.com/design/1sOazKMHApRxgjSEekzp2l/WebProject?node-id=0-1&t=7ICx2qbxcZowcb5i-1)**: The prototype of the project view
## 3. Endpoints / Events

- **Auth**:
  - `POST /login`: Authenticates the user using their username. Returns an access token.
  - `POST /logout`: Logs out the user and expires the token.
- **Users**:
  - `GET /users`: Gets a list of all registered users in the chat.
  - `GET /users/{id}`: Obtains the profile information of a specific user.
- **Messages**:
  - `GET /messages`: Gets a list of recent messages.
  - `GET /messages/{id}`: Gets a specific message by ID.
  - `POST /messages`: Sends a new message. Requires message content and recipient.
  - `DELETE /messages/{id}`: Deletes a specific message (optional, if you want to implement the delete message functionality).
- **Notification**:
  - `GET /notifications`: Gets new message notifications for the authenticated user.
  - `POST /notifications/read`: Mark all notifications as read.