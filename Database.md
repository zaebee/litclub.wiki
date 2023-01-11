# Database

## Technologies to use

MongoDB

## Entities

### User

- id: int
- name: str
- email: str
- Books[]
- Role: ENUM

### Team

- id
- Name
- Admins: User[]
- Members: User[]
- Invites: User[]

### Author

- id: int
- FirstName: str
- LastName: str
- Bio?

### Comment

- id: int
- User: User
- Type: CommentType
- Content: str
- Visible: bool

### CommentType

- id: int
- type: str

### Book

- id: int
- Title: str
- Author: Author
- Cover?
- FileLink?
- Cites: Comment[]
- Takeovers: Comment[]
- Comments: Comment[]