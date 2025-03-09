# Programming-Rules

## General Rules
1. Comment functions, classes and methods with Javadoc in english

## Controllers Rules
1. Max 5 handler methods per controller
2. @GetMapping/@PostMapping only
3. Always return ResponseEntity or String view
4. No business logic in controllers
5. Use @Autowired for dependency injection attributes

## Services Rules
1. Transactional annotation required
2. Business exceptions only or InternalServerError
3. Validate input parameters
4. Adapter or dependency inversion principle
 
## Repositories Rules
1. Extend JpaRepository only
2. Custom queries with @Query annotation

## Views Rules
1. Thymeleaf fragments for reuse
2. No JavaScript in templates

## Security Rules
1. Role hierarchy: ADMIN > USER
2. Password encoder: BCrypt


## Table of Contents
1. [General](#general)
2. [Controllers](#controllers)
3. [Services](#services)
4. [Repositories](#repositories)
5. [Views](#views)
6. [Security](#security)

---

## General

### 1. Comment Functions, Classes, and Methods with Javadoc in English
**What it means**:
Use Javadoc comments to document classes, methods, and functions in English.

**Why**:
- **Clarity**: Provides a clear description of the purpose and functionality.
- **Readability**: Makes the code more understandable for other developers.
- **Documentation**: Helps generate API documentation automatically.

**How to implement**:
```java
/**
 * Represents a user in the system.
 */
public class User {
    /**
     * Returns the user's full name.
     * @return The user's full name.
     */
    public String getFullName() {
        // Implementation...
    }
}
```

## Controllers

### 1. Max 5 Handler Methods per Controller
**What it means**:  
Limit each controller to a maximum of 5 handler methods to keep responsibilities focused and the code maintainable.

**Why**:  
- **Maintainability**: Reduces complexity by splitting functionality into smaller, focused controllers.  
- **Readability**: Simplifies understanding and testing by keeping each controller lean.

**How to implement**:
```java
@RestController
@RequestMapping("/api/jewels")
public class JewelController {
    // Example: Only 3 handler methods used here
    @GetMapping("/{id}")
    public ResponseEntity<JewelDto> getJewel(@PathVariable Long id) {
        // Implementation...
    }

    @PostMapping
    public ResponseEntity<JewelDto> createJewel(@RequestBody JewelDto jewelDto) {
        // Implementation...
    }

    @GetMapping
    public ResponseEntity<List<JewelDto>> listJewels() {
        // Implementation...
    }
}
```
### 2. @GetMapping/@PostMapping Only
**What it means**:
Only use `@GetMapping` and `@PostMapping` annotations to define controller methods.

**Explanation**: 
- **Simplicity**: Limits the HTTP methods to the most common ones, avoiding unnecessary complexity.
- **Consistency**: Ensures a uniform approach across all controllers.

**How to implement**:
```java
// GOOD
@PostMapping("/wishlist/add")

// BAD - ambiguous method
@RequestMapping("/wishlist/add", method = {RequestMethod.POST, RequestMethod.PUT})
```
### 3. Always Return ResponseEntity or String View
**What it means**:
Always return `ResponseEntity` for RESTful APIs and `String` for Thymeleaf templates.

**Explanation**:
- **Control**: ResponseEntity gives precise control over HTTP response codes and headers.
- **Clarity**: A String view clearly indicates a Thymeleaf template is being rendered.

**How to implement**:
```java
// GOOD
@PostMapping("/bid")
public ResponseEntity<String> placeBid(@RequestBody BidRequest request) {
    auctionService.processBid(request);
    return ResponseEntity.ok("Bid placed successfully"); 
}

@GetMapping("/live")
public String showLiveAuctions(Model model) {
    model.addAttribute("auctions", auctionService.getLiveAuctions());
    return "auctions/live";
}

// BAD - return void
@PostMapping("/bid")
public void placeBid(@RequestBody BidRequest request) {
    auctionService.processBid(request);
}
```
### 4. No Business Logic in Controllers
**What it means**:
Controllers should delegate business logic to service classes instead of processing it directly.

**Why**:
- **Separation of concerns**: Keeps controllers focused on request/response handling.
- **Testability**: Isolates business logic within services, making it easier to test.

**How to Implement**:
```java
// GOOD
@PostMapping("/bid")
public ResponseEntity<String> placeBid(@RequestBody BidRequest request) {
    auctionService.processBid(request);
    return ResponseEntity.ok("Bid placed successfully");
}

// BAD - business logic in controller
@PostMapping("/bid")
public ResponseEntity<String> placeBid(@RequestBody BidRequest request) {
    if (request.getAmount() < 0) {
        return ResponseEntity.badRequest().body("Invalid bid amount");
    }
    auctionService.processBid(request);
    return ResponseEntity.ok("Bid placed successfully");
}
```

### 5. Use @Autowired for Dependency Injection Attributes
**What it means**:
Inject dependencies and beans into controllers using the @Autowired annotation.

**Why**:
- **Convenience**: Automatically manages dependency injection.
- **Consistency**: Follows Spring's standard practices.

**Example**:
```java
@Controller
public class CartController {
    
    @Autowired
    private CartService cartService;
    
    @PostMapping("/add")
    public String addToCart(...) {
        cartService.addItem(...);
    }
}
```

## Services

### 1. Transactional Annotation Required
**What it means**:  
All service methods that perform write operations MUST use `@Transactional` annotation.  

**Why**:  
- Ensures database operations either **complete fully** or **roll back completely** on failure  
- Maintains data integrity (ACID properties)  
- Required for proper lazy loading in JPA/Hibernate relationships  

**How to implement**:  
```java
@Service
public class JewelryService {
    
    @Transactional  // Mandatory for write operations
    public Jewelry createJewelry(JewelryDto dto) {
        // Business logic here
    }
    
    @Transactional(readOnly = true)  // Optimized for read-only
    public List<Jewelry> getAll() {
        return repository.findAll();
    }
}
```

### 2. Business Exceptions Only or InternalServerError
**What it means**:
Service methods should throw business-specific exceptions or `InternalServerError` for unexpected errors.

**Why**:
- **Clarity**: Business exceptions provide specific error information.
- **Consistency**: InternalServerError ensures a uniform response for unexpected errors.

**How to implement**:
```java
@Service
public class AuctionService {
    
    public void placeBid(BidRequest request) {
        Auction auction = repository.findById(request.getAuctionId())
            .orElseThrow(() -> new EntityNotFoundException("Auction not found"));
        
        if (request.getAmount() < auction.getMinBid()) {
            throw new InvalidBidException("Bid amount too low");
        }
        
        // Process bid
    }
}
```

### 3. Validate Input Parameters

**What it means**:
Service methods should validate input parameters before processing them.

**Why**:
- **Security**: Prevents injection attacks and other vulnerabilities.
- **Data Integrity**: Ensures data consistency and accuracy.

**How to implement**:
```java
@Service
public class CartService {
    
    public void addItem(Long cartId, Long productId, int quantity) {
        if (cartId == null || productId == null || quantity <= 0) {
            throw new IllegalArgumentException("Invalid input parameters");
        }
        
        // Add item to cart
    }
}
```

### 4. Adapter or Dependency Inversion Principle
**What it means**:
Adhere to the Dependency Inversion Principle by depending on abstractions rather than concrete implementations. Use adapters when integrating with external components.

**Why**:
- **Flexibility**: Allows for easy swapping of implementations.
- **Testability**: Facilitates mocking and testing.

**How to implement**:
```java
public interface PaymentService {
    void processPayment(Order order);
}

@Service
public class PaymentServiceImpl implements PaymentService {

    @Override
    public void processPayment(Order order) {
        // Implementation details...
    }
}
```

## Repositories

### 1. Extend JpaRepository Only
**What it means**:
Repository interfaces should extend `JpaRepository` from Spring Data JPA to inherit basic CRUD operations.

**Why**:
- **Consistency**: Standardizes database interactions across the project.
- **Simplicity**: Reduces boilerplate by reusing provided methods.

**How to implement**:
```java
@Repository
public interface JewelRepository extends JpaRepository<Jewel, Long> {
}
```

### 2. Custom Queries with @Query Annotation
**What it means**:
Use the `@Query` annotation to define custom queries in repository interfaces.

**Why**:
- **Performance**: Allows for optimized queries tailored to specific use cases.
- **Flexibility**: Supports complex queries not covered by standard methods.

**How to implement**:
```java
@Repository
public interface AuctionRepository extends JpaRepository<Auction, Long> {
    
    @Query("SELECT a FROM Auction a WHERE a.status = 'LIVE'")
    List<Auction> findLiveAuctions();
}
```

## Views

### 1. Thymeleaf Fragments for Reuse
**What it means**:
Use Thymeleaf fragments to reuse common UI components across multiple templates.

**Why**:
- **Consistency**: Ensures uniformity in the user interface.
- **Maintainability**: Simplifies updates and modifications.

**How to implement**:
```html
<!-- header.html -->
<div th:fragment="header">
    <h1>Welcome to HERZON</h1>
</div>
```

### 2. No JavaScript in Templates
**What it means**:
Avoid embedding JavaScript code directly in Thymeleaf templates.

**Why**:
- **Separation of Concerns**: Keeps presentation and behavior separate.
- **Maintainability**: Easier to manage and update code.

**How to implement**:
```html
<!-- BAD - inline JavaScript -->
<script th:inline="javascript">
    /* JavaScript code here */
</script>

<!-- GOOD - external script -->
<script src="script.js"></script>
```

## Security

### 1. Role Hierarchy: ADMIN > USER
**What it means**:
Define a role hierarchy where ADMIN has higher privileges than USER. Meaning, ADMIN can access all USER operations, but not vice versa.

**Why**:
- **Access Control**: Ensures proper authorization for different user roles.
- **Security**: Prevents unauthorized access to sensitive operations.

**How to implement**:
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated();
    }
}
```

### 2. Password Encoder: BCrypt
**What it means**:
Use BCrypt password hashing for secure storage and verification of user passwords.

**Why**:
- **Security**: Protects user passwords from unauthorized access.
- **Best Practice**: Recommended by security experts for password storage.

**How to implement**:
```java
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .formLogin()
            .and()
            .authorizeRequests()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated();
        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```
