# 📱 Swift Day 2 Study Guide - Part 2 (Chat App Edition)

> 🎯 **Learning Objective**: Master functions, closures, and enumerations for modular chat application architecture

Advanced Swift fundamentals: Functions, Closures, and Enumerations for robust, scalable chat application development with clean code organization.

## 📚 Table of Contents - Day 2 Part 2
1. [Functions Fundamentals](#1-functions-fundamentals) - Code organization
2. [Function Parameters and Arguments](#2-function-parameters-and-arguments) - Input handling
3. [Function Return Values](#3-function-return-values) - Output management  
4. [Function Types](#4-function-types) - Functions as values
5. [Closures](#5-closures) - Inline functions
6. [Closure Expressions](#6-closure-expressions) - Compact syntax
7. [Enumerations](#7-enumerations) - Custom types
8. [Enum Associated Values](#8-enum-associated-values) - Rich data modeling

---

> 💡 **Advanced Concepts**: Functions and closures are fundamental to modern Swift development

## 1. Functions Fundamentals

### Understanding Functions

Functions are self-contained chunks of code that perform specific tasks. They're fundamental building blocks that promote code reuse, organization, and maintainability.

**Key Concepts:**
- **Encapsulation**: Group related code together
- **Reusability**: Write once, use many times
- **Parameters**: Input values that customize function behavior
- **Return Values**: Output that functions can provide
- **Function Types**: Functions are first-class types in Swift

### Basic Function Syntax

```swift
func functionName(parameterName: ParameterType) -> ReturnType {
    // Function body
    return someValue
}

// Chat app examples
func sendMessage() {
    print("Message sent!")
}

func getUserCount() -> Int {
    return activeUsers.count
}

func validateUsername(_ username: String) -> Bool {
    return username.count >= 3 && username.count <= 20
}
```

### Functions Without Parameters

```swift
// Functions with no parameters
func showWelcomeMessage() {
    print("Welcome to ChatApp!")
}

func getCurrentTimestamp() -> Double {
    return Date().timeIntervalSince1970
}

func isServerOnline() -> Bool {
    // Simulate server check
    return true
}

// Chat app examples
func clearMessageHistory() {
    messageHistory.removeAll()
    print("Message history cleared")
}

func getDefaultChatRoom() -> String {
    return "general"
}
```

### Functions Without Return Values

```swift
// Void return type (can be omitted)
func logMessage(_ message: String) -> Void {
    print("LOG: \(message)")
}

// Equivalent (Void return type omitted)
func displayNotification(_ text: String) {
    print("🔔 \(text)")
}

// Chat app examples
func markMessageAsRead(_ messageID: Int) {
    // Update message status in database
    print("Message \(messageID) marked as read")
}

func updateUserStatus(to status: String) {
    print("User status updated to: \(status)")
}
```

---

## 2. Function Parameters and Arguments

### Parameter Labels and Argument Labels

Swift functions can have both external argument labels (for clarity at call site) and internal parameter names (for use within function).

```swift
// External argument label and internal parameter name
func sendMessage(to recipient: String, with content: String) {
    print("Sending '\(content)' to \(recipient)")
}

// Function call uses external labels
sendMessage(to: "alice", with: "Hello there!")

// Chat app examples
func addUser(named username: String, toRoom roomName: String) {
    print("Adding \(username) to \(roomName)")
}

func updateMessage(withID messageID: Int, newContent content: String) {
    print("Updating message \(messageID) with new content")
}

// Call sites are clear and readable
addUser(named: "bob", toRoom: "general")
updateMessage(withID: 123, newContent: "Updated message text")
```

### Omitting Argument Labels

```swift
// Use underscore to omit external argument label
func processMessage(_ message: String) {
    print("Processing: \(message)")
}

func calculateScore(_ correct: Int, _ total: Int) -> Double {
    return Double(correct) / Double(total) * 100.0
}

// Function calls without labels
processMessage("Hello world")
let score = calculateScore(8, 10)  // 80.0

// Chat app examples
func broadcast(_ message: String) {
    print("Broadcasting: \(message)")
}

func hash(_ password: String) -> String {
    // Simplified hashing
    return "hashed_\(password)"
}
```

### Default Parameter Values

```swift
// Parameters with default values
func createChatRoom(name: String, isPublic: Bool = true, maxUsers: Int = 100) {
    print("Created room '\(name)' - Public: \(isPublic), Max: \(maxUsers)")
}

// Various ways to call the function
createChatRoom(name: "general")                           // Uses all defaults
createChatRoom(name: "private", isPublic: false)          // Custom privacy
createChatRoom(name: "large", maxUsers: 500)              // Custom max users
createChatRoom(name: "custom", isPublic: false, maxUsers: 50)  // All custom

// Chat app examples
func sendNotification(to userID: String, 
                     message: String, 
                     priority: String = "normal",
                     sound: Bool = true) {
    print("Notification to \(userID): \(message) [Priority: \(priority), Sound: \(sound)]")
}

func joinRoom(_ roomName: String, 
              as username: String,
              withPassword password: String? = nil) {
    if let pwd = password {
        print("\(username) joining \(roomName) with password")
    } else {
        print("\(username) joining public room \(roomName)")
    }
}
```

### Variadic Parameters

```swift
// Variadic parameters accept zero or more values
func broadcastMessage(to users: String...) {
    for user in users {
        print("Sending message to \(user)")
    }
}

// Function calls with varying numbers of arguments
broadcastMessage(to: "alice")
broadcastMessage(to: "alice", "bob", "charlie")
broadcastMessage(to: "alice", "bob", "charlie", "dave", "eve")

// Chat app examples
func logEvent(_ event: String, details: String...) {
    print("EVENT: \(event)")
    for detail in details {
        print("  - \(detail)")
    }
}

func createGroup(name: String, members: String...) -> [String: [String]] {
    return [name: Array(members)]
}

// Usage
logEvent("User Login", details: "IP: 192.168.1.1", "Device: iPhone", "Time: 14:30")
let group = createGroup(name: "Developers", members: "alice", "bob", "charlie")
```

### In-Out Parameters

```swift
// In-out parameters allow functions to modify arguments
func incrementMessageCount(_ count: inout Int) {
    count += 1
}

func updateUserStatus(_ status: inout String, to newStatus: String) {
    status = newStatus
}

// Usage requires & prefix
var messageCount = 5
incrementMessageCount(&messageCount)
print(messageCount)  // 6

var userStatus = "offline"
updateUserStatus(&userStatus, to: "online")
print(userStatus)  // "online"

// Chat app examples
func addMessageToHistory(_ history: inout [String], message: String) {
    history.append(message)
    
    // Keep only last 100 messages
    if history.count > 100 {
        history.removeFirst()
    }
}

func toggleNotificationSetting(_ settings: inout [String: Bool], 
                             for key: String) {
    settings[key] = !(settings[key] ?? false)
}

// Usage
var chatHistory: [String] = []
addMessageToHistory(&chatHistory, message: "Hello!")

var notifications = ["sound": true, "vibration": false]
toggleNotificationSetting(&notifications, for: "sound")
```

---

## 3. Function Return Values

### Single Return Values

```swift
// Functions returning single values
func generateMessageID() -> Int {
    return Int.random(in: 1000...9999)
}

func formatTimestamp(_ timestamp: Double) -> String {
    let date = Date(timeIntervalSince1970: timestamp)
    let formatter = DateFormatter()
    formatter.timeStyle = .short
    return formatter.string(from: date)
}

// Chat app examples
func calculateMessageLength(_ message: String) -> Int {
    return message.count
}

func getUserRole(for userID: String) -> String {
    // Simulate database lookup
    let roles = ["alice": "admin", "bob": "user", "charlie": "moderator"]
    return roles[userID] ?? "guest"
}

func isValidUsername(_ username: String) -> Bool {
    let validCharacters = CharacterSet.alphanumerics.union(CharacterSet(charactersIn: "_-"))
    return username.count >= 3 
        && username.count <= 20 
        && username.rangeOfCharacter(from: validCharacters.inverted) == nil
}
```

### Multiple Return Values (Tuples)

```swift
// Return tuples for multiple related values
func getMessageStats() -> (total: Int, unread: Int, sent: Int) {
    return (total: 150, unread: 5, sent: 145)
}

func parseMessage(_ message: String) -> (sender: String, content: String, timestamp: Double) {
    // Simplified parsing
    let components = message.components(separatedBy: "|")
    let sender = components[0]
    let content = components[1]
    let timestamp = Double(components[2]) ?? 0.0
    return (sender, content, timestamp)
}

// Usage
let stats = getMessageStats()
print("Total: \(stats.total), Unread: \(stats.unread)")

let (sender, content, time) = parseMessage("alice|Hello world|1634567890")
print("\(sender) sent '\(content)' at \(time)")

// Chat app examples
func validateLoginCredentials(_ username: String, _ password: String) 
    -> (isValid: Bool, errorMessage: String?, userRole: String?) {
    
    if username.isEmpty {
        return (false, "Username cannot be empty", nil)
    }
    
    if password.count < 6 {
        return (false, "Password must be at least 6 characters", nil)
    }
    
    // Simulate authentication
    if username == "admin" && password == "secret123" {
        return (true, nil, "admin")
    } else if username == "user" && password == "password" {
        return (true, nil, "user")
    } else {
        return (false, "Invalid credentials", nil)
    }
}
```

### Optional Return Values

```swift
// Functions that might not return a value
func findUser(byID userID: String) -> String? {
    let users = ["123": "alice", "456": "bob", "789": "charlie"]
    return users[userID]
}

func getFirstUnreadMessage() -> String? {
    let unreadMessages = ["Hello", "How are you?", "Goodbye"]
    return unreadMessages.first
}

// Usage with optional binding
if let username = findUser(byID: "123") {
    print("Found user: \(username)")
} else {
    print("User not found")
}

// Chat app examples
func loadChatHistory(for roomID: String) -> [String]? {
    // Simulate loading from database
    let histories = [
        "general": ["Welcome!", "Hello everyone", "How's it going?"],
        "random": ["Random message 1", "Random message 2"]
    ]
    return histories[roomID]
}

func findMentions(in message: String) -> [String]? {
    let mentionPattern = "@[\\w]+"
    let regex = try? NSRegularExpression(pattern: mentionPattern)
    let matches = regex?.matches(in: message, range: NSRange(message.startIndex..., in: message))
    
    guard let matches = matches, !matches.isEmpty else {
        return nil
    }
    
    let mentions = matches.compactMap { match in
        String(message[Range(match.range, in: message)!])
    }
    
    return mentions.isEmpty ? nil : mentions
}
```

### Early Return and Guard Statements

```swift
// Using guard for early return
func processUserMessage(_ message: String?, from userID: String?) -> Bool {
    guard let message = message,
          let userID = userID,
          !message.isEmpty else {
        print("Invalid message or user ID")
        return false
    }
    
    guard !isBanned(userID: userID) else {
        print("User \(userID) is banned")
        return false
    }
    
    guard message.count <= 500 else {
        print("Message too long")
        return false
    }
    
    // All validations passed
    deliverMessage(message, from: userID)
    return true
}

// Multiple guard statements for complex validation
func authenticateAndJoinRoom(username: String?, 
                           password: String?, 
                           roomName: String?) -> String? {
    
    guard let username = username,
          let password = password,
          let roomName = roomName else {
        return "Missing required parameters"
    }
    
    guard isValidUsername(username) else {
        return "Invalid username format"
    }
    
    guard verifyPassword(password, for: username) else {
        return "Authentication failed"
    }
    
    guard roomExists(roomName) else {
        return "Room does not exist"
    }
    
    guard !isRoomFull(roomName) else {
        return "Room is full"
    }
    
    // All checks passed
    addUserToRoom(username, roomName)
    return nil  // Success (no error message)
}
```

---

## 4. Function Types

### Understanding Function Types

In Swift, functions are first-class types, meaning they can be assigned to variables, passed as parameters, and returned from other functions.

```swift
// Function type syntax: (ParameterTypes) -> ReturnType
let messageValidator: (String) -> Bool = { message in
    return message.count > 0 && message.count <= 280
}

let messageFormatter: (String, String) -> String = { sender, content in
    return "[\(sender)]: \(content)"
}

// Chat app examples
typealias MessageHandler = (String, String) -> Void
typealias UserValidator = (String) -> Bool
typealias MessageFilter = (String) -> Bool

let onMessageReceived: MessageHandler = { sender, message in
    print("Message from \(sender): \(message)")
}

let isValidUser: UserValidator = { username in
    return username.count >= 3 && !username.contains(" ")
}
```

### Functions as Parameters

```swift
// Functions that accept other functions as parameters
func processMessages(_ messages: [String], 
                    using processor: (String) -> String) -> [String] {
    return messages.map(processor)
}

func filterUsers(_ users: [String], 
                matching criteria: (String) -> Bool) -> [String] {
    return users.filter(criteria)
}

// Usage
let messages = ["hello", "world", "swift"]
let uppercased = processMessages(messages) { $0.uppercased() }
// Result: ["HELLO", "WORLD", "SWIFT"]

let users = ["alice", "bob", "a", "charlie"]
let validUsers = filterUsers(users) { $0.count > 2 }
// Result: ["alice", "bob", "charlie"]

// Chat app examples
func broadcastMessage(_ message: String, 
                     to users: [String],
                     using sender: (String, String) -> Bool) {
    for user in users {
        let success = sender(user, message)
        if !success {
            print("Failed to send message to \(user)")
        }
    }
}

func validateInput(_ input: String, 
                  with validators: [(String) -> Bool]) -> Bool {
    return validators.allSatisfy { validator in
        validator(input)
    }
}

// Usage
let usernameValidators: [(String) -> Bool] = [
    { $0.count >= 3 },
    { $0.count <= 20 },
    { !$0.contains(" ") },
    { $0.rangeOfCharacter(from: CharacterSet.letters) != nil }
]

let isValid = validateInput("alice123", with: usernameValidators)
```

### Functions as Return Values

```swift
// Functions that return other functions
func makeMessageValidator(maxLength: Int) -> (String) -> Bool {
    return { message in
        return message.count <= maxLength && !message.isEmpty
    }
}

func createRoleChecker(for role: String) -> (String) -> Bool {
    let userRoles = ["alice": "admin", "bob": "user", "charlie": "moderator"]
    
    return { username in
        return userRoles[username] == role
    }
}

// Usage
let shortMessageValidator = makeMessageValidator(maxLength: 50)
let isShortMessage = shortMessageValidator("Hello!")  // true

let isAdmin = createRoleChecker(for: "admin")
let aliceIsAdmin = isAdmin("alice")  // true

// Chat app examples
func makeRateLimiter(maxMessages: Int, perSeconds: TimeInterval) -> (String) -> Bool {
    var userMessageCounts: [String: (count: Int, lastReset: Date)] = [:]
    
    return { userID in
        let now = Date()
        
        if let userData = userMessageCounts[userID] {
            let timeDiff = now.timeIntervalSince(userData.lastReset)
            
            if timeDiff >= perSeconds {
                // Reset counter
                userMessageCounts[userID] = (count: 1, lastReset: now)
                return true
            } else if userData.count < maxMessages {
                // Increment counter
                userMessageCounts[userID] = (count: userData.count + 1, lastReset: userData.lastReset)
                return true
            } else {
                // Rate limited
                return false
            }
        } else {
            // First message from this user
            userMessageCounts[userID] = (count: 1, lastReset: now)
            return true
        }
    }
}

let canSendMessage = makeRateLimiter(maxMessages: 10, perSeconds: 60.0)
```

---

## 5. Closures

### Understanding Closures

Closures are self-contained blocks of functionality that can be passed around and used in your code. They're similar to functions but with more concise syntax.

**Types of Closures:**
- **Global functions**: Have a name but don't capture values
- **Nested functions**: Have a name and can capture values from their enclosing function
- **Closure expressions**: Unnamed closures that can capture values

### Basic Closure Syntax

```swift
// Full closure syntax
let greeting = { (name: String) -> String in
    return "Hello, \(name)!"
}

// Usage
let message = greeting("Alice")  // "Hello, Alice!"

// Chat app examples
let messageCounter = { (messages: [String]) -> Int in
    return messages.count
}

let timestampFormatter = { (timestamp: Double) -> String in
    let date = Date(timeIntervalSince1970: timestamp)
    return DateFormatter.localizedString(from: date, dateStyle: .none, timeStyle: .short)
}

let userMentionExtractor = { (message: String) -> [String] in
    let words = message.components(separatedBy: " ")
    return words.filter { $0.hasPrefix("@") }
}
```

### Capturing Values

```swift
// Closures can capture values from surrounding context
func makeCounter() -> () -> Int {
    var count = 0
    
    return {
        count += 1
        return count
    }
}

let counter1 = makeCounter()
let counter2 = makeCounter()

print(counter1())  // 1
print(counter1())  // 2
print(counter2())  // 1 (separate counter)

// Chat app examples
func makeMessageLogger(for roomName: String) -> (String) -> Void {
    var messageCount = 0
    
    return { message in
        messageCount += 1
        print("[\(roomName)] Message #\(messageCount): \(message)")
    }
}

let generalLogger = makeMessageLogger(for: "general")
generalLogger("Hello everyone!")  // [general] Message #1: Hello everyone!
generalLogger("How's it going?")  // [general] Message #2: How's it going?

func createUserSession(username: String) -> (String) -> Void {
    var sessionStartTime = Date()
    var messagesSent = 0
    
    return { action in
        switch action {
        case "message":
            messagesSent += 1
        case "status":
            let duration = Date().timeIntervalSince(sessionStartTime)
            print("\(username): \(messagesSent) messages in \(Int(duration))s")
        case "reset":
            sessionStartTime = Date()
            messagesSent = 0
        default:
            break
        }
    }
}
```

---

## 6. Closure Expressions

### Trailing Closure Syntax

```swift
// When closure is the last parameter, use trailing closure syntax
let numbers = [1, 2, 3, 4, 5]

// Regular syntax
let doubled = numbers.map({ number in number * 2 })

// Trailing closure syntax
let tripled = numbers.map { number in number * 3 }

// Chat app examples
let messages = ["Hello", "Hi there", "How are you?"]

// Get message lengths
let lengths = messages.map { message in
    message.count
}

// Filter long messages
let longMessages = messages.filter { message in
    message.count > 5
}

// Process messages
messages.forEach { message in
    print("Processing: \(message)")
}
```

### Shorthand Argument Names

```swift
// Swift provides automatic argument names: $0, $1, $2, etc.
let numbers = [1, 2, 3, 4, 5]

// Using shorthand argument names
let squared = numbers.map { $0 * $0 }
let filtered = numbers.filter { $0 > 2 }
let sum = numbers.reduce(0) { $0 + $1 }

// Chat app examples
let usernames = ["alice", "bob", "charlie", "dave"]

let shortNames = usernames.filter { $0.count <= 4 }
let uppercased = usernames.map { $0.uppercased() }
let concatenated = usernames.reduce("") { $0 + $1 + " " }

// More complex examples
let messageRatings = [4.5, 3.2, 5.0, 2.8, 4.1]
let goodRatings = messageRatings.filter { $0 >= 4.0 }
let averageRating = messageRatings.reduce(0.0) { $0 + $1 } / Double(messageRatings.count)
```

### Operator Methods

```swift
// For simple operations, you can use operator methods directly
let numbers = [1, 2, 3, 4, 5]
let sum = numbers.reduce(0, +)        // Same as: reduce(0) { $0 + $1 }
let product = numbers.reduce(1, *)    // Same as: reduce(1) { $0 * $1 }

let strings = ["Hello", " ", "World"]
let combined = strings.reduce("", +)  // "Hello World"

// Chat app examples
let messageLengths = [5, 12, 8, 15]
let totalCharacters = messageLengths.reduce(0, +)
let maxLength = messageLengths.reduce(0, max)
let minLength = messageLengths.reduce(Int.max, min)
```

### Complex Closure Examples

```swift
// Sorting with closures
struct ChatMessage {
    let id: Int
    let content: String
    let timestamp: Double
    let sender: String
}

let messages = [
    ChatMessage(id: 1, content: "Hello", timestamp: 1634567890, sender: "alice"),
    ChatMessage(id: 2, content: "Hi there", timestamp: 1634567850, sender: "bob"),
    ChatMessage(id: 3, content: "How are you?", timestamp: 1634567920, sender: "charlie")
]

// Sort by timestamp
let sortedByTime = messages.sorted { $0.timestamp < $1.timestamp }

// Sort by sender name, then by timestamp
let sortedBySenderThenTime = messages.sorted { msg1, msg2 in
    if msg1.sender != msg2.sender {
        return msg1.sender < msg2.sender
    }
    return msg1.timestamp < msg2.timestamp
}

// Group messages by sender
let messagesBySender = Dictionary(grouping: messages) { $0.sender }

// Find messages containing specific text
func findMessages(containing text: String, in messages: [ChatMessage]) -> [ChatMessage] {
    return messages.filter { message in
        message.content.localizedCaseInsensitiveContains(text)
    }
}

// Transform messages for display
let displayMessages = messages.map { message in
    let date = Date(timeIntervalSince1970: message.timestamp)
    let formatter = DateFormatter()
    formatter.timeStyle = .short
    let timeString = formatter.string(from: date)
    
    return "\(timeString) - \(message.sender): \(message.content)"
}
```

### Escaping Closures

```swift
// Escaping closures outlive the function that calls them
var completionHandlers: [() -> Void] = []

func processMessageAsync(completion: @escaping () -> Void) {
    // Store closure to call later
    completionHandlers.append(completion)
    
    // Simulate async work
    DispatchQueue.global().async {
        // Do work...
        DispatchQueue.main.async {
            completion()
        }
    }
}

// Chat app examples
typealias MessageSentCallback = (Bool, String?) -> Void
var pendingCallbacks: [MessageSentCallback] = []

func sendMessageToServer(_ message: String, 
                        completion: @escaping MessageSentCallback) {
    // Store callback for when server responds
    pendingCallbacks.append(completion)
    
    // Simulate network request
    DispatchQueue.global().asyncAfter(deadline: .now() + 1.0) {
        let success = Bool.random()
        let error = success ? nil : "Network error"
        
        DispatchQueue.main.async {
            completion(success, error)
        }
    }
}

// Autoclosures (automatically wrap expressions in closures)
func logMessage(_ message: String, 
               file: String = #file, 
               function: String = #function,
               line: Int = #line) {
    print("[\(file):\(line)] \(function): \(message)")
}

// Custom assertion function
func assert(_ condition: @autoclosure () -> Bool, 
           _ message: @autoclosure () -> String = "") {
    if !condition() {
        print("Assertion failed: \(message())")
    }
}
```

### Common Pitfalls - Functions and Closures

**❌ Common Mistakes:**
```swift
// Mistake 1: Strong reference cycles with closures
class ChatRoom {
    let name: String
    var onMessageReceived: ((String) -> Void)?
    
    init(name: String) {
        self.name = name
        
        // Creates strong reference cycle!
        self.onMessageReceived = { message in
            self.processMessage(message)  // self captured strongly
        }
    }
    
    func processMessage(_ message: String) {
        print("Processing in \(name): \(message)")
    }
}

// Mistake 2: Modifying array while iterating with closure
var messages = ["msg1", "msg2", "msg3"]
messages.forEach { message in
    if message == "msg2" {
        messages.removeAll { $0 == "msg2" }  // Dangerous!
    }
}

// Mistake 3: Not handling async closure completion
func sendMessage(_ text: String, completion: @escaping (Bool) -> Void) {
    // Forgot to call completion in error case
    guard !text.isEmpty else {
        return  // completion never called!
    }
    
    // Send message...
    completion(true)
}

// Mistake 4: Confusing capture semantics
var counter = 0
let incrementers = (1...3).map { _ in
    return { counter += 1 }  // All closures share same counter
}
```

**✅ Better Approaches:**
```swift
// Use weak self to avoid reference cycles
class ChatRoom {
    let name: String
    var onMessageReceived: ((String) -> Void)?
    
    init(name: String) {
        self.name = name
        
        // Weak capture avoids cycle
        self.onMessageReceived = { [weak self] message in
            self?.processMessage(message)
        }
    }
    
    func processMessage(_ message: String) {
        print("Processing in \(name): \(message)")
    }
}

// Create new array instead of modifying during iteration
var messages = ["msg1", "msg2", "msg3"]
messages = messages.filter { $0 != "msg2" }

// Always call completion handler
func sendMessage(_ text: String, completion: @escaping (Bool) -> Void) {
    guard !text.isEmpty else {
        completion(false)  // Call completion with failure
        return
    }
    
    // Send message...
    completion(true)
}

// Capture value semantics when needed
var counter = 0
let incrementers = (1...3).map { _ in
    var localCounter = counter  // Capture current value
    return { localCounter += 1; return localCounter }
}
```

---

## 7. Enumerations

### Understanding Enumerations

Enumerations define a common type for a group of related values, enabling type-safe work with those values in your code.

**Key Features:**
- **Type Safety**: Prevents invalid values
- **Pattern Matching**: Excellent with switch statements
- **Associated Values**: Can carry additional data
- **Raw Values**: Can have underlying values
- **Methods and Properties**: Can define custom behavior

### Basic Enumeration Syntax

```swift
// Simple enumeration
enum ConnectionStatus {
    case connected
    case connecting
    case disconnected
    case error
}

// Usage
let currentStatus = ConnectionStatus.connected
let status: ConnectionStatus = .disconnected  // Type can be inferred

// Chat app examples
enum MessageType {
    case text
    case image
    case video
    case audio
    case file
}

enum UserRole {
    case guest
    case user
    case moderator
    case admin
}

enum ChatRoomType {
    case publicRoom
    case privateRoom
    case directMessage
    case group
}
```

### Enumerations with Switch Statements

```swift
// Enums work perfectly with switch statements
func handleConnectionStatus(_ status: ConnectionStatus) {
    switch status {
    case .connected:
        print("Chat is ready")
    case .connecting:
        print("Establishing connection...")
    case .disconnected:
        print("Not connected to chat")
    case .error:
        print("Connection error occurred")
    }
}

// Chat app examples
func processMessage(of type: MessageType) {
    switch type {
    case .text:
        print("Processing text message")
    case .image:
        print("Loading image...")
    case .video:
        print("Buffering video...")
    case .audio:
        print("Playing audio...")
    case .file:
        print("Downloading file...")
    }
}

func getPermissions(for role: UserRole) -> [String] {
    switch role {
    case .guest:
        return ["read"]
    case .user:
        return ["read", "write"]
    case .moderator:
        return ["read", "write", "moderate"]
    case .admin:
        return ["read", "write", "moderate", "admin"]
    }
}
```

### Raw Values

```swift
// Enumerations with raw values
enum HTTPStatusCode: Int {
    case ok = 200
    case notFound = 404
    case internalServerError = 500
}

enum Priority: String {
    case low = "low"
    case medium = "medium"
    case high = "high"
    case urgent = "urgent"
}

// Access raw values
let okCode = HTTPStatusCode.ok.rawValue  // 200
let highPriority = Priority.high.rawValue  // "high"

// Initialize from raw values
let status = HTTPStatusCode(rawValue: 404)  // Optional(.notFound)
let priority = Priority(rawValue: "low")    // Optional(.low)

// Chat app examples
enum MessagePriority: Int {
    case normal = 0
    case important = 1
    case urgent = 2
    case system = 3
}

enum NotificationType: String {
    case message = "message"
    case mention = "mention"
    case reaction = "reaction"
    case systemAlert = "system_alert"
}

// Usage with raw values
func sendNotification(type: NotificationType, content: String) {
    print("Sending \(type.rawValue) notification: \(content)")
}

func getPriorityLevel(_ priority: MessagePriority) -> String {
    switch priority.rawValue {
    case 0...1:
        return "Standard"
    case 2:
        return "High"
    case 3:
        return "Critical"
    default:
        return "Unknown"
    }
}
```

### Implicit Raw Values

```swift
// Swift can assign raw values automatically
enum Planet: Int {
    case mercury = 1, venus, earth, mars, jupiter, saturn, uranus, neptune
    // venus = 2, earth = 3, mars = 4, etc.
}

enum Direction: String {
    case north, south, east, west
    // north = "north", south = "south", etc.
}

// Chat app examples
enum DayOfWeek: Int {
    case sunday = 1, monday, tuesday, wednesday, thursday, friday, saturday
}

enum ServerRegion: String {
    case usEast, usWest, europe, asia, australia
    // usEast = "usEast", usWest = "usWest", etc.
}

// Custom raw value behavior
enum Weekday: String {
    case monday = "Mon"
    case tuesday = "Tue"
    case wednesday = "Wed"
    case thursday = "Thu"
    case friday = "Fri"
}
```

---

## 8. Enum Associated Values

### Understanding Associated Values

Associated values allow enums to store additional information along with each case, making them incredibly powerful for modeling complex data.

```swift
// Enum with associated values
enum NetworkResponse {
    case success(data: Data)
    case failure(error: String, code: Int)
    case loading(progress: Double)
}

// Different cases can have different associated value types
enum MediaContent {
    case text(String)
    case image(url: String, size: CGSize)
    case video(url: String, duration: TimeInterval, thumbnail: String)
    case audio(url: String, duration: TimeInterval)
}

// Chat app examples
enum ChatMessage {
    case text(content: String, timestamp: Date)
    case image(url: String, caption: String?, timestamp: Date)
    case file(name: String, url: String, size: Int, timestamp: Date)
    case system(message: String, timestamp: Date)
}

enum UserAction {
    case login(username: String, timestamp: Date)
    case logout(timestamp: Date)
    case sendMessage(content: String, to: String, timestamp: Date)
    case joinRoom(roomName: String, timestamp: Date)
    case leaveRoom(roomName: String, timestamp: Date)
}
```

### Pattern Matching with Associated Values

```swift
// Extract associated values with switch statements
func handleNetworkResponse(_ response: NetworkResponse) {
    switch response {
    case .success(let data):
        print("Received \(data.count) bytes")
    case .failure(let error, let code):
        print("Error \(code): \(error)")
    case .loading(let progress):
        print("Loading: \(Int(progress * 100))%")
    }
}

// Chat app examples
func displayMessage(_ message: ChatMessage) {
    switch message {
    case .text(let content, let timestamp):
        print("[\(formatTime(timestamp))] \(content)")
        
    case .image(let url, let caption, let timestamp):
        print("[\(formatTime(timestamp))] 📷 Image: \(url)")
        if let caption = caption {
            print("Caption: \(caption)")
        }
        
    case .file(let name, let url, let size, let timestamp):
        print("[\(formatTime(timestamp))] 📎 \(name) (\(formatSize(size)))")
        
    case .system(let message, let timestamp):
        print("[\(formatTime(timestamp))] SYSTEM: \(message)")
    }
}

func logUserAction(_ action: UserAction) {
    switch action {
    case .login(let username, let timestamp):
        print("[\(timestamp)] User \(username) logged in")
        
    case .logout(let timestamp):
        print("[\(timestamp)] User logged out")
        
    case .sendMessage(let content, let recipient, let timestamp):
        print("[\(timestamp)] Message to \(recipient): \(content)")
        
    case .joinRoom(let roomName, let timestamp):
        print("[\(timestamp)] Joined room: \(roomName)")
        
    case .leaveRoom(let roomName, let timestamp):
        print("[\(timestamp)] Left room: \(roomName)")
    }
}
```

### Advanced Pattern Matching

```swift
// Pattern matching with conditions
enum APIResult<T> {
    case success(T)
    case failure(Error)
    case partial(T, warnings: [String])
}

func handleUserListResult(_ result: APIResult<[String]>) {
    switch result {
    case .success(let users) where users.count > 100:
        print("Large user list: \(users.count) users")
        
    case .success(let users):
        print("User list: \(users.joined(separator: ", "))")
        
    case .failure(let error):
        print("Failed to load users: \(error)")
        
    case .partial(let users, let warnings) where warnings.count > 0:
        print("Loaded \(users.count) users with warnings: \(warnings)")
        
    case .partial(let users, _):
        print("Partial load: \(users.count) users")
    }
}

// Multiple value extraction
enum ChatEvent {
    case userJoined(username: String, roomName: String, timestamp: Date)
    case userLeft(username: String, roomName: String, timestamp: Date)
    case messagePosted(username: String, content: String, roomName: String, timestamp: Date)
    case roomCreated(name: String, creator: String, timestamp: Date)
}

func processEvents(_ events: [ChatEvent]) {
    for event in events {
        switch event {
        case .userJoined(let user, let room, _),
             .userLeft(let user, let room, _):
            updateRoomMembershipUI(user: user, room: room)
            
        case .messagePosted(let sender, let message, let room, let time):
            displayMessage(from: sender, content: message, in: room, at: time)
            
        case .roomCreated(let name, let creator, let time):
            notifyRoomCreation(name: name, by: creator, at: time)
        }
    }
}
```

### Enums with Methods and Properties

```swift
// Enums can have methods and computed properties
enum MessageStatus {
    case pending
    case sent(timestamp: Date)
    case delivered(timestamp: Date, recipient: String)
    case read(timestamp: Date, recipient: String)
    case failed(error: String)
    
    // Computed properties
    var isSuccessful: Bool {
        switch self {
        case .sent, .delivered, .read:
            return true
        case .pending, .failed:
            return false
        }
    }
    
    var timestamp: Date? {
        switch self {
        case .sent(let timestamp),
             .delivered(let timestamp, _),
             .read(let timestamp, _):
            return timestamp
        case .pending, .failed:
            return nil
        }
    }
    
    // Methods
    func description() -> String {
        switch self {
        case .pending:
            return "Sending..."
        case .sent(let timestamp):
            return "Sent at \(formatTime(timestamp))"
        case .delivered(let timestamp, let recipient):
            return "Delivered to \(recipient) at \(formatTime(timestamp))"
        case .read(let timestamp, let recipient):
            return "Read by \(recipient) at \(formatTime(timestamp))"
        case .failed(let error):
            return "Failed: \(error)"
        }
    }
    
    mutating func markAsRead(by recipient: String, at timestamp: Date) {
        switch self {
        case .delivered(_, let originalRecipient) where originalRecipient == recipient:
            self = .read(timestamp: timestamp, recipient: recipient)
        default:
            break  // Can't mark as read in current state
        }
    }
}

// Chat app usage
var messageStatus = MessageStatus.pending
messageStatus = .sent(timestamp: Date())
messageStatus = .delivered(timestamp: Date(), recipient: "alice")
messageStatus.markAsRead(by: "alice", at: Date())

print(messageStatus.description())
print("Is successful: \(messageStatus.isSuccessful)")
```

### Recursive Enumerations

```swift
// For tree-like structures, use indirect enums
indirect enum ChatCommand {
    case simple(String)
    case compound([ChatCommand])
    case conditional(condition: String, ifTrue: ChatCommand, ifFalse: ChatCommand?)
}

// Example usage
let commands = ChatCommand.compound([
    .simple("authenticate"),
    .conditional(
        condition: "isAdmin",
        ifTrue: .simple("accessAdminPanel"),
        ifFalse: .simple("showUserDashboard")
    ),
    .simple("displayWelcome")
])

func executeCommand(_ command: ChatCommand) {
    switch command {
    case .simple(let action):
        print("Executing: \(action)")
        
    case .compound(let commands):
        for cmd in commands {
            executeCommand(cmd)
        }
        
    case .conditional(let condition, let ifTrue, let ifFalse):
        if evaluateCondition(condition) {
            executeCommand(ifTrue)
        } else if let ifFalse = ifFalse {
            executeCommand(ifFalse)
        }
    }
}
```

### Common Pitfalls - Enumerations

**❌ Common Mistakes:**
```swift
// Mistake 1: Forgetting to handle all cases
enum MessageType {
    case text, image, video, audio
}

func processMessage(_ type: MessageType) {
    switch type {
    case .text:
        print("Text message")
    case .image:
        print("Image message")
    // Missing .video and .audio cases - won't compile
    }
}

// Mistake 2: Using raw values when associated values are needed
enum UserStatus: String {
    case online = "online"
    case offline = "offline"
    case away = "away"  // Can't store "away since: timestamp"
}

// Mistake 3: Not using associated values effectively
enum NetworkError {
    case timeout
    case invalidResponse
    case serverError
    // Should include error details like status codes, messages
}

// Mistake 4: Complex logic in switch statements
func handleMessage(_ message: ChatMessage) {
    switch message {
    case .text(let content, let timestamp):
        // 50 lines of text processing logic here
        // Should be extracted to separate function
        break
    default:
        break
    }
}
```

**✅ Better Approaches:**
```swift
// Handle all cases or use default
func processMessage(_ type: MessageType) {
    switch type {
    case .text:
        print("Text message")
    case .image:
        print("Image message")
    case .video:
        print("Video message")
    case .audio:
        print("Audio message")
    }
}

// Use associated values for dynamic data
enum UserStatus {
    case online
    case offline
    case away(since: Date)
    case busy(message: String?)
}

// Include relevant details in associated values
enum NetworkError {
    case timeout(duration: TimeInterval)
    case invalidResponse(statusCode: Int, data: Data?)
    case serverError(code: Int, message: String)
    case noConnection
}

// Extract complex logic to separate methods
func handleMessage(_ message: ChatMessage) {
    switch message {
    case .text(let content, let timestamp):
        processTextMessage(content: content, timestamp: timestamp)
    case .image(let url, let caption, let timestamp):
        processImageMessage(url: url, caption: caption, timestamp: timestamp)
    // ... other cases
    }
}

func processTextMessage(content: String, timestamp: Date) {
    // Complex text processing logic here
}
```

---

## Quick Reference - Day 2 Part 2

### Functions
```swift
// Basic function syntax
func functionName(label paramName: Type) -> ReturnType { }

// Parameter variations
func simple(_ param: Type) { }                    // No external label
func withDefault(param: Type = defaultValue) { }  // Default value
func variadic(params: Type...) { }                // Multiple values
func inOut(param: inout Type) { }                 // Modify original

// Function types
typealias Handler = (String) -> Bool
let validator: (String) -> Bool = { $0.count > 3 }
```

### Closures
```swift
// Closure syntax
let closure = { (param: Type) -> ReturnType in
    return value
}

// Shorthand forms
array.map { $0.uppercased() }                     // Shorthand arguments
array.filter { $0.count > 5 }                    // Trailing closure
array.reduce(0, +)                               // Operator method

// Capturing values
func makeCounter() -> () -> Int {
    var count = 0
    return { count += 1; return count }
}
```

### Enumerations
```swift
// Basic enum
enum Status { case active, inactive }

// With raw values
enum Priority: Int { case low = 1, medium, high }

// With associated values
enum Result<T> {
    case success(T)
    case failure(String)
}

// Pattern matching
switch result {
case .success(let data): print(data)
case .failure(let error): print(error)
}
```

---

## Summary - Day 2 Part 2

In Day 2 Part 2, we explored:

1. **Functions**: Declaration, parameters, return values, and advanced patterns
2. **Function Types**: First-class functions, parameters, and return values
3. **Closures**: Self-contained functionality blocks with capturing semantics
4. **Closure Expressions**: Concise syntax and common patterns
5. **Enumerations**: Type-safe value modeling with raw and associated values

**Key Takeaways:**
- Functions are first-class types in Swift, enabling powerful functional programming patterns
- Closures provide concise ways to pass functionality around your code
- Enumerations with associated values create robust, type-safe data models
- Pattern matching with switch statements provides exhaustive, safe handling of enum cases

**Next**: Day 2 Part 3 will cover Structures, Classes, and Properties with inheritance patterns and advanced chat app implementations.