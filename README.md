# E-Commerce Website - Full Stack Spring Boot Project

A complete, professional e-commerce web application built with Spring Boot 2.7.14, Spring Security, Thymeleaf, Bootstrap 5, and MySQL.

## Project Overview

This is a fully functional e-commerce platform featuring:
- **Product Management**: Browse, search, and filter products by category
- **Shopping Cart**: Add/remove items, update quantities, view cart totals
- **User Authentication**: Login/Signup with Spring Security and BCrypt password encoding
- **Checkout & Payment**: Multi-step checkout with shipping info and dummy payment methods (COD, UPI, Card)
- **Order Management**: Order history, order confirmation, order tracking
- **Admin Panel**: Manage products (add, edit, delete), view product inventory

---

## Technology Stack

### Backend
- **Java 11+**
- **Spring Boot 2.7.14**
- **Spring Web** - REST/MVC controller support
- **Spring Data JPA** - ORM with Hibernate
- **Spring Security** - Authentication & authorization with BCrypt
- **Thymeleaf 3.0+** - Server-side template engine

### Frontend
- **HTML5**
- **CSS3** - Custom responsive styling with gradients and animations
- **Bootstrap 5.3.0** - Responsive grid and components
- **JavaScript (Vanilla)** - Form validation and UX enhancements
- **Font Awesome 6.4** - Icon library

### Database
- **MySQL 8.0.33** - Primary database
- **H2 (in-memory)** - Fallback for testing (optional)

### Build Tool
- **Maven** - Dependency management and build automation

---

## Project Structure

```
ecommerce-project/
├── pom.xml                                      # Maven configuration
├── src/main/
│   ├── java/com/ecommerce/
│   │   ├── EcommerceApplication.java           # Main Spring Boot application
│   │   ├── model/                               # Entity models
│   │   │   ├── Product.java
│   │   │   ├── User.java
│   │   │   ├── CartItem.java
│   │   │   ├── Order.java
│   │   │   └── OrderItem.java
│   │   ├── repository/                          # Data access layer (JPARepository)
│   │   │   ├── ProductRepository.java
│   │   │   ├── UserRepository.java
│   │   │   ├── CartItemRepository.java
│   │   │   ├── OrderRepository.java
│   │   │   └── OrderItemRepository.java
│   │   ├── service/                             # Business logic layer
│   │   │   ├── ProductService.java
│   │   │   ├── CartService.java
│   │   │   ├── OrderService.java
│   │   │   └── UserService.java
│   │   ├── controller/                          # Web controllers
│   │   │   ├── ProductController.java
│   │   │   ├── CartController.java
│   │   │   ├── AuthController.java
│   │   │   ├── CheckoutController.java
│   │   │   └── AdminController.java
│   │   ├── security/                            # Security configuration
│   │   │   ├── CustomUserDetailsService.java
│   │   │   └── SecurityConfig.java
│   │   └── config/                              # Application configuration
│   │       └── DataInitializer.java
│   └── resources/
│       ├── application.yml                      # Application configuration
│       ├── templates/                           # Thymeleaf HTML templates
│       │   ├── index.html                       # Homepage
│       │   ├── products.html                    # Product listing page
│       │   ├── product-detail.html              # Product detail page
│       │   ├── cart.html                        # Shopping cart
│       │   ├── login.html                       # Login page
│       │   ├── signup.html                      # User registration page
│       │   ├── checkout.html                    # Checkout form
│       │   ├── payment.html                     # Payment page
│       │   ├── order-success.html               # Order confirmation page
│       │   └── admin/
│       │       ├── products.html                # Admin product management
│       │       └── product-form.html            # Admin product add/edit form
│       └── static/
│           ├── css/
│           │   └── style.css                    # Custom CSS styling
│           ├── js/
│           │   └── main.js                      # JavaScript validation & UX
│           └── images/                          # Product images (optional)
└── README.md                                     # This file
```

---

## Database Setup

### Prerequisites
- MySQL 5.7+ installed and running on localhost:3306
- MySQL root user with password 'root' (or update `application.yml`)

### Create Database
```sql
CREATE DATABASE ecommerce_db;
```

### Tables (Auto-created by Hibernate)
Hibernate will automatically create all tables when you run the application for the first time. Tables include:
- `users` - User accounts with roles (USER, ADMIN)
- `products` - Product catalog
- `cart_items` - Shopping cart items
- `orders` - Customer orders
- `order_items` - Items within each order

---

## Build Instructions

### Prerequisites
- Java 11 or higher installed
- Maven 3.6+ installed
- MySQL 5.7+ running

### Build Command
```bash
mvn -DskipTests clean package
```

This command will:
1. Clean previous build artifacts
2. Compile all Java source files
3. Run tests (skipped with -DskipTests flag)
4. Package the application into a JAR file at `target/ecommerce-0.0.1-SNAPSHOT.jar`

**Expected output**: BUILD SUCCESS message with JAR file created.

---

## Running the Application

### Start the Application
```bash
java -jar target/ecommerce-0.0.1-SNAPSHOT.jar
```

Or navigate to the project root and run:
```bash
mvn spring-boot:run
```

### Expected Startup Output
```
Started EcommerceApplication in X.XXX seconds (JVM running for X.XXX)
Tomcat started on port 8080 (http) with context path ''
```

### Access the Application
- **Homepage**: http://localhost:8080/
- **Products**: http://localhost:8080/products
- **Admin Panel**: http://localhost:8080/admin/dashboard

---

## Demo Credentials

### User Account
- **Email**: user@example.com
- **Password**: password123
- **Role**: USER

### Admin Account
- **Email**: admin@example.com
- **Password**: admin123
- **Role**: ADMIN

These accounts are automatically created on first startup by the `DataInitializer` class.

---

## Application Routes

### Public Routes
| Route | Description |
|-------|-------------|
| `/` | Homepage with featured products |
| `/products` | Product listing with search and category filter |
| `/product/{id}` | Product detail page |
| `/login` | Login page |
| `/signup` | User registration page |
| `/static/css/*` | CSS stylesheets |
| `/static/js/*` | JavaScript files |
| `/static/images/*` | Image assets |

### User Routes (Authentication Required)
| Route | Description |
|-------|-------------|
| `/cart` | Shopping cart page |
| `/cart/add` | Add item to cart (POST) |
| `/cart/remove/{id}` | Remove item from cart (POST) |
| `/cart/update/{id}` | Update cart item quantity (POST) |
| `/checkout` | Checkout form with shipping info |
| `/checkout/payment` | Payment method selection |
| `/checkout/success` | Order confirmation page |

### Admin Routes (ADMIN Role Required)
| Route | Description |
|-------|-------------|
| `/admin/dashboard` | Admin dashboard |
| `/admin/products` | Product management list |
| `/admin/product/add` | Add new product form |
| `/admin/product/save` | Save new product (POST) |
| `/admin/product/edit/{id}` | Edit product form |
| `/admin/product/update/{id}` | Update product (POST) |
| `/admin/product/delete/{id}` | Delete product (POST) |

---

## Core Features

### 1. Product Management
- View all products with images, prices, and stock status
- Search products by name
- Filter products by category
- View detailed product information
- Admin panel to add, edit, and delete products

### 2. Shopping Cart
- Add items to cart with quantity selection
- View cart with total price calculation
- Update item quantities
- Remove items from cart
- Cart persists in database (associated with logged-in user)

### 3. User Authentication
- User registration with email, name, phone, password
- Secure login with Spring Security
- Password encryption with BCrypt
- Role-based access control (USER, ADMIN roles)
- Remember me functionality

### 4. Checkout & Payment
- Multi-step checkout process
- Enter shipping address
- Select payment method (Cash on Delivery, UPI, Credit Card)
- Dummy payment processing (for demo purposes)
- Order confirmation with order number and details

### 5. Order Management
- View order history
- Track orders by status (PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED)
- View order items and prices
- Automatic email/receipt generation (extensible)

### 6. Admin Panel
- Manage product inventory
- Add new products with details (name, category, price, stock, SKU, image URL)
- Edit existing product information
- Delete products
- View all products in tabular format

---

## API Endpoints Summary

### Products
```
GET  /                          # Homepage
GET  /products                  # List products (with search/filter)
GET  /product/{id}              # Product details
```

### Cart
```
GET  /cart                      # View cart
POST /cart/add                  # Add item to cart
POST /cart/update/{id}          # Update item quantity
POST /cart/remove/{id}          # Remove item from cart
```

### Authentication
```
GET  /login                     # Login page
POST /login                     # Process login
GET  /signup                    # Signup page
POST /register                  # Process registration
GET  /logout                    # Logout
```

### Checkout & Payment
```
GET  /checkout                  # Checkout page
POST /checkout                  # Process checkout
GET  /checkout/payment          # Payment page
POST /checkout/payment/confirm  # Process payment
GET  /checkout/success          # Order confirmation
```

### Admin
```
GET  /admin/dashboard           # Admin dashboard
GET  /admin/products            # Product list
GET  /admin/product/add         # Add product form
POST /admin/product/save        # Save product
GET  /admin/product/edit/{id}   # Edit product form
POST /admin/product/update/{id} # Update product
POST /admin/product/delete/{id} # Delete product
```

---

## Configuration Files

### application.yml
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/ecommerce_db
    username: root
    password: root
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL8Dialect
        format_sql: true
  thymeleaf:
    cache: false
    prefix: classpath:/templates/
    suffix: .html
server:
  port: 8080
logging:
  level:
    com.ecommerce: DEBUG
    org.springframework.web: INFO
    org.hibernate: INFO
```

### pom.xml Highlights
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>2.7.14</version>
</parent>

<dependencies>
    <!-- Spring Boot -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    
    <!-- Database & ORM -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.33</version>
    </dependency>
    
    <!-- Security -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    
    <!-- View Template -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-thymeleaf</artifactId>
    </dependency>
</dependencies>
```

---

## Development Notes

### Key Design Patterns
- **Repository Pattern** - Data access abstraction using Spring Data JPA
- **Service Layer** - Business logic encapsulation
- **MVC Architecture** - Separation of concerns (Model, View, Controller)
- **Spring Security** - Authentication and authorization
- **Dependency Injection** - Inversion of Control with Spring annotations

### Security Features
- BCrypt password hashing
- Role-based access control (RBAC)
- Form-based login
- CSRF protection (enabled by default)
- Session management

### Database Relationships
- User → CartItem (One-to-Many)
- Product → CartItem (Many-to-One)
- User → Order (One-to-Many)
- Order → OrderItem (One-to-Many)
- Product → OrderItem (Many-to-One)

### Auto-Initialization
The `DataInitializer` class automatically:
1. Creates 10 sample products (electronics and accessories)
2. Creates 2 demo user accounts (admin and regular user)
3. Runs only on first startup (checks if products exist)

---

## Troubleshooting

### MySQL Connection Error
**Error**: `Connection refused` or `Can't connect to MySQL server`
- Ensure MySQL is running on localhost:3306
- Verify username/password in `application.yml`
- Create database: `CREATE DATABASE ecommerce_db;`

### Build Failures
**Error**: `compilation errors` or `missing dependencies`
- Ensure Java 11+ is installed
- Ensure Maven is installed and in PATH
- Run `mvn clean install` to download all dependencies

### Port Already in Use
**Error**: `Address already in use: bind` on port 8080
- Change port in `application.yml`: `server.port: 8081`
- Or kill the process using port 8080

### Thymeleaf Template Not Found
**Error**: `Could not parse as expression` or `Template not found`
- Ensure template files are in `src/main/resources/templates/`
- Check file name matches exactly (case-sensitive on Linux)
- Verify Thymeleaf namespace: `xmlns:th="http://www.thymeleaf.org"`

---

## Performance Optimization Tips

1. **Enable Caching in Production**
   - Set `spring.thymeleaf.cache: true` in `application.yml`

2. **Database Indexing**
   - Add indexes on frequently queried columns (email, product category)

3. **Lazy Loading**
   - Optimize JPA relationships with `@Lazy` where appropriate

4. **Query Optimization**
   - Use custom `@Query` methods to reduce N+1 queries

5. **Static Asset Caching**
   - Configure browser caching headers for CSS/JS/images

---

## Extending the Project

### Add Email Notifications
```java
// Inject JavaMailSender and create email templates
@Autowired
private JavaMailSender mailSender;

public void sendOrderConfirmation(Order order) {
    // Implementation
}
```

### Add Payment Gateway Integration
```java
// Replace dummy payment with real integration (Stripe, PayPal, Razorpay)
public void processPayment(Order order, PaymentDetails details) {
    // Implementation
}
```

### Add Product Reviews & Ratings
```java
@Entity
public class Review {
    @ManyToOne
    private Product product;
    @ManyToOne
    private User user;
    private Integer rating;
    private String comment;
}
```

### Add Wishlist Feature
```java
@Entity
public class Wishlist {
    @ManyToOne
    private User user;
    @ManyToMany
    private List<Product> products;
}
```

---

## License

This project is open-source and available for educational purposes.

---

## Support

For issues, questions, or contributions, please refer to the project repository or contact the development team.

---

## Changelog

### Version 1.0.0 (Initial Release)
- ✅ Complete e-commerce platform with product catalog
- ✅ Shopping cart functionality
- ✅ User authentication with Spring Security
- ✅ Multi-step checkout process
- ✅ Admin product management
- ✅ Order tracking
- ✅ Responsive Bootstrap UI
- ✅ Database with MySQL/Hibernate

---

**Happy Coding! 🚀**
