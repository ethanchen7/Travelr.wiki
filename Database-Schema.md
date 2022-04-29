### **`users`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userName    | varchar(4, 30)    | unique, not null |
| email       | varchar (3, 256)     | unique, not null |
| hashedPassword    | varchar  | not null |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |

### **`profile`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userId      | integer   | fk, references (user.id) |
| fullName    | varchar  | |
| profilePic    | varchar  | |
| location    | varchar  |  |
| favoriteDestination    | varchar  |  |
| occupation    | varchar  |  |
| bio    | varchar  |  |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |

### **`image`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userId      | integer   | fk, references (user.id) |
| imageUrl    | varchar  | not null |
| favoriteCount | integer | default 0, not null |
| tags | array | default [], not null |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |

### **`favorite`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userId      | integer   | fk, references (user.id) |
| imageId      | integer   | fk, references (image.id) |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |

### **`comment`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| userId      | integer   | fk, references (user.id) |
| imageId      | integer   | fk, references (image.id) |
| commenterId | integer | fk, references (user.id) |
| text | varchar | not null |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |

![travelrdb](https://user-images.githubusercontent.com/60331384/165999006-dbc60868-5503-48a3-b7cb-95b64cf298f3.png)

