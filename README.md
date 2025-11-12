# Campus Cart - E-Commerce Desktop Application

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Why This Project Exists](#why-this-project-exists)
3. [Architecture & Design Patterns](#architecture--design-patterns)
4. [Technologies Used](#technologies-used)
5. [Database Design](#database-design)
6. [Key Features](#key-features)
7. [Project Structure](#project-structure)
8. [How It Works](#how-it-works)
9. [Setup Instructions](#setup-instructions)
10. [Common Interview Questions & Answers](#common-interview-questions--answers)

---

## 🎯 Project Overview

**Campus Cart** is a desktop-based e-commerce marketplace designed for university students to buy and sell items within their campus community. Built using **Java Swing** for the user interface and **MySQL** for data storage, it implements a **client-server architecture** to separate concerns and maintain clean code organization.

### What Makes This Project Special?

- **Real-world Architecture**: Implements proper client-server separation
- **Security**: Uses SHA-256 password hashing with salt
- **Modern UI**: Clean, professional interface with custom styling
- **Observer Pattern**: Efficient UI updates without reloading entire frames
- **PDF Reports**: Generate sales and inventory reports
- **Complete E-commerce Flow**: From browsing to checkout to order tracking

---

## 💡 Why This Project Exists

### The Problem
Students often need to buy or sell textbooks, electronics, and other items within their campus. Traditional marketplaces are too broad and don't cater specifically to the campus community's needs.

### The Solution
Campus Cart provides a trusted, campus-specific marketplace where students can:
- **Sell** items they no longer need
- **Buy** items at student-friendly prices
- **Track** their orders and inventory
- **Generate** reports for their selling activities

---

## 🏗️ Architecture & Design Patterns

### 1. Client-Server Architecture

```
┌─────────────────────┐          ┌─────────────────────┐
│   CLIENT (UI)       │          │   SERVER (Backend)  │
│                     │          │                     │
│  - HomeFrame        │  ────>   │  - Server.java      │
│  - LoginFrame       │  <────   │  - User.java        │
│  - CartFrame        │          │  - DatabaseConfig   │
│  - ProductBrowser   │          │  - ReportGenerator  │
│  etc.               │          │                     │
└─────────────────────┘          └─────────────────────┘
         │                                  │
         │                                  │
         └──────────────┬───────────────────┘
                        │
                   ┌────▼────┐
                   │  MySQL  │
                   │Database │
                   └─────────┘
```

#### Why Client-Server?

**Separation of Concerns**: 
- **Client** handles only UI/presentation logic
- **Server** handles all business logic and database operations
- If you want to change the database, you only modify `Server.java`
- If you want to redesign the UI, you don't touch database code

**Benefits**:
- ✅ **Maintainability**: Easier to find and fix bugs
- ✅ **Testability**: Can test business logic independently
- ✅ **Scalability**: Could later convert to actual network client-server
- ✅ **Security**: Database credentials stay in one place (Server)

### 2. Observer Pattern (Event-Driven Updates)

**Problem**: When a user adds an item to cart, how do we update the cart badge on the home page without reloading the entire frame?

**Solution**: Observer Pattern

```java
// 1. Define the interface
interface CounterUpdateListener {
    void onCartCountChanged();
    void onOrderCountChanged();
    void onStatsChanged();
}

// 2. Create a manager (Subject)
class CounterUpdateManager {
    private List<CounterUpdateListener> listeners;
    
    public void notifyCartCountChanged() {
        for (CounterUpdateListener listener : listeners) {
            listener.onCartCountChanged();
        }
    }
}

// 3. Frames implement the interface (Observers)
class HomeFrame implements CounterUpdateListener {
    @Override
    public void onCartCountChanged() {
        // Update cart badge
        updateNavBarCartBadge(getCartCount());
    }
}

// 4. When cart changes, notify all observers
Server.addToCart(userId, productId);
CounterUpdateManager.getInstance().notifyCartCountChanged();
```

**Why Observer Pattern?**
- ✅ **Decoupled**: Frames don't need references to each other
- ✅ **Efficient**: Only updates what changed, not entire frame
- ✅ **Extensible**: Easy to add new observers without modifying existing code

### 3. Data Transfer Objects (DTOs)

Instead of passing `ResultSet` or multiple parameters, we use DTOs:

```java
public static class ProductData {
    public final long productId;
    public final String title;
    public final double price;
    public final String imagePath;
    // ... more fields
}

// Clean method signature
List<ProductData> products = Server.getProducts(filters, sort, search, page, limit);
```

**Why DTOs?**
- ✅ **Type Safety**: Compile-time checking instead of runtime errors
- ✅ **Clear API**: Know exactly what data you're getting
- ✅ **No Database Leaks**: `ResultSet` can't be passed around incorrectly

### 4. Singleton Pattern

Used for `CounterUpdateManager` to ensure only one instance manages all observers:

```java
public static CounterUpdateManager getInstance() {
    if (instance == null) {
        instance = new CounterUpdateManager();
    }
    return instance;
}
```

---

## 🛠️ Technologies Used

### 1. Java 23
**Why?** 
- Mature, object-oriented language
- Rich standard library
- Strong type system prevents many bugs
- Excellent for learning enterprise patterns

### 2. Java Swing
**Why?**
- Built-in Java GUI framework (no external dependencies for UI)
- Cross-platform (Windows, Mac, Linux)
- Full control over UI components
- Good for desktop applications

**Key Components Used**:
- `JFrame`: Main window containers
- `JPanel`: Layout containers with different managers
- `BorderLayout`: Organizes components in 5 regions (North, South, East, West, Center)
- `GridLayout`: Fixed grid layout (used for product cards - 4 per row)
- `FlowLayout`: Components flow left to right
- `JTextField`, `JPasswordField`: User input
- `JButton`: Actions
- `JScrollPane`: Scrollable content areas

### 3. MySQL
**Why?**
- Industry-standard relational database
- ACID compliance (data integrity)
- Foreign keys ensure referential integrity
- Powerful query capabilities

### 4. JDBC (Java Database Connectivity)
**What?** The API that allows Java programs to interact with databases

**Key Concepts**:

```java
// 1. Get Connection
Connection conn = DriverManager.getConnection(url, user, password);

// 2. Prepare Statement (prevents SQL injection)
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM products WHERE category_id = ?"
);
ps.setLong(1, categoryId);  // Safe parameter binding

// 3. Execute Query
ResultSet rs = ps.executeQuery();

// 4. Process Results
while (rs.next()) {
    String title = rs.getString("title");
    double price = rs.getDouble("price");
}
```

**Why PreparedStatement?**
- ✅ **Security**: Prevents SQL injection attacks
- ✅ **Performance**: Database can cache query plan
- ✅ **Type Safety**: Automatic type conversion

### 5. Maven
**Why?**
- Dependency management (MySQL Connector, iText PDF)
- Standardized project structure
- Build automation
- Easy to share and reproduce builds

### 6. iText PDF
**Why?**
- Generate professional PDF reports
- Used for sales and inventory reports
- Industry-standard library

---

## 💾 Database Design

### Entity-Relationship Diagram (Simplified)

```
┌──────────┐       ┌────────────┐       ┌──────────┐
│  USERS   │──<──┬─│ USER_ROLES │       │CATEGORIES│
└──────────┘     │ └────────────┘       └──────────┘
     │           │                            │
     │           │      ┌──────────┐          │
     │           └─────>│ PRODUCTS │<─────────┘
     │                  └──────────┘
     │                       │
     │                       ├──>│PRODUCT_IMAGES│
     │                       │
     ├──────>┌────────┐      │
     │       │ CARTS  │      │
     │       └────────┘      │
     │            │          │
     │            ├──>┌────────────┐
     │            │   │CART_ITEMS  │<───┘
     │            │   └────────────┘
     │            │
     ├──────>┌────────┐
     │       │ ORDERS │
     │       └────────┘
     │            │
     │            ├──>┌────────────┐
     │            │   │ORDER_ITEMS │
     │            │   └────────────┘
     │            │
     │            └──>┌──────────┐
     │                │ PAYMENTS │
     │                └──────────┘
     │
     └──────>┌─────────┐
             │ REVIEWS │<───────PRODUCTS
             └─────────┘
```

### Database Tables Explained

#### 1. **users** - Who uses the system
```sql
- user_id: Unique identifier (Primary Key)
- email: Login credential (must be unique)
- password_hash: SHA-256 hashed password (NOT plain text!)
- full_name, university, phone: User information
- status: active or suspended
```

**Why hash passwords?**
- ✅ Security: Even if database is breached, attackers can't get passwords
- ✅ One-way: Can't reverse hash to get original password
- ✅ Salt: Random data added before hashing to prevent rainbow table attacks

#### 2. **user_roles** - What can users do
```sql
- role_id: Primary Key
- user_id: Links to users table (Foreign Key)
- role: buyer, vendor, or admin
```

**Why separate table?** 
- Users can have multiple roles (both buyer AND vendor)
- Easy to add/remove roles without modifying user record

#### 3. **categories** - Product categories
```sql
- category_id: Primary Key
- name: Electronics, Books, Clothing, etc.
```

#### 4. **products** - Items for sale
```sql
- product_id: Primary Key
- user_id: Who's selling (Foreign Key → users)
- category_id: What category (Foreign Key → categories)
- title, description, price: Product details
- item_condition: new or used
- is_active: Can be toggled on/off by seller
```

**Key Relationships**:
- `ON DELETE CASCADE`: If user is deleted, their products are deleted
- `ON DELETE SET NULL`: If category is deleted, products remain but category becomes NULL

#### 5. **product_images** - Product photos
```sql
- image_id: Primary Key
- product_id: Which product (Foreign Key → products)
- image_url: Path to image file
```

**Why separate table?** Products can have multiple images (though current implementation uses only one)

#### 6. **carts** - Shopping carts
```sql
- cart_id: Primary Key
- user_id: Who owns this cart (Foreign Key → users)
```

#### 7. **cart_items** - Items in cart
```sql
- cart_item_id: Primary Key
- cart_id: Which cart (Foreign Key → carts)
- product_id: Which product (Foreign Key → products)
- quantity: How many
```

**Why two tables?** One user has one cart, but cart has many items

#### 8. **orders** - Completed purchases
```sql
- order_id: Primary Key
- user_id: Who placed order (Foreign Key → users)
- status: pending, paid, shipped, completed, cancelled
- total_amount: Total price
- shipping_*: Delivery information
```

#### 9. **order_items** - What's in each order
```sql
- order_item_id: Primary Key
- order_id: Which order (Foreign Key → orders)
- product_id: Which product (can be NULL if product deleted later)
- quantity, unit_price: Snapshot of purchase
```

**Why store price?** Product price might change, but order history should remain accurate

#### 10. **payments** - Payment records
```sql
- payment_id: Primary Key
- order_id: Which order (Foreign Key → orders)
- amount, method: Payment details
- status: pending, successful, failed
```

#### 11. **reviews** - Product ratings
```sql
- review_id: Primary Key
- user_id, product_id: Who reviewed what
- rating: Numeric score
- review_text: Written feedback
- UNIQUE KEY: One user can only review a product once
```

---

## ✨ Key Features

### 1. User Authentication & Authorization
- Secure login with hashed passwords
- Role-based access (buyer, vendor, admin)
- Session management (current user state)

### 2. Product Management
- **Browse Products**: Search, filter, sort, paginate
- **Add Products**: Vendors can list items for sale
- **My Products**: Manage your listings (activate/deactivate/delete)
- **Product Cards**: Clean display with image, price, condition, seller

### 3. Shopping Cart
- Add items to cart
- Update quantities
- Remove items
- Real-time total calculation
- Cart badge updates across all frames (Observer Pattern)

### 4. Checkout Process
- Review cart items
- Enter shipping details
- Select payment method
- Place order
- Clear cart automatically after purchase

### 5. Order Management
- **My Orders**: View order history
- Order details: items, quantities, prices, status
- Shipping and payment information
- Date tracking

### 6. User Profile
- View profile information
- Edit profile (name, university, phone)
- Profile avatar display

### 7. Reports (Admin/Vendor)
- Generate PDF reports
- Sales reports
- Inventory reports
- Professional formatting with iText library

### 8. Search & Filters
- **Search**: By product name or description
- **Price Filters**: < 25k, 25-50k, 50-100k, > 100k
- **Condition Filters**: New or Used
- **Sort Options**: Relevance, Price (Low-High/High-Low), Newest First
- **Pagination**: 8 products per page, 4 per row

---

## 📁 Project Structure

```
CampusCartClientServer/
│
├── src/main/java/com/eugineay/cc/
│   ├── CampusCart.java              # Main entry point
│   │
│   ├── client/                      # UI Layer (Presentation)
│   │   ├── LoginFrame.java          # Login screen
│   │   ├── SignupFrame.java         # Registration screen
│   │   ├── HomeFrame.java           # Dashboard
│   │   ├── ProductBrowserFrame.java # Browse & search products
│   │   ├── ShoppingCartFrame.java   # Cart management
│   │   ├── CheckoutFrame.java       # Checkout process
│   │   ├── MyOrdersFrame.java       # Order history
│   │   ├── MyProductsFrame.java     # Manage listings
│   │   ├── AddProductFrame.java     # Add new product
│   │   ├── ProfileFrame.java        # View profile
│   │   ├── EditProfileFrame.java    # Edit profile
│   │   ├── ReportsFrame.java        # Generate reports
│   │   ├── CounterUpdateListener.java    # Observer interface
│   │   └── CounterUpdateManager.java     # Observer manager
│   │
│   ├── server/                      # Business Logic & Data Layer
│   │   ├── Server.java              # Central business logic & data access
│   │   ├── User.java                # User model & authentication
│   │   ├── DatabaseConfig.java      # Database connection
│   │   └── reports/
│   │       └── ReportGenerator.java # PDF generation
│   │
│   ├── assets/                      # Images & icons
│   │   ├── logo.png
│   │   ├── cart-icon.png
│   │   ├── search-icon.png
│   │   └── ...
│   │
│   └── DatabaseSetup.sql           # Database schema
│
├── uploads/
│   └── product-images/             # Uploaded product images
│
├── pom.xml                         # Maven configuration
└── README.md                       # This file
```

### Package Organization

#### **client/** - All UI Components
Every file in this package is a `JFrame` (window) that users interact with. These classes:
- Display information to users
- Capture user input
- Call `Server.java` methods to perform actions
- **NEVER** directly access the database

#### **server/** - All Backend Logic
This package contains the "brains" of the application:
- `Server.java`: All database queries and business logic
- `User.java`: User-related operations (login, registration, password hashing)
- `DatabaseConfig.java`: Database connection management
- `reports/`: PDF generation

#### **assets/** - UI Resources
Icons and images used in the interface

---

## ⚙️ How It Works

### Complete User Flow Example: Buying a Product

```
┌──────────────────────────────────────────────────────────┐
│ 1. USER LOGIN                                            │
└──────────────────────────────────────────────────────────┘
User enters email & password
    │
    ▼
LoginFrame calls Server.login(email, password)
    │
    ▼
Server.login() → User.login(email, password)
    │
    ├─> Get password hash from database
    ├─> Hash entered password with same salt
    ├─> Compare hashes
    └─> Return User object if match

┌──────────────────────────────────────────────────────────┐
│ 2. BROWSE PRODUCTS                                       │
└──────────────────────────────────────────────────────────┘
User clicks "Browse Products"
    │
    ▼
ProductBrowserFrame opens
    │
    ├─> Calls Server.getProducts(filters, sort, search, page, limit)
    │
    ├─> Server queries database with filters
    │
    └─> Returns List<ProductData>
    │
    ▼
ProductBrowserFrame displays products in 4x2 grid (GridLayout)

┌──────────────────────────────────────────────────────────┐
│ 3. SEARCH & FILTER                                       │
└──────────────────────────────────────────────────────────┘
User types "laptop" and clicks search
    │
    ▼
performSearch() method called
    │
    ├─> Gets search query from searchField
    ├─> Resets to page 1
    └─> Calls loadProducts()
    │
    ▼
loadProducts() → Server.getProducts(..., "laptop", ...)
    │
    └─> SQL: WHERE (title LIKE '%laptop%' OR description LIKE '%laptop%')

┌──────────────────────────────────────────────────────────┐
│ 4. ADD TO CART                                           │
└──────────────────────────────────────────────────────────┘
User clicks "Add to Cart" button
    │
    ▼
addToCart(productId, productTitle) method
    │
    ├─> Server.addToCart(userId, productId)
    │   │
    │   ├─> Get or create cart for user
    │   ├─> Check if product already in cart
    │   │   ├─> If yes: UPDATE quantity + 1
    │   │   └─> If no: INSERT new cart_item
    │   └─> Return true/false
    │
    ├─> Show success message
    │
    └─> CounterUpdateManager.getInstance().notifyCartCountChanged()
        │
        └─> All registered listeners update their cart badges
            (HomeFrame, ProductBrowserFrame, etc.)

┌──────────────────────────────────────────────────────────┐
│ 5. VIEW CART                                             │
└──────────────────────────────────────────────────────────┘
User clicks cart icon
    │
    ▼
ShoppingCartFrame opens
    │
    └─> loadCartItems()
        │
        └─> Server.getCartItems(userId)
            │
            ├─> SQL JOIN: carts, cart_items, products, product_images
            └─> Returns List<CartItemData>

┌──────────────────────────────────────────────────────────┐
│ 6. CHECKOUT                                              │
└──────────────────────────────────────────────────────────┘
User clicks "Proceed to Checkout"
    │
    ▼
CheckoutFrame opens
    │
    ├─> loadCartData() → Shows items & total
    └─> loadUserData() → Pre-fills user info
    │
    ▼
User enters shipping address & selects payment method
    │
    ▼
placeOrder() method
    │
    └─> Server.createOrder(userId, cartItems, shippingInfo, paymentMethod)
        │
        ├─> BEGIN TRANSACTION
        │
        ├─> INSERT into orders table
        │
        ├─> For each cart item:
        │   └─> INSERT into order_items table
        │
        ├─> INSERT into payments table
        │
        ├─> DELETE cart_items (clear cart)
        │
        ├─> COMMIT TRANSACTION
        │
        └─> Return orderId
        │
        ▼
    Notify observers: cart count → 0, order count + 1
    │
    └─> Show success message

┌──────────────────────────────────────────────────────────┐
│ 7. VIEW ORDERS                                           │
└──────────────────────────────────────────────────────────┘
User clicks "My Orders"
    │
    ▼
MyOrdersFrame opens
    │
    └─> Server.getUserOrders(userId)
        │
        └─> Returns List<OrderData> with all order details
```

### Key Architectural Decisions Explained

#### Why Server.java has so many methods?

```java
// Instead of this in UI:
try (Connection conn = DatabaseConfig.getConnection()) {
    PreparedStatement ps = conn.prepareStatement("SELECT ...");
    // Complex database logic in UI
}

// We do this:
List<ProductData> products = Server.getProducts(filters);
```

**Benefits**:
1. **Single Source of Truth**: All queries in one place
2. **Consistency**: Same query always returns same format
3. **Testing**: Can test Server methods independently
4. **Refactoring**: Change database? Just update Server.java
5. **Security**: UI never has database credentials

#### Why DTOs instead of passing multiple parameters?

```java
// BAD: Too many parameters
public ProductCard(long id, long sellerId, String title, 
                   String desc, double price, String cond, 
                   String seller, String cat, String img) { ... }

// GOOD: Single DTO object
public ProductCard(ProductData data) { ... }
```

#### Why Observer Pattern for counter updates?

**Before** (Bad approach):
```java
// ShoppingCartFrame needs to know about HomeFrame
private HomeFrame homeFrame;

removeItem() {
    // Delete from database
    homeFrame.refreshCartCount(); // Tight coupling!
}
```

**After** (Observer Pattern):
```java
removeItem() {
    // Delete from database
    CounterUpdateManager.getInstance().notifyCartCountChanged();
    // HomeFrame (and any other listener) updates automatically
}
```

**Benefits**:
- ✅ No tight coupling between frames
- ✅ Add new observers without modifying existing code
- ✅ Broadcast to multiple listeners at once

---

## 🚀 Setup Instructions

### Prerequisites
- **Java JDK 23** or higher
- **Maven** (for dependency management)
- **MySQL Server** (5.7 or higher)
- **IDE**: NetBeans, IntelliJ IDEA, or Eclipse

### Step 1: Clone/Download Project
```bash
git clone <your-repo-url>
cd CampusCartClientServer
```

### Step 2: Set Up Database

1. Start MySQL server

2. Run the database setup script:
```bash
mysql -u root -p < src/main/java/com/eugineay/cc/DatabaseSetup.sql
```

Or manually:
- Open MySQL Workbench
- Create new SQL tab
- Copy contents of `DatabaseSetup.sql`
- Execute the script

3. Update database credentials in `DatabaseConfig.java`:
```java
private static final String URL = "jdbc:mysql://localhost:3306/campuscart";
private static final String USER = "your_mysql_username";
private static final String PASSWORD = "your_mysql_password";
```

### Step 3: Build Project with Maven
```bash
mvn clean install
```

This will:
- Download MySQL Connector (8.2.0)
- Download iText PDF (5.5.13.3)
- Compile all Java files
- Create JAR file in `target/` directory

### Step 4: Run Application

**Option 1: From IDE**
- Open project in NetBeans/IntelliJ/Eclipse
- Run `CampusCart.java` (main class)

**Option 2: From Command Line**
```bash
mvn exec:java
```

**Option 3: Run JAR**
```bash
java -jar target/CampusCart-1.0-SNAPSHOT.jar
```

### Step 5: Create Test Account

1. Click "Sign Up" on login screen
2. Enter details:
   - Email: `test@campus.edu`
   - Password: `password123`
   - Full Name: `Test User`
   - University: `Test University`
   - Phone: `1234567890`

3. Login with these credentials

### Step 6: Test Features

1. **Add a Product**:
   - Click "Add Product"
   - Fill in details
   - Upload an image
   - Save

2. **Browse Products**:
   - Click "Browse Products"
   - Try search, filters, sorting

3. **Shopping Flow**:
   - Add product to cart
   - View cart
   - Proceed to checkout
   - Place order
   - View in "My Orders"

---

## 🎓 Common Interview Questions & Answers

### 1. Explain the architecture of your application

**Answer**: 
"My application uses a **client-server architecture**. The **client** layer consists of all the UI frames (HomeFrame, LoginFrame, etc.) built with Java Swing. These frames only handle presentation logic - displaying data and capturing user input.

The **server** layer contains all business logic and database operations in `Server.java`. This acts as the middleman between the UI and the database. When the UI needs data, it calls methods on the Server class, which queries the database and returns Data Transfer Objects (DTOs).

This separation means:
- UI code never directly accesses the database
- All database queries are in one centralized location
- We can change either layer without affecting the other
- The application could easily be converted to a real client-server system with network communication"

### 2. How do you ensure security in your application?

**Answer**:
"I implement security at multiple levels:

**Password Security**: Passwords are never stored in plain text. I use SHA-256 hashing with a unique salt for each user. Even if the database is compromised, attackers can't retrieve actual passwords because hashing is one-way.

**SQL Injection Prevention**: All database queries use PreparedStatements with parameter binding. This means user input is never concatenated directly into SQL queries, preventing SQL injection attacks.

**Session Management**: The current user object is passed between frames but never persisted in an insecure manner. Users must log in each session.

**Validation**: Input validation on both client and server sides prevents invalid or malicious data from entering the system."

### 3. Explain the Observer Pattern you implemented

**Answer**:
"I used the Observer Pattern to solve the problem of updating UI counters across multiple frames without creating tight coupling.

**The Problem**: When a user adds an item to the cart from the Browse Products page, the cart badge on the Home page needs to update. But we don't want ProductBrowserFrame to have a direct reference to HomeFrame - that would be tight coupling.

**The Solution**: 
1. I created a `CounterUpdateListener` interface with methods like `onCartCountChanged()`
2. Created `CounterUpdateManager` singleton to manage all listeners
3. Frames that need updates implement the interface and register with the manager
4. When the cart changes, I call `CounterUpdateManager.notifyCartCountChanged()`
5. The manager notifies all registered listeners, who update themselves

This is like a radio station (manager) broadcasting to all radios (listeners) without knowing who's listening."

### 4. How does pagination work in your application?

**Answer**:
"I implemented server-side pagination for performance:

1. **Client Side**: The ProductBrowserFrame maintains `currentPage` (starting at 1) and `itemsPerPage` (set to 8).

2. **SQL Query**: When loading products, I use `LIMIT` and `OFFSET` clauses:
   ```sql
   LIMIT 8 OFFSET 0   -- Page 1
   LIMIT 8 OFFSET 8   -- Page 2
   LIMIT 8 OFFSET 16  -- Page 3
   ```

3. **Total Count**: I query the total number of matching products to calculate total pages:
   ```java
   int totalPages = (int) Math.ceil((double) totalProducts / itemsPerPage);
   ```

4. **UI Controls**: Previous/Next buttons update `currentPage` and reload products.

**Why Server-Side?** Loading all products at once would be slow with thousands of items. Pagination loads only what's needed, reducing memory usage and improving performance."

### 5. Why did you use DTOs (Data Transfer Objects)?

**Answer**:
"DTOs solve several problems:

**Type Safety**: Instead of passing around `ResultSet` objects or multiple parameters, I created strongly-typed data classes like `ProductData`. This catches errors at compile-time rather than runtime.

**Clean API**: Method signatures become clear:
```java
List<ProductData> products = Server.getProducts(...);
```
versus
```java
ResultSet rs = getProducts(...); // What columns are in this?
```

**Database Abstraction**: DTOs don't expose database details. The client doesn't need to know about SQL, ResultSets, or database columns.

**Immutability**: DTOs use `final` fields, preventing accidental modifications and making the code more predictable."

### 6. How does the checkout process work?

**Answer**:
"The checkout process uses a **database transaction** to ensure data consistency:

```java
1. BEGIN TRANSACTION
2. Create order record with total amount and shipping info
3. For each cart item:
   - Create order_item record (snapshot of product & price)
4. Create payment record
5. Clear cart items
6. COMMIT TRANSACTION
```

**Why transactions?** If any step fails (e.g., database connection drops), the entire operation rolls back. You'll never have a situation where the order is created but the cart isn't cleared, or vice versa.

After successful commit, I notify observers to update the cart count and order count across all open frames."

### 7. What database normalization did you apply?

**Answer**:
"The database is normalized to **Third Normal Form (3NF)**:

**1NF**: All columns contain atomic values (no repeating groups)
- Each cell has single value, not arrays or lists

**2NF**: No partial dependencies (all non-key columns depend on entire primary key)
- Example: In `order_items`, both `quantity` and `unit_price` depend on the full composite key (order_id + product_id)

**3NF**: No transitive dependencies (non-key columns don't depend on other non-key columns)
- Product information is in `products` table, not duplicated in `order_items`
- User information is in `users` table, not duplicated in `orders`

**Benefits**: Reduces data redundancy, prevents update anomalies, maintains data integrity."

### 8. How do you handle image uploads?

**Answer**:
"I use a file-based approach with database references:

1. **User Selects Image**: `JFileChooser` lets users browse for an image file

2. **Generate Unique Filename**: I use UUID to prevent name collisions:
   ```java
   String uniqueFilename = UUID.randomUUID() + ".jpg";
   ```

3. **Save to Filesystem**: Image is copied to `uploads/product-images/` directory

4. **Store Path in Database**: Only the file path is stored in `product_images` table, not the actual image data

**Why Not Store in Database?**
- Databases are optimized for structured data, not large binary files
- Filesystem access is faster for images
- Keeps database size manageable
- Easier to serve images if we later add a web interface"

### 9. What would you improve if you had more time?

**Answer**:
"Several enhancements would make this production-ready:

**1. Actual Client-Server**: Convert to socket-based or REST API communication for true distributed system

**2. Authentication Tokens**: Use JWT or session tokens instead of passing User objects

**3. Caching**: Implement caching layer (e.g., Redis) for frequently accessed data like featured products

**4. Search Enhancement**: Add full-text search index in MySQL or integrate Elasticsearch

**5. Image Processing**: Add thumbnail generation, image compression, multiple image support

**6. Async Operations**: Use SwingWorker for all database operations to prevent UI freezing

**7. Logging**: Add proper logging framework (Log4j) for debugging and monitoring

**8. Unit Tests**: Add JUnit tests for Server methods and User authentication

**9. Connection Pooling**: Use connection pool (HikariCP) instead of creating new connections

**10. User Notifications**: Email confirmations for orders, password resets"

### 10. How would you scale this application?

**Answer**:
"To scale from desktop app to enterprise system:

**Phase 1 - Multi-user Desktop**:
- Convert Server to actual server process
- Implement TCP/IP socket communication
- Add connection pooling

**Phase 2 - Web Application**:
- Replace Swing UI with web frontend (React/Vue)
- Convert Server to REST API (Spring Boot)
- Add JWT authentication

**Phase 3 - Microservices**:
- Split into services: User Service, Product Service, Order Service
- Use message queue (RabbitMQ) for async communication
- Implement API Gateway

**Phase 4 - High Availability**:
- Load balancer for multiple server instances
- Database replication (master-slave)
- Redis cache cluster
- CDN for images
- Kubernetes for orchestration

The current architecture already separates concerns well, making this evolution possible."

---

## 📚 Learning Resources

### Java Swing
- [Oracle Java Swing Tutorial](https://docs.oracle.com/javase/tutorial/uiswing/)
- Layout Managers Guide
- Event Handling Documentation

### Design Patterns
- "Head First Design Patterns" book
- Observer Pattern
- Singleton Pattern
- DTO Pattern

### JDBC & Database
- [JDBC Tutorial](https://docs.oracle.com/javase/tutorial/jdbc/)
- PreparedStatement vs Statement
- Database Transactions
- MySQL Documentation

### Security
- Password Hashing Best Practices
- SQL Injection Prevention
- OWASP Top 10

---

## 👨‍💻 Author

**Ayebare Eugine**
- Project: Campus Cart E-Commerce Platform
- Architecture: Client-Server with Observer Pattern
- Technologies: Java 23, Swing, MySQL, Maven

---

## 📝 License

This project is created for educational purposes.

---

## 🔧 Troubleshooting

### "Connection refused" error
- Ensure MySQL server is running
- Check database credentials in `DatabaseConfig.java`
- Verify database `campuscart` exists

### "Class not found: com.mysql.cj.jdbc.Driver"
- Run `mvn clean install` to download dependencies
- Check `pom.xml` has mysql-connector-j dependency

### Images not displaying
- Check `uploads/product-images/` directory exists
- Verify file paths in database match actual files
- Ensure write permissions on uploads directory

### UI appears frozen
- Long database operations should use SwingWorker
- Check for infinite loops in event handlers

### Cart count not updating
- Verify frame implements `CounterUpdateListener`
- Ensure frame registers with `CounterUpdateManager`
- Check `notifyCartCountChanged()` is called after cart modifications

---

## 🎯 Project Highlights

✅ **Real-world Architecture** - Not just a toy project  
✅ **Design Patterns** - Observer, Singleton, DTO  
✅ **Security** - Hashed passwords, SQL injection prevention  
✅ **Database Design** - Normalized to 3NF, proper relationships  
✅ **Clean Code** - Separation of concerns, well-organized  
✅ **Modern UI** - Professional-looking interface  
✅ **Complete Features** - Full e-commerce flow from browse to checkout  
✅ **Scalable** - Can evolve to web application  

---

**This README provides everything needed to understand, set up, run, and explain the Campus Cart project. Good luck with your project presentation! 🚀**

