# 🏗️ Architecture & Data

This section describes the technical architecture of the Inkalab system, including deployment diagrams, system components, and the data model.

## 📊 1.1 Deployment Diagram

The deployment diagram shows how the physical components of the Inkalab system are distributed across different hardware and software nodes.

### Main Components

- **Web Client**: User's browser
- **Application Server**: Handles business logic
- **Database Server**: Stores user, book, and transaction data
- **AI Services**: APIs for intelligent recommendations

<img width="622" height="320" alt="image" src="https://github.com/user-attachments/assets/2ee5ea4f-c3a5-4037-a9b9-af7659242547" />

## 🧩 1.2 Component Diagram

The component diagram illustrates the internal structure of the system and the relationships between its main modules.

### ⚙️ System Components

#### Frontend
- **UI Component**: User interface
- **Authentication Manager**: Session handling
- **Search Module**: Book search functionality
- **Favorites Manager**: Personalized book list

#### Backend
- **REST API**: Service endpoints
- **Controllers**: Business logic
- **Services**: Specific operations (search, recommendations)
- **Models**: Data representation

#### Database
- **Users**: Account information
- **Books**: Complete catalog
- **Favorites**: User–book relationships
- **Transactions**: Purchase history

<img width="400" height="359" alt="image" src="https://github.com/user-attachments/assets/87e2fe02-2573-4356-ad7b-9b1bf243439f" />

## 🗃️ 1.3 Data Model

### 👤 User
```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);
```

### 📚 Book
```sql
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(100) NOT NULL,
    isbn VARCHAR(13) UNIQUE,
    description TEXT,
    price DECIMAL(10,2),
    cover_image_url VARCHAR(500),
    publication_year INTEGER,
    genre VARCHAR(50),
    stock INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 💖 Favorites
```sql
CREATE TABLE favorites (
    favorite_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id) ON DELETE CASCADE,
    book_id INTEGER REFERENCES books(book_id) ON DELETE CASCADE,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, book_id)
);
```

### 💳 Transactions
```sql
CREATE TABLE transactions (
    transaction_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id),
    book_id INTEGER REFERENCES books(book_id),
    quantity INTEGER DEFAULT 1,
    total_price DECIMAL(10,2),
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'completed'
);
```

<img width="753" height="618" alt="image" src="https://github.com/user-attachments/assets/1b8fad44-e067-48e1-9daa-65c9ee2d9070" />

---

# 🎨 Corporate Image

## 💡 What is Inkalab?

Inkalab is an online platform for buying and selling books that merges ink ("Ink") with laboratory ("Lab"), combining the classic art of reading with technological innovation.

## ✨ Slogan

> "Technology opens the door, books create the universe."

## 🚀 Main Features

- User registration and authentication
- Advanced book search
- Favorites system
- Complete book catalog
- AI-powered recommendations

<img width="127" height="171" alt="image" src="https://github.com/user-attachments/assets/eed1513b-df36-4ae0-8f89-f44a8fec6dce" /> <img width="816" height="300" alt="image" src="https://github.com/user-attachments/assets/6b80065e-29c6-491a-95a1-93616e803d12" />

---

# 📈 Analysis & Results

<img width="834" height="552" alt="image" src="https://github.com/user-attachments/assets/eeb23466-219e-40a9-ad07-c32af6f2eabe" /> <img width="789" height="694" alt="image" src="https://github.com/user-attachments/assets/31d5ec30-33b8-4579-b9b6-7bb6b686a90c" /> <img width="805" height="545" alt="image" src="https://github.com/user-attachments/assets/b6e804ea-4ba5-4a93-bffb-6d0d2ac9c139" />
