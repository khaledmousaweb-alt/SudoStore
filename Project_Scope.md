# User

    Register / Login

    JWT Auth

    Role: User / Admin

# Product

    List products

    Product details

    Admin CRUD

# Cart

    Add / Remove

    Calculate total

# Order

    Place order

    Order history

------------------------------------------------

# Backend:
- Node.js
- Express
- MongoDB (Mongoose)
- JWT
- Multer
- express-validator

Frontend:
- Angular
- RxJS
- Angular Material (UI)


--------------------------------------------------------

# User 
    id
    name
    email
    password
    role

# Product 
    id
    name
    price
    stock
    images[]
    category


# Cart 
    UserId
    items[ProdcutId, quantity]


# Order
    userId
    items
    totalPrice
    status
    createdAt