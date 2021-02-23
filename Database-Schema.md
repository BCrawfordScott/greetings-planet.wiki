### Users

| column | type | constraints | | 
|---|---|---|---|
| email | string | Not Null | Unique
| hashedPassword | string | Not Null |
| username | string | Not Null | Unique |
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

### Greetings
| column | type | constraints | | 
|---|---|---|---|
| body | text | Not Null | |
| userId | INT | Not Null | foreignKey:users |
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

### Likes
| column | type | constraints | | 
|---|---|---|---|
| greetingId | INT | Not Null | foreignKey:greetings |
| userId | INT | Not Null | foreignKey:users |
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |