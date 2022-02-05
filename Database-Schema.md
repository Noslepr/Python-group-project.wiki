![](https://github.com/Noslepr/Python-group-project/blob/main/database-schema.png)

# Tables

## Users
|                | Users      |          |
|----------------|------------|----------|
| id             | INT        | PK       |
| username       | STRING(50) | NOT NULL |
| email          | STRING(100)| NOT NULL |
| hashedPassword | STRING(255)| NOT NULL |
| createdAt      | timestamp  | NOT NULL |
| updatedAt      | timestamp  | NOT NULL |

## Projects
|                | Projects   |          |
|----------------|------------|----------|
| id             | INT        | PK       |
| userId         | INT        | NOT NULL |
| title          | STRING(100)| NOT NULL |
| titleImage     | text       | NOT NULL |
| overview       | text       | NOT NULL |
| category       | STRING(50) | NOT NULL |
| createdAt      | timestamp  | NOT NULL |
| updatedAt      | timestamp  | NOT NULL |

Ref: Projects.userId > Users.id

## Instructions
|                |Instructions|          |
|----------------|------------|----------|
| id             | INT        | PK       |
| projectId      | INT        | NOT NULL |
| stepOrder      | INT        | NOT NULL |
| instructionText| TEXT       | NOT NULL |
| photoUrl       | TEXT       |          |
| videoUrl       | TEXT       |          |
| createdAt      | timestamp  | NOT NULL |
| updatedAt      | timestamp  | NOT NULL |

Ref: Instructions.projectId > Projects.id

## Supplies
|                |Supplies    |          |
|----------------|------------|----------|
| id             | INT        | PK       |
| projectId      | INT        | NOT NULL |
| supply         | STRING(150)| NOT NULL |
| amount         | INT        |          |
| createdAt      | timestamp  | NOT NULL |
| updatedAt      | timestamp  | NOT NULL |

Ref: Supplies.projectId > Project.id

## Comments
|                | Comments   |          |
|----------------|------------|----------|
| id             | INT        | PK       |
| userId         | INT        | NOT NULL |
| projectId      | INT        | NOT NULL |
| comment        | TEXT       | NOT NULL |
| createdAt      | timestamp  | NOT NULL |
| updatedAt      | timestamp  | NOT NULL |

Ref: Comments.projectId > Projects.id

Ref: Comments.userId > Users.id
