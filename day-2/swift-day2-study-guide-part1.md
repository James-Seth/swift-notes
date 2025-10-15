# 📱 Swift Day 2 Study Guide - Part 1 (Chat App Edition)

> 🎯 **Learning Objective**: Master Swift collections and control flow for dynamic chat applications

Advanced Swift fundamentals: Collections and Control Flow for building robust, interactive chat applications with dynamic data handling.

## 📚 Table of Contents - Day 2 Part 1
1. [Collections Overview](#1-collections-overview) - Swift's data containers
2. [Arrays](#2-arrays) - Ordered collections  
3. [Sets](#3-sets) - Unique value collections
4. [Dictionaries](#4-dictionaries) - Key-value associations
5. [Control Flow Basics](#5-control-flow-basics) - Program logic
6. [For-In Loops](#6-for-in-loops) - Iteration patterns
7. [While Loops](#7-while-loops) - Conditional repetition  
8. [Conditional Statements](#8-conditional-statements) - Decision making

---

> 💡 **Building On**: Day 1's Swift fundamentals + practical data structure usage

## 1. Collections Overview

### Understanding Swift Collections

Swift provides three primary collection types that are fundamental to most applications:

- **Arrays**: Ordered collections of values
- **Sets**: Unordered collections of unique values  
- **Dictionaries**: Unordered collections of key-value associations

**Key Characteristics:**
- **Type Safety**: All elements must be the same type
- **Mutability**: Controlled by `var` (mutable) vs `let` (immutable)
- **Value Types**: Collections are copied when assigned or passed
- **Generic**: Can hold any type that conforms to required protocols

### Collection Mutability

```swift
// Mutable collections (can add/remove/modify elements)
var mutableMessages: [String] = ["Hello", "World"]
var activeUsers: Set<String> = ["alice", "bob"]
var userRoles: [String: String] = ["alice": "admin"]

// Immutable collections (cannot be modified)
let constantMessages: [String] = ["Welcome", "Goodbye"]
let systemUsers: Set<String> = ["system", "bot"]
let defaultSettings: [String: Bool] = ["notifications": true]
```

### When to Use Each Collection Type

**Use Arrays When:**
- Order matters (message history, user lists)
- You need indexed access
- Duplicates are allowed and meaningful
- You need to iterate in a specific order

**Use Sets When:**
- Uniqueness is required (active user IDs, room participants)
- Fast membership testing is needed
- Mathematical set operations are useful
- Order doesn't matter

**Use Dictionaries When:**
- You need key-value associations (user profiles, settings)
- Fast lookup by key is required
- Data has natural identifier-value relationships

---

## 2. Arrays

### Array Declaration and Initialization

Arrays store ordered collections of values of the same type.

```swift
// Array declaration syntax
var arrayName: [ElementType] = []
var arrayName = [ElementType]()
var arrayName: [ElementType] = [value1, value2, value3]

// Chat app examples
var chatMessages: [String] = []
var messageIDs = [Int]()
var participants: [String] = ["alice", "bob", "charlie"]
var timestamps = [1634567890.0, 1634567950.0, 1634568010.0]
```

### Array Literals and Type Inference

```swift
// Swift infers array types from literals
let usernames = ["alice", "bob", "charlie"]           // [String]
let messageRatings = [4.5, 3.8, 5.0, 4.2]           // [Double]
let readStatus = [true, false, true, false]          // [Bool]

// Mixed type arrays require explicit Any type
let mixedData: [Any] = ["alice", 25, true, 4.5]
```

### Creating Arrays with Default Values

```swift
// Create array with repeated values
let emptyRatings = Array(repeating: 0.0, count: 5)    // [0.0, 0.0, 0.0, 0.0, 0.0]
let defaultStatuses = Array(repeating: false, count: 3) // [false, false, false]

// Chat app example: Initialize typing indicators for room
let typingIndicators = Array(repeating: false, count: maxParticipants)
```

### Array Properties and Methods

#### Basic Properties

```swift
let messages = ["Hello", "How are you?", "Good bye"]

// Count and emptiness
let messageCount = messages.count        // 3
let isEmpty = messages.isEmpty           // false

// First and last elements (return optionals)
let firstMessage = messages.first        // Optional("Hello")
let lastMessage = messages.last          // Optional("Good bye")
```

#### Accessing Elements

```swift
let chatHistory = ["Welcome!", "Hello there", "How can I help?"]

// Index-based access
let firstMsg = chatHistory[0]            // "Welcome!"
let secondMsg = chatHistory[1]           // "Hello there"

// Safe access with bounds checking
if chatHistory.indices.contains(5) {
    let message = chatHistory[5]
} else {
    print("Index out of bounds")
}

// Range-based access
let recentMessages = chatHistory[1...2]  // ["Hello there", "How can I help?"]
```

#### Adding Elements

```swift
var messageQueue: [String] = ["System: Welcome"]

// Append single element
messageQueue.append("User: Hello")
// Result: ["System: Welcome", "User: Hello"]

// Append multiple elements
messageQueue.append(contentsOf: ["Bot: Hi there", "User: Thanks"])
// Result: ["System: Welcome", "User: Hello", "Bot: Hi there", "User: Thanks"]

// Insert at specific position
messageQueue.insert("System: Chat started", at: 0)
// Result: ["System: Chat started", "System: Welcome", "User: Hello", "Bot: Hi there", "User: Thanks"]
```

#### Removing Elements

```swift
var userList = ["alice", "bob", "charlie", "dave"]

// Remove by index
let removedUser = userList.remove(at: 1)  // Returns "bob"
// userList is now ["alice", "charlie", "dave"]

// Remove first and last
let firstUser = userList.removeFirst()    // Returns "alice"
let lastUser = userList.removeLast()      // Returns "dave"
// userList is now ["charlie"]

// Remove all elements
userList.removeAll()                      // []
userList.removeAll(keepingCapacity: true) // [] but keeps memory allocated
```

#### Modifying Elements

```swift
var messageStatuses = ["sent", "pending", "delivered", "read"]

// Modify single element
messageStatuses[1] = "delivered"
// Result: ["sent", "delivered", "delivered", "read"]

// Modify range of elements
messageStatuses[1...2] = ["read", "read"]
// Result: ["sent", "read", "read", "read"]
```

### Array Iteration

```swift
let participants = ["alice", "bob", "charlie"]

// Basic iteration
for participant in participants {
    print("User: \(participant)")
}

// Iteration with index
for (index, participant) in participants.enumerated() {
    print("\(index): \(participant)")
}

// Iteration with condition
for participant in participants where participant.starts(with: "a") {
    print("Starts with 'a': \(participant)")
}
```

### Array Algorithms and Higher-Order Functions

#### Map, Filter, Reduce

```swift
let messageLengths = [5, 12, 8, 15, 3]

// Map: Transform each element
let lengthCategories = messageLengths.map { length in
    length > 10 ? "long" : "short"
}
// Result: ["short", "long", "short", "long", "short"]

// Filter: Select elements matching condition
let longMessages = messageLengths.filter { $0 > 10 }
// Result: [12, 15]

// Reduce: Combine all elements into single value
let totalCharacters = messageLengths.reduce(0, +)
// Result: 43

// Chat app example: Process user messages
let messages = ["Hello!", "How are you doing today?", "Bye"]
let shortMessages = messages
    .filter { $0.count <= 10 }
    .map { $0.uppercased() }
// Result: ["HELLO!", "BYE"]
```

#### Sorting

```swift
var users = ["charlie", "alice", "bob"]

// Sort in place
users.sort()  // ["alice", "bob", "charlie"]

// Return sorted copy
let sortedUsers = users.sorted()

// Custom sorting
let messagesByLength = messages.sorted { $0.count < $1.count }

// Sort by complex criteria
struct ChatMessage {
    let text: String
    let timestamp: Double
    let priority: Int
}

let sortedMessages = chatMessages.sorted { message1, message2 in
    if message1.priority != message2.priority {
        return message1.priority > message2.priority  // Higher priority first
    }
    return message1.timestamp < message2.timestamp    // Then by time
}
```

### Common Pitfalls - Arrays

**❌ Common Mistakes:**
```swift
// Mistake 1: Index out of bounds
let messages = ["Hello", "World"]
// let invalid = messages[5]  // Runtime crash!

// Mistake 2: Modifying array while iterating
var activeUsers = ["alice", "bob", "charlie"]
for user in activeUsers {
    if user == "bob" {
        activeUsers.remove(at: 1)  // Can cause unexpected behavior
    }
}

// Mistake 3: Not handling empty arrays
let emptyMessages: [String] = []
// let first = emptyMessages.first!  // Crash if empty

// Mistake 4: Inefficient element removal
var largeList = Array(1...1000)
// Remove all even numbers (inefficient)
for i in largeList.indices.reversed() {
    if largeList[i] % 2 == 0 {
        largeList.remove(at: i)  // O(n) for each removal
    }
}
```

**✅ Better Approaches:**
```swift
// Safe index access
let messages = ["Hello", "World"]
if messages.indices.contains(5) {
    let message = messages[5]
} else {
    print("Index out of range")
}

// Safe modification during iteration
var activeUsers = ["alice", "bob", "charlie"]
activeUsers = activeUsers.filter { $0 != "bob" }

// Safe handling of empty arrays
let emptyMessages: [String] = []
if let first = emptyMessages.first {
    print("First message: \(first)")
} else {
    print("No messages available")
}

// Efficient filtering
var largeList = Array(1...1000)
largeList = largeList.filter { $0 % 2 != 0 }  // O(n) operation
```

---

## 3. Sets

### Set Declaration and Initialization

Sets store distinct values of the same type in an unordered collection.

```swift
// Set declaration syntax
var setName: Set<ElementType> = []
var setName = Set<ElementType>()
var setName: Set<ElementType> = [value1, value2, value3]

// Chat app examples
var activeUserIDs: Set<String> = []
var bannedUsers = Set<String>()
var moderatorRoles: Set<String> = ["admin", "moderator", "helper"]
var onlineStatus = Set(["alice", "bob", "charlie"])
```

### Set Properties and Operations

#### Basic Properties

```swift
let roomParticipants: Set<String> = ["alice", "bob", "charlie", "alice"]  // Duplicates ignored

// Count and emptiness
let participantCount = roomParticipants.count  // 3 (not 4, duplicates removed)
let isEmpty = roomParticipants.isEmpty         // false

// Membership testing (very fast - O(1))
let isAliceOnline = roomParticipants.contains("alice")  // true
let isDaveOnline = roomParticipants.contains("dave")    // false
```

#### Adding and Removing Elements

```swift
var connectedUsers: Set<String> = ["alice", "bob"]

// Insert single element
connectedUsers.insert("charlie")
// Result: {"alice", "bob", "charlie"}

// Insert returns tuple indicating if insertion happened
let (inserted, memberAfterInsert) = connectedUsers.insert("alice")
// inserted: false (alice already existed)
// memberAfterInsert: "alice"

// Remove element
if let removedUser = connectedUsers.remove("bob") {
    print("Removed user: \(removedUser)")
}
// Result: {"alice", "charlie"}

// Remove all elements
connectedUsers.removeAll()
```

### Set Operations

```swift
let roomAUsers: Set<String> = ["alice", "bob", "charlie"]
let roomBUsers: Set<String> = ["bob", "charlie", "dave"]
let moderators: Set<String> = ["alice", "eve"]

// Union: All unique elements from both sets
let allUsers = roomAUsers.union(roomBUsers)
// Result: {"alice", "bob", "charlie", "dave"}

// Intersection: Elements common to both sets
let sharedUsers = roomAUsers.intersection(roomBUsers)
// Result: {"bob", "charlie"}

// Subtraction: Elements in first set but not in second
let roomAOnly = roomAUsers.subtracting(roomBUsers)
// Result: {"alice"}

// Symmetric Difference: Elements in either set but not both
let uniqueToEach = roomAUsers.symmetricDifference(roomBUsers)
// Result: {"alice", "dave"}

// Set relationships
let isSubset = moderators.isSubset(of: roomAUsers)        // false
let isSuperset = roomAUsers.isSuperset(of: moderators)    // false
let isDisjoint = roomAUsers.isDisjoint(with: moderators)  // false (alice is common)
```

### Set Iteration

```swift
let activeUsers: Set<String> = ["alice", "bob", "charlie"]

// Basic iteration (order not guaranteed)
for user in activeUsers {
    print("Active user: \(user)")
}

// Sorted iteration
for user in activeUsers.sorted() {
    print("User (alphabetical): \(user)")
}

// Filtered iteration
for user in activeUsers.sorted() where user.starts(with: "a") {
    print("User starting with 'a': \(user)")
}
```

### Common Pitfalls - Sets

**❌ Common Mistakes:**
```swift
// Mistake 1: Expecting order preservation
let users: Set<String> = ["alice", "bob", "charlie"]
// Don't assume iteration order matches insertion order

// Mistake 2: Using sets for ordered data
let messageOrder: Set<String> = ["first", "second", "third"]
// Sets don't preserve order - use Array instead

// Mistake 3: Not utilizing set operations efficiently
let roomA = ["alice", "bob", "charlie"]
let roomB = ["bob", "charlie", "dave"]
// Inefficient way to find common users
var common: [String] = []
for userA in roomA {
    for userB in roomB {
        if userA == userB && !common.contains(userA) {
            common.append(userA)
        }
    }
}

// Mistake 4: Converting unnecessarily between types
let userSet: Set<String> = ["alice", "bob"]
let userArray = Array(userSet)  // Unnecessary conversion if order doesn't matter
```

**✅ Better Approaches:**
```swift
// Accept that sets are unordered
let users: Set<String> = ["alice", "bob", "charlie"]
for user in users.sorted() {  // Sort when order is needed
    print(user)
}

// Use arrays for ordered data
let messageOrder: [String] = ["first", "second", "third"]

// Efficient set operations
let roomASet: Set<String> = ["alice", "bob", "charlie"]
let roomBSet: Set<String> = ["bob", "charlie", "dave"]
let commonUsers = roomASet.intersection(roomBSet)  // Fast O(min(m,n))

// Work with sets directly when possible
let userSet: Set<String> = ["alice", "bob"]
for user in userSet {  // No conversion needed
    processUser(user)
}
```

---

## 4. Dictionaries

### Dictionary Declaration and Initialization

Dictionaries store associations between keys and values of the same types.

```swift
// Dictionary declaration syntax
var dictionaryName: [KeyType: ValueType] = [:]
var dictionaryName = [KeyType: ValueType]()
var dictionaryName: [KeyType: ValueType] = [key1: value1, key2: value2]

// Chat app examples
var userProfiles: [String: String] = [:]
var messageRatings = [String: Double]()
var roomSettings: [String: Bool] = ["allowGuests": true, "isPublic": false]
var lastSeen = ["alice": 1634567890.0, "bob": 1634567850.0]
```

### Dictionary Properties and Access

#### Basic Properties

```swift
let userRoles = ["alice": "admin", "bob": "user", "charlie": "moderator"]

// Count and emptiness
let roleCount = userRoles.count     // 3
let isEmpty = userRoles.isEmpty     // false

// Keys and values collections
let allUsers = Array(userRoles.keys)     // ["alice", "bob", "charlie"]
let allRoles = Array(userRoles.values)   // ["admin", "user", "moderator"]
```

#### Accessing Values

```swift
let userScores = ["alice": 1250, "bob": 980, "charlie": 1100]

// Subscript access returns optional
let aliceScore = userScores["alice"]     // Optional(1250)
let daveScore = userScores["dave"]       // nil

// Safe access with nil-coalescing
let score = userScores["unknown"] ?? 0   // 0 (default value)

// Multiple access patterns
if let score = userScores["alice"] {
    print("Alice's score: \(score)")
} else {
    print("Alice not found")
}
```

#### Adding and Updating Values

```swift
var userSettings: [String: Bool] = ["notifications": true]

// Add new key-value pair
userSettings["darkMode"] = false
// Result: ["notifications": true, "darkMode": false]

// Update existing value
userSettings["notifications"] = false
// Result: ["notifications": false, "darkMode": false]

// updateValue returns old value (optional)
let oldValue = userSettings.updateValue(true, forKey: "notifications")
// oldValue: Optional(false)
// userSettings: ["notifications": true, "darkMode": false]
```

#### Removing Values

```swift
var chatRooms = ["general": 150, "random": 75, "help": 25]

// Remove by key (returns removed value)
let removedCount = chatRooms.removeValue(forKey: "help")
// removedCount: Optional(25)
// chatRooms: ["general": 150, "random": 75]

// Remove by setting to nil
chatRooms["random"] = nil
// chatRooms: ["general": 150]

// Remove all
chatRooms.removeAll()
```

### Dictionary Iteration

```swift
let userLastSeen = ["alice": 1634567890.0, "bob": 1634567850.0, "charlie": 1634567920.0]

// Iterate over key-value pairs
for (username, timestamp) in userLastSeen {
    let date = Date(timeIntervalSince1970: timestamp)
    print("\(username) last seen: \(date)")
}

// Iterate over keys only
for username in userLastSeen.keys {
    print("User: \(username)")
}

// Iterate over values only
for timestamp in userLastSeen.values {
    let date = Date(timeIntervalSince1970: timestamp)
    print("Last seen: \(date)")
}

// Sorted iteration
for (username, timestamp) in userLastSeen.sorted(by: { $0.key < $1.key }) {
    print("\(username): \(timestamp)")
}
```

### Dictionary Algorithms

```swift
let messageStats = ["sent": 150, "delivered": 140, "read": 125, "failed": 5]

// Map values (keeps same keys)
let percentages = messageStats.mapValues { count in
    Double(count) / 150.0 * 100.0
}
// Result: ["sent": 100.0, "delivered": 93.3, "read": 83.3, "failed": 3.3]

// Filter by condition
let highCounts = messageStats.filter { $0.value > 100 }
// Result: ["sent": 150, "delivered": 140, "read": 125]

// Compact map values (removes nils)
let userAges = ["alice": "25", "bob": "invalid", "charlie": "30"]
let validAges = userAges.compactMapValues { Int($0) }
// Result: ["alice": 25, "charlie": 30]

// Group array elements into dictionary
let messages = ["Hello", "Hi", "Hey", "Hola", "Help"]
let groupedByFirst = Dictionary(grouping: messages) { $0.first! }
// Result: ["H": ["Hello", "Hi", "Hey", "Hola", "Help"]]
```

### Merging Dictionaries

```swift
var serverAUsers = ["alice": "admin", "bob": "user"]
let serverBUsers = ["charlie": "user", "alice": "superadmin"]

// Merge keeping first dictionary values
serverAUsers.merge(serverBUsers) { current, new in current }
// Result: ["alice": "admin", "bob": "user", "charlie": "user"]

// Merge keeping second dictionary values  
serverAUsers.merge(serverBUsers) { current, new in new }
// Result: ["alice": "superadmin", "bob": "user", "charlie": "user"]

// Custom merge logic
serverAUsers.merge(serverBUsers) { current, new in
    return current == "admin" ? current : new  // Keep admin privileges
}
```

### Common Pitfalls - Dictionaries

**❌ Common Mistakes:**
```swift
// Mistake 1: Not handling optional values
let userScores = ["alice": 100, "bob": 80]
// let score = userScores["charlie"]!  // Crash if key doesn't exist

// Mistake 2: Assuming key order
let settings = ["theme": "dark", "notifications": "on", "sound": "off"]
// Don't assume iteration order matches insertion order

// Mistake 3: Inefficient key existence checking
if userScores.keys.contains("alice") {  // Less efficient
    let score = userScores["alice"]!
}

// Mistake 4: Not using appropriate data structures
let userPositions = ["alice": 0, "bob": 1, "charlie": 2]  // Should be array if positions matter
```

**✅ Better Approaches:**
```swift
// Safe value access
let userScores = ["alice": 100, "bob": 80]
if let score = userScores["charlie"] {
    print("Score: \(score)")
} else {
    print("User not found")
}

// Use nil-coalescing for defaults
let score = userScores["charlie"] ?? 0

// Sort when order is needed
let settings = ["theme": "dark", "notifications": "on", "sound": "off"]
for (key, value) in settings.sorted(by: { $0.key < $1.key }) {
    print("\(key): \(value)")
}

// Efficient existence checking
if let score = userScores["alice"] {  // Combines check and access
    print("Alice's score: \(score)")
}

// Use arrays for ordered data
let userPositions = ["alice", "bob", "charlie"]  // Array preserves order
```

---

## 5. Control Flow Basics

### Understanding Control Flow

Control flow statements determine the order in which code executes. Swift provides several types:

- **Conditional statements**: `if`, `guard`, `switch`
- **Loop statements**: `for-in`, `while`, `repeat-while`
- **Transfer statements**: `break`, `continue`, `return`, `throw`

### Basic Conditional Logic

```swift
// Simple if statement
let messageCount = 5
if messageCount > 0 {
    print("You have \(messageCount) messages")
}

// If-else
let userRole = "admin"
if userRole == "admin" {
    print("Full access granted")
} else {
    print("Limited access")
}

// Multiple conditions with else-if
let onlineUsers = 25
if onlineUsers == 0 {
    print("No users online")
} else if onlineUsers < 10 {
    print("Few users online")
} else if onlineUsers < 50 {
    print("Moderate activity")
} else {
    print("High activity")
}
```

### Logical Operators

```swift
let isLoggedIn = true
let hasPermission = false
let isAdmin = true

// AND operator (&&)
if isLoggedIn && hasPermission {
    print("Access granted")
}

// OR operator (||)
if isAdmin || hasPermission {
    print("Can perform action")
}

// NOT operator (!)
if !isLoggedIn {
    print("Please log in")
}

// Complex conditions
if isLoggedIn && (isAdmin || hasPermission) {
    print("User can access admin features")
}
```

### Ternary Conditional Operator

```swift
let unreadCount = 5
let statusMessage = unreadCount > 0 ? "\(unreadCount) unread" : "No messages"

// Chat app examples
let userStatus = isOnline ? "🟢 Online" : "⚪ Offline"
let messageIndicator = hasUnread ? "💬 New messages" : "📭 All caught up"

// Multiple ternary operators (use sparingly)
let priority = messageCount == 0 ? "low" : messageCount < 10 ? "medium" : "high"
```

---

## 6. For-In Loops

### Basic For-In Syntax

For-in loops iterate over collections, ranges, and other sequences.

```swift
// Iterate over array
let participants = ["alice", "bob", "charlie"]
for participant in participants {
    print("Welcome, \(participant)!")
}

// Iterate over string characters
let message = "Hello"
for character in message {
    print(character)
}

// Iterate over range
for messageIndex in 1...5 {
    print("Processing message \(messageIndex)")
}

// Half-open range
for userID in 0..<10 {
    print("User ID: \(userID)")
}
```

### Advanced For-In Patterns

```swift
let chatRooms = ["general", "random", "help"]

// Enumerate for index and value
for (index, roomName) in chatRooms.enumerated() {
    print("Room \(index + 1): \(roomName)")
}

// Iterate with conditions
for roomName in chatRooms where roomName.count > 4 {
    print("Long room name: \(roomName)")
}

// Iterate over dictionary
let userRoles = ["alice": "admin", "bob": "user", "charlie": "moderator"]
for (username, role) in userRoles {
    print("\(username) is a \(role)")
}

// Nested loops for 2D processing
let messageGrid = [["msg1", "msg2"], ["msg3", "msg4"], ["msg5", "msg6"]]
for row in messageGrid {
    for message in row {
        print("Processing: \(message)")
    }
}
```

### Range Operators

```swift
// Closed range (includes both endpoints)
for count in 1...5 {
    print(count)  // 1, 2, 3, 4, 5
}

// Half-open range (excludes upper bound)
for index in 0..<5 {
    print(index)  // 0, 1, 2, 3, 4
}

// One-sided ranges
let messages = ["msg1", "msg2", "msg3", "msg4", "msg5"]
for message in messages[2...] {  // From index 2 to end
    print(message)  // msg3, msg4, msg5
}

for message in messages[...2] {  // From start to index 2
    print(message)  // msg1, msg2, msg3
}

for message in messages[..<2] {  // From start to before index 2
    print(message)  // msg1, msg2
}
```

### Stride Functions

```swift
// Stride for custom increments
for seconds in stride(from: 0, to: 60, by: 10) {
    print("Time: \(seconds)s")  // 0, 10, 20, 30, 40, 50
}

// Stride through (includes end value)
for count in stride(from: 10, through: 0, by: -2) {
    print("Countdown: \(count)")  // 10, 8, 6, 4, 2, 0
}

// Chat app example: Process messages in batches
let totalMessages = 1000
for batchStart in stride(from: 0, to: totalMessages, by: 50) {
    let batchEnd = min(batchStart + 50, totalMessages)
    print("Processing messages \(batchStart) to \(batchEnd)")
}
```

---

## 7. While Loops

### While Loop Syntax

While loops execute as long as a condition remains true.

```swift
// Basic while loop
var retryCount = 0
let maxRetries = 3

while retryCount < maxRetries {
    print("Attempting connection... (attempt \(retryCount + 1))")
    retryCount += 1
    // Connection logic here
}
```

### Repeat-While Loops

Repeat-while loops execute the body at least once before checking the condition.

```swift
// Repeat-while ensures at least one execution
var messageQueue: [String] = []
var processingMessages = true

repeat {
    if let nextMessage = messageQueue.first {
        print("Processing: \(nextMessage)")
        messageQueue.removeFirst()
    } else {
        processingMessages = false
    }
} while processingMessages && !messageQueue.isEmpty
```

### Chat App Examples

```swift
// Connection retry logic
func connectToServer() -> Bool {
    var isConnected = false
    var attempts = 0
    let maxAttempts = 5
    
    while !isConnected && attempts < maxAttempts {
        print("Connection attempt \(attempts + 1)")
        
        // Simulate connection attempt
        isConnected = attemptConnection()
        
        if !isConnected {
            attempts += 1
            // Wait before retry (in real app, use proper delay)
            print("Connection failed, retrying...")
        }
    }
    
    return isConnected
}

// Message processing queue
func processMessageQueue() {
    var messageQueue = ["msg1", "msg2", "msg3", "urgent_msg", "msg4"]
    
    while !messageQueue.isEmpty {
        let message = messageQueue.removeFirst()
        
        if message.contains("urgent") {
            print("Priority processing: \(message)")
        } else {
            print("Regular processing: \(message)")
        }
        
        // Break early if system is overloaded
        if systemLoad > 0.9 {
            print("System overloaded, pausing message processing")
            break
        }
    }
}

// User input validation
func getUserInput() -> String {
    var userInput: String
    
    repeat {
        print("Enter your username (3-20 characters):")
        userInput = readLine() ?? ""
        
        if userInput.count < 3 {
            print("Username too short!")
        } else if userInput.count > 20 {
            print("Username too long!")
        }
        
    } while userInput.count < 3 || userInput.count > 20
    
    return userInput
}
```

---

## 8. Conditional Statements

### Switch Statements

Switch statements provide a powerful alternative to multiple if-else statements.

```swift
// Basic switch with exact matching
let userRole = "moderator"

switch userRole {
case "admin":
    print("Full system access")
case "moderator":
    print("Can moderate chat")
case "user":
    print("Basic chat access")
default:
    print("Unknown role")
}
```

### Switch with Multiple Values

```swift
let messageType = "image"

switch messageType {
case "text", "emoji":
    print("Text-based message")
case "image", "gif":
    print("Visual content")
case "audio", "voice":
    print("Audio content")
case "video":
    print("Video content")
default:
    print("Unknown message type")
}
```

### Switch with Ranges

```swift
let onlineUsers = 47

switch onlineUsers {
case 0:
    print("No users online")
case 1...10:
    print("Low activity")
case 11...50:
    print("Moderate activity")
case 51...100:
    print("High activity")
case let count where count > 100:
    print("Very high activity: \(count) users")
default:
    break  // Won't reach here but required for completeness
}
```

### Switch with Tuples

```swift
let messageStatus = (sent: true, delivered: false, read: false)

switch messageStatus {
case (true, true, true):
    print("Message read")
case (true, true, false):
    print("Message delivered but not read")
case (true, false, false):
    print("Message sent but not delivered")
case (false, _, _):
    print("Message not sent")
default:
    print("Unknown status")
}

// Using wildcards and value binding
let userInfo = (username: "alice", isOnline: true, messageCount: 15)

switch userInfo {
case (let name, true, let count) where count > 10:
    print("\(name) is online with \(count) messages (active user)")
case (let name, true, _):
    print("\(name) is online")
case (let name, false, _):
    print("\(name) is offline")
}
```

### Switch with Enums

```swift
enum ConnectionStatus {
    case connected
    case connecting
    case disconnected
    case error(String)
}

let status = ConnectionStatus.error("Network timeout")

switch status {
case .connected:
    print("Ready to chat")
case .connecting:
    print("Establishing connection...")
case .disconnected:
    print("Not connected")
case .error(let message):
    print("Connection error: \(message)")
}
```

### Guard Statements

Guard statements provide early exit for functions when conditions aren't met.

```swift
func sendMessage(to recipient: String?, message: String?) {
    // Guard ensures required values exist
    guard let recipient = recipient,
          let message = message,
          !message.isEmpty else {
        print("Invalid message parameters")
        return
    }
    
    // Guard ensures user has permission
    guard userHasPermission(to: recipient) else {
        print("No permission to message this user")
        return
    }
    
    // Guard ensures not rate limited
    guard !isRateLimited() else {
        print("Sending too fast, please slow down")
        return
    }
    
    // All conditions met, safe to send
    deliverMessage(message, to: recipient)
    print("Message sent to \(recipient)")
}

// Guard with multiple conditions
func joinChatRoom(roomName: String?, userID: String?) {
    guard let roomName = roomName,
          let userID = userID,
          roomName.count > 0,
          userID.count > 0 else {
        print("Invalid room or user information")
        return
    }
    
    guard !isBanned(userID: userID) else {
        print("User is banned from chat")
        return
    }
    
    guard roomExists(roomName) else {
        print("Chat room '\(roomName)' does not exist")
        return
    }
    
    // All validations passed
    addUserToRoom(userID: userID, roomName: roomName)
}
```

### Common Pitfalls - Control Flow

**❌ Common Mistakes:**
```swift
// Mistake 1: Infinite loops
var connecting = true
while connecting {
    print("Connecting...")
    // Forgot to set connecting = false
}

// Mistake 2: Off-by-one errors in ranges
let messages = ["msg1", "msg2", "msg3"]
for i in 1...messages.count {  // Will try to access index 3 (out of bounds)
    print(messages[i])
}

// Mistake 3: Not handling all switch cases
enum MessageType {
    case text, image, video, audio
}
let type = MessageType.audio
switch type {
case .text:
    print("Text message")
case .image:
    print("Image message")
// Missing .video and .audio cases - compilation error
}

// Mistake 4: Modifying collection while iterating
var users = ["alice", "bob", "charlie"]
for user in users {
    if user == "bob" {
        users.removeAll { $0 == "bob" }  // Dangerous!
    }
}
```

**✅ Better Approaches:**
```swift
// Ensure loop termination
var connecting = true
var attempts = 0
let maxAttempts = 10

while connecting && attempts < maxAttempts {
    print("Connecting... attempt \(attempts + 1)")
    connecting = !attemptConnection()
    attempts += 1
}

// Correct range usage
let messages = ["msg1", "msg2", "msg3"]
for i in 0..<messages.count {  // Correct range
    print(messages[i])
}
// Or better yet:
for message in messages {
    print(message)
}

// Handle all switch cases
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

// Safe collection modification
var users = ["alice", "bob", "charlie"]
users = users.filter { $0 != "bob" }  // Create new array
```

---

## Quick Reference - Day 2 Part 1

### Collections
```swift
// Arrays
var messages: [String] = []
messages.append("Hello")
let first = messages.first                   // Optional
messages.remove(at: 0)

// Sets  
var users: Set<String> = ["alice", "bob"]
users.insert("charlie")
let contains = users.contains("alice")       // Bool
let union = users.union(otherSet)

// Dictionaries
var roles: [String: String] = [:]
roles["alice"] = "admin"
let role = roles["alice"]                    // Optional
roles.removeValue(forKey: "alice")
```

### Control Flow
```swift
// For-in loops
for item in collection { }
for (index, item) in array.enumerated() { }
for i in 0..<count { }                      // Half-open range
for i in 1...count { }                      // Closed range

// While loops
while condition { }
repeat { } while condition

// Conditionals
if condition { } else { }
switch value {
case pattern1: break
case pattern2: break  
default: break
}

// Guard statements
guard let value = optional else { return }
```

---

## Summary - Day 2 Part 1

In Day 2 Part 1, we explored:

1. **Collections**: Arrays for ordered data, Sets for unique values, Dictionaries for key-value pairs
2. **Array Operations**: Adding, removing, accessing, iterating, and transforming elements
3. **Set Operations**: Membership testing, mathematical operations, unique value management
4. **Dictionary Operations**: Key-value manipulation, safe access patterns, merging
5. **Control Flow**: For-in loops, while loops, conditional statements, and guard statements

**Key Takeaways:**
- Choose the right collection type for your data structure needs
- Use safe access patterns to avoid runtime crashes
- Leverage higher-order functions for elegant data transformations
- Apply appropriate control flow patterns for readable, maintainable code

**Next**: Day 2 Part 2 will cover Functions, Closures, and Enumerations with advanced patterns and chat app implementations.