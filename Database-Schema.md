### **`users`**
| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | pk, not null |
| email       | email     | unique, not null |
| userName    | varchar(50)    | unique, not null |
| hashedPassword    | varchar  | not null |
| createdAt    | timestamp  | not null |
| updatedAt    | timestamp  | not null |
