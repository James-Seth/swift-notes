# 📱 Swift Basics Study Guide - Part 3 (Chat App Edition)

> 🎯 **Learning Objective**: Complete Swift fundamentals with advanced concepts for production-ready chat apps

Completing the fundamentals with tuples, optionals, error handling, and program validation through practical chat application examples.

## 📚 Table of Contents - Part 3
9. [Tuples](#9-tuples) - Grouping related values
10. [Optionals](#10-optionals) - Safe nil handling  
11. [Error Handling](#11-error-handling) - Robust error management
12. [Assertions and Preconditions](#12-assertions-and-preconditions) - Runtime validation

---

> 💡 **Advanced Topics**: This part covers Swift's unique features that make it powerful and safe

## 9. Tuples

### Understanding Tuples

Tuples group multiple values into a single compound value. Unlike arrays, tuples can contain values of different types and have a fixed number of elements.

**Key Characteristics:**
- **Fixed size**: Number of elements determined at compile time
- **Mixed types**: Can contain different data types
- **Ordered**: Elements have a specific position
- **Temporary**: Best for short-term grouping of related values

### Tuple Syntax and Creation

```swift
// Basic tuple syntax
let coordinates = (10.0, 20.0)
let httpStatus = (404, "Not Found")
let userInfo = ("Alice", 25, true, "alice@example.com")
```

### Chat App Tuple Examples

#### Message Metadata

```swift
// Message with metadata
let incomingMessage = (
    id: 12345,
    text: "Hello everyone!",
    sender: "alice_2023",
    timestamp: 1634567890.0,
    isRead: false
)

// User status information
let userStatus = (
    username: "bob_dev",
    isOnline: true,
    lastSeen: Date(),
    deviceType: "iOS"
)

// File upload info
let fileUpload = (
    filename: "presentation.pdf",
    sizeBytes: 2_048_576,
    progress: 0.75,
    estimatedTimeRemaining: 30.5
)
```

#### API Response Modeling

```swift
// HTTP response tuple
let apiResponse = (
    statusCode: 200,
    data: ["users": ["alice", "bob"]],
    headers: ["Content-Type": "application/json"],
    responseTime: 0.156
)

// Database query result
let queryResult = (
    success: true,
    rowCount: 150,
    executionTime: 0.023,
    errorMessage: nil as String?
)
```

### Accessing Tuple Elements

#### By Index Position

```swift
let message = (42, "Hello", true)

let messageID = message.0      // 42
let messageText = message.1    // "Hello"
let isDelivered = message.2    // true

print("Message \(messageID): \(messageText)")
```

#### By Named Elements

```swift
let chatRoom = (
    name: "General Discussion",
    participantCount: 1250,
    isPublic: true,
    createdAt: Date()
)

// Access by name (much more readable)
print("Room: \(chatRoom.name)")
print("Participants: \(chatRoom.participantCount)")
print("Public: \(chatRoom.isPublic)")
```

#### Tuple Decomposition

```swift
let serverResponse = (200, "OK", ["users": 42])

// Decompose into individual variables
let (statusCode, statusMessage, responseData) = serverResponse
print("Status: \(statusCode) - \(statusMessage)")

// Ignore elements you don't need with underscore
let (code, _, data) = serverResponse
print("Code: \(code), Data: \(data)")

// Partial decomposition
let (status, _) = (200, "Success")  // Only extract status
```

### Functions Returning Tuples

Tuples are excellent for returning multiple related values from functions:

```swift
// Function returning message info
func processMessage(_ text: String) -> (isValid: Bool, wordCount: Int, hasLinks: Bool) {
    let words = text.split(separator: " ")
    let wordCount = words.count
    let isValid = wordCount > 0 && wordCount <= 50
    let hasLinks = text.contains("http://") || text.contains("https://")
    
    return (isValid, wordCount, hasLinks)
}

// Usage
let messageAnalysis = processMessage("Check out this link: https://example.com")
if messageAnalysis.isValid {
    print("Message has \(messageAnalysis.wordCount) words")
    if messageAnalysis.hasLinks {
        print("Message contains links")
    }
}
```

#### Chat Room Analytics

```swift
func getChatRoomStats(roomID: String) -> (memberCount: Int, messageToday: Int, avgResponseTime: Double) {
    // Simulate data retrieval
    let members = 1250
    let todayMessages = 3450
    let avgResponse = 2.3
    
    return (members, todayMessages, avgResponse)
}

// Usage with decomposition
let (members, messages, responseTime) = getChatRoomStats(roomID: "general")
print("Room stats: \(members) members, \(messages) messages today")
```

### When to Use Tuples vs Other Types

**Good Use Cases for Tuples:**
- Temporary grouping of related values
- Function return values with multiple components
- Representing coordinates or pairs
- Short-lived data structures

**Consider Alternatives When:**
- Data needs to persist long-term (use structs/classes)
- You need methods or computed properties (use structs/classes)
- The tuple becomes complex with many elements (use structs)

```swift
// Good: Simple coordinate pair
let userLocation = (latitude: 37.7749, longitude: -122.4194)

// Better for complex data: Use a struct
struct UserProfile {
    let username: String
    let email: String
    let joinDate: Date
    let messageCount: Int
    let isAdmin: Bool
    
    var displayName: String {
        return "@\(username)"
    }
}
```

### Common Pitfalls - Tuples

**❌ Common Mistakes:**
```swift
// Mistake 1: Using tuples for persistent data
var currentUser = ("alice", 25, "admin")  // Hard to maintain
// Later: what was index 1 again? Age? ID?

// Mistake 2: Too many elements in tuple
let messageData = (123, "Hello", "alice", Date(), true, false, "urgent", 5.0)
// Becomes unreadable and error-prone

// Mistake 3: Inconsistent tuple usage
let user1 = (name: "Alice", age: 25)
let user2 = ("Bob", 30)  // Missing labels, inconsistent structure

// Mistake 4: Using tuples when arrays would be better
let coordinates = ((0, 0), (1, 1), (2, 2))  // Should be array of points
```

**✅ Better Approaches:**
```swift
// Use structs for persistent data
struct User {
    let name: String
    let age: Int
    let role: String
}
let currentUser = User(name: "alice", age: 25, role: "admin")

// Keep tuples simple (2-4 elements max)
let messageStatus = (id: 123, sent: true)
let coordinates = (x: 10.0, y: 20.0)

// Be consistent with tuple structure
let user1 = (name: "Alice", age: 25)
let user2 = (name: "Bob", age: 30)  // Consistent labeling

// Use arrays for collections of similar items
let coordinates = [(0, 0), (1, 1), (2, 2)]  // Array of coordinate tuples
```

---

## 10. Optionals

### Understanding Optionals

Optionals are one of Swift's most important features for safe programming. They represent values that might be absent (nil), helping prevent null pointer exceptions and crashes.

**The Problem Optionals Solve:**
```swift
// In other languages, this could crash if user not found
// User user = findUser("nonexistent_user");
// String name = user.name;  // Crash if user is null!

// Swift's solution: Optionals
let user: User? = findUser("nonexistent_user")  // Returns nil if not found
// Must handle the nil case before accessing properties
```

### Optional Declaration and Initialization

```swift
// Declaring optionals
var userName: String?           // Automatically initialized to nil
var messageCount: Int? = nil    // Explicitly set to nil
var lastLoginDate: Date?        // nil until assigned

// Converting to optionals
let possibleNumber = "123"
let convertedNumber = Int(possibleNumber)  // Returns Int? (optional Int)
```

### Chat App Optional Examples

#### User Data Management

```swift
// User profile information (not all fields required)
var userDisplayName: String?        // User might not have set a display name
var profileImageURL: String?        // Profile image is optional
var userBio: String?               // Bio description is optional
var phoneNumber: String?           // Phone verification is optional

// Chat room settings
var roomPassword: String?          // Password for private rooms
var roomDescription: String?       // Room description is optional
var customWelcomeMessage: String?  // Custom welcome message
```

#### API Response Handling

```swift
// Server responses might contain optional fields
struct MessageResponse {
    let id: Int
    let text: String
    let editedAt: Date?        // Only present if message was edited
    let replyToMessageID: Int? // Only present if it's a reply
    let attachmentURL: String? // Only present if there's an attachment
}
```

### Checking for nil

```swift
// Basic nil checking
var currentChatRoom: String? = "general"

if currentChatRoom != nil {
    print("User is in room: \(currentChatRoom!)")  // Force unwrap (dangerous!)
} else {
    print("User is not in any room")
}
```

### Optional Binding (Recommended Approach)

Optional binding safely extracts values from optionals:

#### Basic Optional Binding

```swift
var userName: String? = "alice123"

// Safe way to handle optionals
if let name = userName {
    print("Hello, \(name)!")        // name is guaranteed non-nil here
    print("Name length: \(name.count)")
} else {
    print("No username set")
}
```

#### Multiple Optional Binding

```swift
let messageText: String? = "Hello, world!"
let senderID: String? = "user123"
let timestamp: Double? = Date().timeIntervalSince1970

// Bind multiple optionals at once
if let text = messageText,
   let sender = senderID,
   let time = timestamp {
    
    // All three values are non-nil
    let message = ChatMessage(text: text, sender: sender, timestamp: time)
    print("Created message: \(message)")
} else {
    print("Missing required message data")
}
```

#### Optional Binding with Additional Conditions

```swift
let messageText: String? = "Hello everyone!"

if let text = messageText,
   text.count > 0,                    // Additional condition
   text.count <= 280 {                // Another condition
    
    print("Valid message: \(text)")
} else {
    print("Invalid or empty message")
}
```

#### Shorthand Optional Binding (Swift 5.7+)

```swift
let userName: String? = "alice"

// Traditional way
if let userName = userName {
    print("User: \(userName)")
}

// Shorthand (same variable name)
if let userName {
    print("User: \(userName)")
}
```

### Nil-Coalescing Operator (??)

The nil-coalescing operator provides a default value when an optional is nil:

```swift
// Basic nil-coalescing
let displayName: String? = nil
let nameToShow = displayName ?? "Anonymous User"
print("Welcome, \(nameToShow)!")  // "Welcome, Anonymous User!"

// Chat app examples
let roomName: String? = nil
let defaultRoom = roomName ?? "General"

let messageCount: Int? = nil
let countToDisplay = messageCount ?? 0

let profileImage: String? = nil
let imageToShow = profileImage ?? "default_avatar.png"
```

#### Chaining Nil-Coalescing

```swift
let userDisplayName: String? = nil
let userFirstName: String? = nil
let userEmail: String? = "user@example.com"

// Try multiple options
let displayText = userDisplayName ?? userFirstName ?? userEmail ?? "Unknown User"
print("Display: \(displayText)")  // "Display: user@example.com"
```

### Force Unwrapping (Use Carefully!)

Force unwrapping extracts the value from an optional, but crashes if the optional is nil:

```swift
let definitely: String? = "Hello"
let forcedString = definitely!  // Safe because we know it's not nil

// Dangerous example
let mightBeNil: String? = nil
// let crash = mightBeNil!  // This would crash the app!

// Only force unwrap when absolutely certain
let apiKey: String? = Bundle.main.infoDictionary?["API_KEY"] as? String
let key = apiKey!  // Only if you're 100% sure it exists
```

### Implicitly Unwrapped Optionals

Implicitly unwrapped optionals are automatically unwrapped when accessed:

```swift
// Declared with ! instead of ?
let assumedString: String! = "An implicitly unwrapped optional string"
let implicitString: String = assumedString  // No need to unwrap

// Still an optional underneath
if assumedString != nil {
    print("String: \(assumedString!)")
}

// Can still be nil
var mightBecomeNil: String! = "Initial value"
mightBecomeNil = nil  // Now it's nil

// let crash = mightBecomeNil  // Would crash if accessed when nil
```

**Use Cases for Implicitly Unwrapped Optionals:**
- Outlets in iOS development
- Values that are nil during initialization but always have values when used
- Two-phase initialization scenarios

### Optional Chaining

Optional chaining allows you to safely call properties and methods on optionals:

```swift
// User profile structure
struct UserProfile {
    let username: String
    let bio: String?
    
    func getDisplayInfo() -> String {
        return "@\(username)"
    }
}

let currentUser: UserProfile? = UserProfile(username: "alice", bio: "iOS Developer")

// Optional chaining with properties
let bioLength = currentUser?.bio?.count  // Int? (nil if user or bio is nil)

// Optional chaining with methods
let displayInfo = currentUser?.getDisplayInfo()  // String? (nil if user is nil)

// Chaining with subscripts
let userRoles: [String: String]? = ["alice": "admin", "bob": "user"]
let aliceRole = userRoles?["alice"]  // String? (nil if dictionary is nil)
```

#### Chat App Optional Chaining Examples

```swift
struct ChatRoom {
    let name: String
    let participants: [String]
    let settings: RoomSettings?
}

struct RoomSettings {
    let isPublic: Bool
    let maxParticipants: Int
    let welcomeMessage: String?
}

let chatRoom: ChatRoom? = ChatRoom(
    name: "Development",
    participants: ["alice", "bob"],
    settings: RoomSettings(isPublic: false, maxParticipants: 50, welcomeMessage: nil)
)

// Safe navigation through optional chain
let isPublic = chatRoom?.settings?.isPublic          // Bool?
let welcomeMsg = chatRoom?.settings?.welcomeMessage  // String?
let participantCount = chatRoom?.participants.count  // Int?

// Using the safely extracted values
if let roomIsPublic = isPublic {
    print("Room is \(roomIsPublic ? "public" : "private")")
}
```

### Best Practices for Optionals

#### 1. Prefer Optional Binding Over Force Unwrapping

```swift
// Good: Safe optional binding
if let message = optionalMessage {
    processMessage(message)
}

// Avoid: Force unwrapping (unless absolutely certain)
// processMessage(optionalMessage!)
```

#### 2. Use Nil-Coalescing for Default Values

```swift
// Good: Provide sensible defaults
let displayName = user.displayName ?? user.username ?? "Unknown"
let messageCount = user.messageCount ?? 0

// Avoid: Verbose nil checking
var name: String
if user.displayName != nil {
    name = user.displayName!
} else if user.username != nil {
    name = user.username!
} else {
    name = "Unknown"
}
```

#### 3. Use Guard Statements for Early Exit

```swift
func sendMessage(to recipient: String?, text: String?) {
    // Guard ensures values exist before proceeding
    guard let recipient = recipient,
          let text = text,
          !text.isEmpty else {
        print("Invalid message parameters")
        return
    }
    
    // recipient and text are guaranteed non-nil here
    actuallysend(message: text, to: recipient)
}
```

### Common Pitfalls - Optionals

**❌ Common Mistakes:**
```swift
// Mistake 1: Force unwrapping without checking
let user: User? = findUser("unknown")
let name = user!.name  // Crashes if user is nil

// Mistake 2: Verbose nil checking instead of optional binding
var displayText: String
if currentUser != nil {
    if currentUser!.displayName != nil {
        displayText = currentUser!.displayName!
    } else {
        displayText = "Anonymous"
    }
} else {
    displayText = "No user"
}

// Mistake 3: Not using nil-coalescing operator
let username: String? = nil
let name: String
if username != nil {
    name = username!
} else {
    name = "Guest"
}

// Mistake 4: Creating optionals unnecessarily
func getUserAge() -> Int? {
    return 25  // Always returns a value, shouldn't be optional
}
```

**✅ Better Approaches:**
```swift
// Safe optional handling
let user: User? = findUser("unknown")
if let user = user {
    let name = user.name  // Safe access
}

// Clean optional binding with chaining
let displayText = currentUser?.displayName ?? "Anonymous"

// Nil-coalescing operator
let username: String? = nil
let name = username ?? "Guest"  // Clean and readable

// Return non-optional when value is always present
func getUserAge() -> Int {
    return 25  // Direct return, no optional needed
}

// Use guard for early exit
func processUser(_ user: User?) {
    guard let user = user else {
        print("No user provided")
        return
    }
    // Work with non-optional user
}
```

---

## 11. Error Handling

### Understanding Swift Error Handling

Swift provides a robust error handling system that makes it explicit when functions can fail and forces you to handle potential errors.

**Key Concepts:**
- **Explicit error propagation**: Functions that can fail are marked with `throws`
- **Compile-time safety**: Must handle errors or explicitly propagate them
- **Recovery-oriented**: Designed to handle and recover from errors
- **Type-safe errors**: Errors conform to the `Error` protocol

### Error Types

#### Creating Custom Errors

```swift
// Define custom error types
enum ChatError: Error {
    case networkUnavailable
    case invalidMessage(String)
    case userNotFound(String)
    case roomFull(currentCount: Int, maxCapacity: Int)
    case authenticationFailed(reason: String)
    case messageTimeout
    case invalidFileFormat(expected: String, actual: String)
}

// Errors with associated values provide context
enum ValidationError: Error {
    case tooShort(minimumLength: Int)
    case tooLong(maximumLength: Int)
    case containsInvalidCharacters([Character])
    case empty
}
```

#### System Errors

```swift
import Foundation

// System errors (like file operations, network requests)
enum FileError: Error {
    case fileNotFound
    case permissionDenied
    case diskFull
    case corruptedData
}
```

### Throwing Functions

Functions that can fail are marked with `throws`:

```swift
// Function that can throw errors
func validateMessage(_ text: String) throws -> String {
    // Check if message is empty
    guard !text.isEmpty else {
        throw ValidationError.empty
    }
    
    // Check message length
    guard text.count >= 1 else {
        throw ValidationError.tooShort(minimumLength: 1)
    }
    
    guard text.count <= 280 else {
        throw ValidationError.tooLong(maximumLength: 280)
    }
    
    // Check for invalid characters
    let invalidChars = text.filter { char in
        // Define invalid characters for your chat app
        return char.isNewline && char != "\n"
    }
    
    if !invalidChars.isEmpty {
        throw ValidationError.containsInvalidCharacters(Array(invalidChars))
    }
    
    return text.trimmingCharacters(in: .whitespacesAndNewlines)
}
```

#### Chat App Throwing Functions

```swift
// Network operations
func sendMessage(_ message: String, to roomID: String) throws -> MessageID {
    // Validate message
    let validatedMessage = try validateMessage(message)
    
    // Check network connectivity
    guard NetworkManager.shared.isConnected else {
        throw ChatError.networkUnavailable
    }
    
    // Check if user exists in room
    guard roomExists(roomID) else {
        throw ChatError.userNotFound(roomID)
    }
    
    // Attempt to send message
    let messageID = try NetworkManager.shared.post(validatedMessage, to: roomID)
    return messageID
}

// File upload with error handling
func uploadFile(at path: String, to chatRoom: String) throws -> String {
    // Check file exists
    guard FileManager.default.fileExists(atPath: path) else {
        throw FileError.fileNotFound
    }
    
    // Check file size
    let attributes = try FileManager.default.attributesOfItem(atPath: path)
    let fileSize = attributes[.size] as! UInt64
    let maxSize: UInt64 = 25_000_000  // 25MB
    
    guard fileSize <= maxSize else {
        throw ChatError.invalidFileFormat(
            expected: "File under 25MB",
            actual: "File is \(fileSize / 1_000_000)MB"
        )
    }
    
    // Upload implementation would go here
    return "uploaded_file_url"
}
```

### Handling Errors with Do-Try-Catch

#### Basic Error Handling

```swift
// Basic do-try-catch structure
do {
    let validMessage = try validateMessage("Hello, world!")
    print("Valid message: \(validMessage)")
} catch {
    print("Validation failed: \(error)")
}
```

#### Specific Error Handling

```swift
func processUserMessage(_ text: String) {
    do {
        let cleanMessage = try validateMessage(text)
        let messageID = try sendMessage(cleanMessage, to: "general")
        print("Message sent successfully with ID: \(messageID)")
        
    } catch ValidationError.empty {
        showAlert("Please enter a message")
        
    } catch ValidationError.tooLong(let maxLength) {
        showAlert("Message too long. Maximum length is \(maxLength) characters.")
        
    } catch ValidationError.containsInvalidCharacters(let chars) {
        showAlert("Message contains invalid characters: \(chars)")
        
    } catch ChatError.networkUnavailable {
        showAlert("No internet connection. Please try again later.")
        
    } catch ChatError.userNotFound(let roomID) {
        showAlert("Room '\(roomID)' not found")
        
    } catch {
        // Catch all other errors
        showAlert("An unexpected error occurred: \(error.localizedDescription)")
    }
}

func showAlert(_ message: String) {
    print("Alert: \(message)")
}
```

#### Pattern Matching in Catch Blocks

```swift
func handleChatError(_ error: Error) {
    switch error {
    case ChatError.networkUnavailable:
        // Retry logic
        scheduleRetry()
        
    case ChatError.roomFull(let current, let max):
        showError("Room is full (\(current)/\(max)). Please try another room.")
        
    case ChatError.invalidMessage(let reason):
        showError("Invalid message: \(reason)")
        
    case let validationError as ValidationError:
        handleValidationError(validationError)
        
    default:
        showError("Unexpected error: \(error)")
    }
}

func handleValidationError(_ error: ValidationError) {
    switch error {
    case .empty:
        focusMessageInput()
    case .tooShort(let min):
        showHint("Message must be at least \(min) characters")
    case .tooLong(let max):
        showCharacterCount(max)
    case .containsInvalidCharacters(let chars):
        highlightInvalidCharacters(chars)
    }
}
```

### Error Propagation

Functions can propagate errors to their callers:

```swift
// Function that propagates errors
func processAndSendMessage(_ text: String) throws {
    // This function doesn't handle errors, it passes them up
    let validMessage = try validateMessage(text)
    let messageID = try sendMessage(validMessage, to: "general")
    
    // Additional processing here
    logMessageSent(messageID)
}

// Caller must handle the errors
func userTappedSendButton(messageText: String) {
    do {
        try processAndSendMessage(messageText)
        clearMessageInput()
        showSuccessAnimation()
    } catch {
        handleMessageError(error)
    }
}
```

### Try Variants

#### Regular Try
```swift
// Must be in do-catch block
do {
    let result = try riskyFunction()
    useResult(result)
} catch {
    handleError(error)
}
```

#### Try? (Optional Try)
```swift
// Converts error to nil
let result = try? riskyFunction()  // Result is optional
if let safeResult = result {
    useResult(safeResult)
} else {
    print("Function failed, but we don't know why")
}
```

#### Try! (Forced Try)
```swift
// Crashes if function throws
let result = try! riskyFunction()  // Use only when certain it won't fail
```

### Converting Errors to Optionals

```swift
// Chat app example: Try to parse user input
let userInput = "123"
let messageID = try? Int(userInput)  // nil if conversion fails

// File operations that might fail
let configData = try? Data(contentsOf: configFileURL)
let userPreferences = try? JSONDecoder().decode(Preferences.self, from: configData!)
```

### Best Practices for Error Handling

#### 1. Use Descriptive Error Types

```swift
// Good: Specific, actionable errors
enum MessageError: Error {
    case exceedsMaxLength(current: Int, maximum: Int)
    case containsSpam(detectedPatterns: [String])
    case userBlocked(by: String, until: Date)
}

// Avoid: Generic, unhelpful errors
enum BadError: Error {
    case error1
    case error2
    case somethingWentWrong
}
```

#### 2. Provide Recovery Information

```swift
// Include information needed for recovery
enum NetworkError: Error {
    case timeout(suggestedRetryDelay: TimeInterval)
    case rateLimited(retryAfter: Date)
    case serverError(code: Int, retryable: Bool)
}
```

#### 3. Handle Errors at the Right Level

```swift
// Handle UI-related errors close to the UI
func sendButtonTapped() {
    do {
        try sendMessage()
        // Update UI for success
    } catch {
        // Show error to user immediately
        showErrorAlert(error)
    }
}

// Handle system errors at service level
class NetworkService {
    func request() throws {
        // Handle network-specific errors here
        // Throw domain-specific errors to callers
    }
}
```

### Common Pitfalls - Error Handling

**❌ Common Mistakes:**
```swift
// Mistake 1: Using try! without proper justification
let data = try! Data(contentsOf: url)  // Could crash if file doesn't exist

// Mistake 2: Swallowing errors with try?
let result = try? complexOperation()  // Silently fails, no error info

// Mistake 3: Generic error types
enum APIError: Error {
    case failed          // No context about what failed
    case error          // Completely unhelpful
}

// Mistake 4: Not propagating errors appropriately
func loadUserData() {
    do {
        let data = try networkCall()
        // Handle success
    } catch {
        print("Error occurred")  // Should probably propagate error
    }
}

// Mistake 5: Catching all errors the same way
do {
    try sendMessage()
} catch {
    showGenericError()  // Different errors need different handling
}
```

**✅ Better Approaches:**
```swift
// Safe error handling with proper checking
if FileManager.default.fileExists(atPath: url.path) {
    let data = try Data(contentsOf: url)
} else {
    // Handle missing file gracefully
}

// Proper error handling with context
do {
    let result = try complexOperation()
    processResult(result)
} catch {
    logError("Complex operation failed: \(error)")
    showUserFriendlyError(for: error)
}

// Descriptive error types
enum APIError: Error {
    case invalidURL(String)
    case networkTimeout(duration: TimeInterval)
    case invalidResponse(statusCode: Int)
    case decodingFailed(underlyingError: Error)
}

// Appropriate error propagation
func loadUserData() throws {
    // Let caller decide how to handle errors
    let data = try networkCall()
    // Process data...
}

// Specific error handling
do {
    try sendMessage()
} catch MessageError.networkUnavailable {
    showOfflineMode()
} catch MessageError.invalidMessage(let reason) {
    showValidationError(reason)
} catch {
    showGenericError()
}
```

---

## 12. Assertions and Preconditions

### Understanding Program Validation

Swift provides three mechanisms for validating program state and assumptions:

1. **Assertions**: Debug-only checks for development
2. **Preconditions**: Checks that run in both debug and release builds
3. **Fatal errors**: Unconditional program termination

### Assertions (Debug Only)

Assertions help catch programming errors during development but are removed in release builds for performance.

#### Basic Assertions

```swift
let userAge = -5

// Basic assertion with message
assert(userAge >= 0, "User age cannot be negative")

// Assertion without custom message
assert(userAge >= 0)

// Conditional compilation - only runs in debug
#if DEBUG
    assert(userAge >= 13, "User must be at least 13 years old")
#endif
```

#### Chat App Assertion Examples

```swift
// Message validation during development
func createMessage(text: String, sender: String) -> ChatMessage {
    assert(!text.isEmpty, "Message text cannot be empty")
    assert(!sender.isEmpty, "Sender ID cannot be empty")
    assert(text.count <= 280, "Message exceeds maximum length")
    
    return ChatMessage(text: text, sender: sender, timestamp: Date())
}

// Array bounds checking
func getUser(at index: Int, from users: [User]) -> User {
    assert(index >= 0, "Index cannot be negative")
    assert(index < users.count, "Index \(index) out of bounds for \(users.count) users")
    
    return users[index]
}

// State validation
func markMessageAsRead(_ messageID: Int) {
    assert(messageID > 0, "Invalid message ID")
    assert(currentUser != nil, "No user logged in")
    assert(isConnectedToServer, "Not connected to server")
    
    // Mark message as read...
}
```

#### Assertion Failure

For code paths that should never execute:

```swift
func processUserAction(_ action: String) {
    switch action {
    case "send":
        sendMessage()
    case "edit":
        editMessage()
    case "delete":
        deleteMessage()
    default:
        assertionFailure("Unknown user action: \(action)")
    }
}

// In enum handling
enum MessageType {
    case text, image, video, audio
}

func processMessage(type: MessageType) {
    switch type {
    case .text:
        processTextMessage()
    case .image:
        processImageMessage()
    case .video, .audio:
        assertionFailure("Video and audio messages not yet implemented")
    }
}
```

### Preconditions (Debug and Release)

Preconditions check for conditions that must be true for your program to continue. Unlike assertions, they run in production builds.

#### When to Use Preconditions

- Validating function parameters
- Checking critical invariants
- Ensuring required resources exist
- Validating external input

```swift
// Function parameter validation
func sendMessage(to roomID: String, text: String) {
    precondition(!roomID.isEmpty, "Room ID cannot be empty")
    precondition(!text.isEmpty, "Message text cannot be empty")
    precondition(text.count <= 280, "Message too long")
    
    // Safe to proceed with validated parameters
    actualSendMessage(to: roomID, text: text)
}

// Array subscript safety
subscript(index: Int) -> ChatMessage {
    precondition(index >= 0 && index < messages.count, 
                "Message index \(index) out of bounds")
    return messages[index]
}
```

#### Chat App Precondition Examples

```swift
class ChatRoom {
    private var participants: [String] = []
    private let maxParticipants: Int
    
    init(maxParticipants: Int) {
        precondition(maxParticipants > 0, "Room must allow at least one participant")
        self.maxParticipants = maxParticipants
    }
    
    func addParticipant(_ userID: String) {
        precondition(!userID.isEmpty, "User ID cannot be empty")
        precondition(participants.count < maxParticipants, 
                    "Room is full (\(maxParticipants) participants)")
        precondition(!participants.contains(userID), 
                    "User \(userID) is already in the room")
        
        participants.append(userID)
    }
    
    func removeParticipant(_ userID: String) {
        precondition(participants.contains(userID), 
                    "User \(userID) is not in the room")
        
        participants.removeAll { $0 == userID }
    }
}

// File handling with preconditions
func loadChatHistory(from fileURL: URL) -> [ChatMessage] {
    precondition(fileURL.isFileURL, "URL must be a file URL")
    precondition(FileManager.default.fileExists(atPath: fileURL.path), 
                "Chat history file does not exist")
    
    // Safe to load file
    let data = try! Data(contentsOf: fileURL)
    return try! JSONDecoder().decode([ChatMessage].self, from: data)
}
```

#### Precondition Failure

For impossible states that should terminate the program:

```swift
func authenticateUser(method: AuthMethod) {
    switch method {
    case .password(let pwd):
        authenticateWithPassword(pwd)
    case .biometric:
        authenticateWithBiometrics()
    case .token(let token):
        authenticateWithToken(token)
    @unknown default:
        preconditionFailure("Unknown authentication method")
    }
}

// Critical configuration validation
func initializeApp() {
    guard let apiKey = getAPIKey() else {
        preconditionFailure("API key not found in configuration")
    }
    
    guard apiKey.count >= 32 else {
        preconditionFailure("Invalid API key format")
    }
    
    // App can safely initialize
}
```

### Fatal Errors (Always Active)

Fatal errors unconditionally terminate the program and are always active:

```swift
// Unimplemented functionality
func processPayment() {
    fatalError("Payment processing not implemented in this version")
}

// Critical system failures
func initializeDatabase() {
    guard let dbPath = getDatabasePath() else {
        fatalError("Cannot locate database file")
    }
    
    do {
        try openDatabase(at: dbPath)
    } catch {
        fatalError("Failed to open database: \(error)")
    }
}

// Abstract method pattern
class NetworkManager {
    func sendRequest() {
        fatalError("Subclasses must implement sendRequest()")
    }
}
```

### When to Use Each Type

#### Use Assertions When:
- Checking assumptions during development
- Validating logic that should never fail
- Testing internal consistency
- Debug-only performance is acceptable

```swift
// Development assumptions
assert(messages.allSatisfy { $0.timestamp > 0 }, "All messages should have valid timestamps")
assert(users.count <= maxUsers, "User count should never exceed maximum")
```

#### Use Preconditions When:
- Validating function parameters
- Checking critical invariants in production
- Ensuring program safety with external input
- Conditions that could fail due to user error

```swift
// Production safety checks
precondition(userAge >= 13, "User must be at least 13 years old")
precondition(FileManager.default.fileExists(atPath: configPath), "Config file required")
```

#### Use Fatal Errors When:
- Unrecoverable errors occur
- Required functionality is not implemented
- Critical system resources are unavailable
- The program cannot safely continue

```swift
// Unrecoverable situations
fatalError("Out of memory")
fatalError("Required system framework not available")
```

### Best Practices

#### 1. Provide Helpful Messages

```swift
// Good: Descriptive messages
assert(index < array.count, "Index \(index) out of bounds for array of size \(array.count)")
precondition(!username.isEmpty, "Username cannot be empty")

// Avoid: Vague messages
assert(index < array.count, "Bad index")
precondition(!username.isEmpty, "Invalid input")
```

#### 2. Check at the Right Level

```swift
// Good: Check parameters at function entry
func divide(_ a: Double, by b: Double) -> Double {
    precondition(b != 0, "Cannot divide by zero")
    return a / b
}

// Good: Check invariants after state changes
mutating func addMessage(_ message: ChatMessage) {
    messages.append(message)
    assert(messages.count <= maxMessages, "Message history exceeds maximum")
}
```

#### 3. Use Appropriate Severity

```swift
// Assertion: Development check
assert(cacheSize <= maxCacheSize, "Cache size optimization needed")

// Precondition: Production safety
precondition(userHasPermission, "User lacks required permissions")

// Fatal error: Cannot continue
guard let criticalResource = loadCriticalResource() else {
    fatalError("Cannot load required resource")
}
```

### Common Pitfalls - Assertions and Preconditions

**❌ Common Mistakes:**
```swift
// Mistake 1: Using assertions for user input validation
func setUserAge(_ age: Int) {
    assert(age >= 0, "Age must be positive")  // Should be precondition
    self.age = age
}

// Mistake 2: Vague or unhelpful messages
assert(x > 0, "Bad value")  // What is x? Why is it bad?
precondition(data != nil, "Error")  // Not descriptive

// Mistake 3: Using fatalError for recoverable situations
func loadUserPreferences() {
    guard let data = try? Data(contentsOf: prefsURL) else {
        fatalError("Cannot load preferences")  // Too harsh, should handle gracefully
    }
}

// Mistake 4: Not using assertions during development
func processMessage(_ text: String) {
    // Should assert assumptions during development
    // assert(!text.isEmpty, "Message text should not be empty")
    let words = text.split(separator: " ")
    return words.count  // Could crash if text is empty
}
```

**✅ Better Approaches:**
```swift
// Use preconditions for runtime validation
func setUserAge(_ age: Int) {
    precondition(age >= 0, "User age cannot be negative")
    self.age = age
}

// Provide specific, helpful messages
assert(messageIndex < messages.count, 
       "Message index \(messageIndex) out of bounds for \(messages.count) messages")
precondition(!username.isEmpty, "Username is required for account creation")

// Handle recoverable errors gracefully
func loadUserPreferences() -> UserPreferences {
    guard let data = try? Data(contentsOf: prefsURL) else {
        return UserPreferences.default  // Graceful fallback
    }
    return try! JSONDecoder().decode(UserPreferences.self, from: data)
}

// Use assertions to catch development bugs
func processMessage(_ text: String) -> Int {
    assert(!text.isEmpty, "Message text should not be empty - check caller logic")
    let words = text.split(separator: " ")
    return words.count
}
```

---

## Quick Reference - Part 3

### Tuples
```swift
let point = (x: 10, y: 20)          // Named tuple
let (x, y) = point                  // Decomposition
let status = (200, "OK")            // Mixed types
func getCoords() -> (Int, Int) { }  // Function return
```

### Optionals
```swift
var name: String?                   // Optional declaration
if let name = name { }              // Optional binding
let display = name ?? "Anonymous"   // Nil coalescing
let forced = name!                  // Force unwrap (careful!)
let chained = user?.profile?.name   // Optional chaining
```

### Error Handling
```swift
enum MyError: Error { case failed }    // Custom error
func risky() throws { }                 // Throwing function
do { try risky() } catch { }           // Handle errors
let optional = try? risky()            // Convert to optional
let forced = try! risky()              // Force try (careful!)
```

### Assertions & Preconditions
```swift
assert(index >= 0, "Index negative")           // Debug only
precondition(age > 0, "Invalid age")          // Always checked
fatalError("Not implemented")                 // Always crashes
assertionFailure("Shouldn't reach here")     // Debug failure
```

---

## Summary - Part 3

In Part 3, we covered advanced Swift concepts essential for robust chat applications:

### Key Concepts Mastered:

1. **Tuples**: Temporary grouping of related values with type safety
2. **Optionals**: Safe handling of values that might be absent
3. **Error Handling**: Explicit, recoverable error management
4. **Assertions & Preconditions**: Program validation and safety checks

### Best Practices Learned:

- Use tuples for short-term data grouping, structs for persistent data
- Prefer optional binding over force unwrapping
- Handle errors at the appropriate level in your app
- Use assertions for development, preconditions for production safety

### Chat App Applications:

- Message validation and processing
- User state management
- Network error handling
- Data integrity checking

**Next Steps**: Practice these concepts by building a simple chat message system that incorporates optionals for user data, error handling for network operations, and proper validation throughout.

---

## Complete Study Guide Summary

You now have a comprehensive understanding of Swift fundamentals:

**Part 1**: Constants, Variables, Type Annotations, Naming, Comments
**Part 2**: Data Types, Type Safety, Numeric Conversion, Type Aliases  
**Part 3**: Tuples, Optionals, Error Handling, Assertions

These fundamentals form the foundation for building any Swift application, from simple chat apps to complex iOS applications. Continue practicing with real projects to solidify these concepts!