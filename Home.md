# LitClub

## Frontend

Angular + Material Design

### Pages
- Book Details
- My Team / Team Management
- User Profile / My Profile

## DB

MongoDB / Other NoSQL

### User

- id
- name
- email
- Books[]
- Role

### Team

- id
- Name
- Admins: User[]
- Members: User[]
- Invites: User[]

### Author

- id
- Name
- Bio?

### Comment

- id
- User: User
- Type: CommentType
- Content
- Visibility

### CommentType

- id
- type

### Book

- id
- Name
- Author: Author
- Cover?
- FileLink?
- Cites: Comment[]
- Takeovers: Comment[]
- Comments: Comment[]

## Backend

Gin + Gonic

### Services' Diagram

