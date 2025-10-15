# 📱 Swift Day 2 Study Guide - Part 3 (Chat App Edition)

> 🎯 **Learning Objective**: Master object-oriented programming in Swift for scalable chat application architecture

Advanced Swift fundamentals: Structures, Classes, and Properties for building maintainable, scalable chat applications with proper data modeling.

## 📚 Table of Contents - Day 2 Part 3
1. [Structures vs Classes](#1-structures-vs-classes) - Value vs reference types
2. [Structure Fundamentals](#2-structure-fundamentals) - Building blocks
3. [Class Fundamentals](#3-class-fundamentals) - Object-oriented design
4. [Properties and Stored Properties](#4-properties-and-stored-properties) - Data storage
5. [Computed Properties](#5-computed-properties) - Dynamic values
6. [Property Observers](#6-property-observers) - Change monitoring
7. [Initialization](#7-initialization) - Object setup
8. [Inheritance and Method Overriding](#8-inheritance-and-method-overriding) - Code reuse

---

> 💡 **OOP Mastery**: Understanding when to use structures vs classes is crucial for Swift development

## 1. Structures vs Classes

### Understanding the Differences

Both structures and classes are fundamental building blocks for creating custom types, but they have important differences that affect how you use them.

**Key Differences:**

| Feature | Structures | Classes |
|---------|------------|---------|
| **Type** | Value type | Reference type |
| **Inheritance** | No inheritance | Supports inheritance |
| **Initialization** | Automatic memberwise initializer | Must define initializers |
| **Copying** | Creates independent copies | Shares same instance |
| **Memory** | Stack allocation | Heap allocation |
| **Mutability** | `mutating` keyword needed | Direct mutation allowed |

### When to Use Structures vs Classes

**Use Structures When:**
- Modeling simple data values
- Value semantics are desired (independent copies)
- No need for inheritance
- Thread safety is important
- Performance is critical (stack allocation)

**Use Classes When:**
- Need inheritance and polymorphism
- Reference semantics are desired (shared instances)
- Complex object relationships
- Need deinitializers for cleanup

```swift
// Chat app examples - when to use each

// Structure: Simple data model
struct ChatMessage {
    let id: Int
    let content: String
    let sender: String
    let timestamp: Date
    var isRead: Bool
}

// Class: Complex object with behavior and relationships
class ChatRoom {
    let id: String
    let name: String
    private var participants: [User] = []
    private var messages: [ChatMessage] = []
    weak var delegate: ChatRoomDelegate?
    
    init(id: String, name: String) {
        self.id = id
        self.name = name
    }
}
```

---

## 2. Structure Fundamentals

### Defining Structures

Structures encapsulate related data and functionality into a single unit. They're perfect for modeling simple data types and values.

```swift
// Basic structure definition
struct User {
    let id: String
    let username: String
    var displayName: String
    var isOnline: Bool
}

// Structure with methods
struct MessageMetrics {
    var totalMessages: Int
    var totalCharacters: Int
    
    // Methods can access and modify properties
    mutating func addMessage(with content: String) {
        totalMessages += 1
        totalCharacters += content.count
    }
    
    func averageMessageLength() -> Double {
        guard totalMessages > 0 else { return 0.0 }
        return Double(totalCharacters) / Double(totalMessages)
    }
}

// Chat app examples
struct Emoji {
    let unicode: String
    let name: String
    let category: String
    
    func render() -> String {
        return unicode
    }
}

struct MessageReaction {
    let emoji: Emoji
    let userID: String
    let timestamp: Date
    
    func isFromUser(_ userID: String) -> Bool {
        return self.userID == userID
    }
}
```

### Memberwise Initializers

Structures automatically get a memberwise initializer that accepts values for all stored properties.

```swift
struct ChatSettings {
    let theme: String
    let fontSize: Int
    let notificationsEnabled: Bool
    let soundEnabled: Bool
}

// Automatic memberwise initializer
let settings = ChatSettings(
    theme: "dark",
    fontSize: 14,
    notificationsEnabled: true,
    soundEnabled: false
)

// Chat app examples
struct ServerConfig {
    let host: String
    let port: Int
    let useSSL: Bool
    let timeout: TimeInterval
}

// Multiple ways to create instances
let prodServer = ServerConfig(host: "chat.example.com", port: 443, useSSL: true, timeout: 30.0)
let devServer = ServerConfig(host: "localhost", port: 8080, useSSL: false, timeout: 10.0)

struct UserPreferences {
    var username: String
    var avatar: String
    var status: String
    var autoAwayMinutes: Int
}

let preferences = UserPreferences(
    username: "alice",
    avatar: "avatar1.png",
    status: "Available",
    autoAwayMinutes: 15
)
```

### Value Semantics and Copying

Structures have value semantics, meaning each instance is independent and copying creates a separate instance.

```swift
// Demonstrate value semantics
var originalMessage = ChatMessage(
    id: 1,
    content: "Hello world",
    sender: "alice",
    timestamp: Date(),
    isRead: false
)

// Copying creates independent instance
var copiedMessage = originalMessage
copiedMessage.isRead = true

print(originalMessage.isRead)  // false
print(copiedMessage.isRead)    // true

// Chat app examples
struct ChatRoomInfo {
    var name: String
    var participantCount: Int
    var lastActivity: Date
    var isPrivate: Bool
    
    mutating func updateActivity() {
        lastActivity = Date()
    }
    
    mutating func addParticipant() {
        participantCount += 1
        updateActivity()
    }
}

var room1 = ChatRoomInfo(name: "General", participantCount: 5, lastActivity: Date(), isPrivate: false)
var room2 = room1  // Independent copy

room2.name = "Private Chat"
room2.isPrivate = true

print(room1.name)      // "General"
print(room2.name)      // "Private Chat"
print(room1.isPrivate) // false
print(room2.isPrivate) // true
```

### Mutating Methods

Methods that modify structure properties must be marked with `mutating`.

```swift
struct MessageQueue {
    private var messages: [String] = []
    
    // Mutating method - can modify properties
    mutating func enqueue(_ message: String) {
        messages.append(message)
    }
    
    mutating func dequeue() -> String? {
        guard !messages.isEmpty else { return nil }
        return messages.removeFirst()
    }
    
    // Non-mutating method - read-only access
    func peek() -> String? {
        return messages.first
    }
    
    func count() -> Int {
        return messages.count
    }
    
    func isEmpty() -> Bool {
        return messages.isEmpty
    }
}

// Usage
var queue = MessageQueue()
queue.enqueue("Hello")
queue.enqueue("World")

print(queue.count())    // 2
print(queue.dequeue())  // Optional("Hello")
print(queue.count())    // 1

// Chat app examples
struct TypingIndicator {
    private var typingUsers: Set<String> = []
    
    mutating func startTyping(user: String) {
        typingUsers.insert(user)
    }
    
    mutating func stopTyping(user: String) {
        typingUsers.remove(user)
    }
    
    mutating func clearAll() {
        typingUsers.removeAll()
    }
    
    func getTypingUsers() -> [String] {
        return Array(typingUsers).sorted()
    }
    
    func isUserTyping(_ user: String) -> Bool {
        return typingUsers.contains(user)
    }
    
    func hasTypingUsers() -> Bool {
        return !typingUsers.isEmpty
    }
}
```

---

## 3. Class Fundamentals

### Defining Classes

Classes create reference types that can be inherited and shared between multiple variables.

```swift
// Basic class definition
class ChatSession {
    let sessionID: String
    let userID: String
    var startTime: Date
    var isActive: Bool
    
    // Classes require explicit initializers
    init(sessionID: String, userID: String) {
        self.sessionID = sessionID
        self.userID = userID
        self.startTime = Date()
        self.isActive = true
    }
    
    func end() {
        isActive = false
        print("Session \(sessionID) ended")
    }
    
    func duration() -> TimeInterval {
        return Date().timeIntervalSince(startTime)
    }
}

// Chat app examples
class MessageCache {
    private var cache: [String: ChatMessage] = [:]
    private let maxSize: Int
    
    init(maxSize: Int = 1000) {
        self.maxSize = maxSize
    }
    
    func store(_ message: ChatMessage) {
        let key = "\(message.id)"
        cache[key] = message
        
        // Evict oldest if over limit
        if cache.count > maxSize {
            // Simple eviction - remove random entry
            if let keyToRemove = cache.keys.first {
                cache.removeValue(forKey: keyToRemove)
            }
        }
    }
    
    func retrieve(messageID: Int) -> ChatMessage? {
        return cache["\(messageID)"]
    }
    
    func clear() {
        cache.removeAll()
    }
}
```

### Reference Semantics

Classes have reference semantics, meaning multiple variables can refer to the same instance.

```swift
// Demonstrate reference semantics
let session1 = ChatSession(sessionID: "ABC123", userID: "alice")
let session2 = session1  // Both variables refer to same instance

session2.end()  // Modifies the shared instance

print(session1.isActive)  // false (both refer to same object)
print(session2.isActive)  // false

// Chat app examples
class ConnectionManager {
    var isConnected: Bool = false
    var serverURL: String
    var retryCount: Int = 0
    
    init(serverURL: String) {
        self.serverURL = serverURL
    }
    
    func connect() {
        // Simulate connection logic
        isConnected = true
        retryCount = 0
        print("Connected to \(serverURL)")
    }
    
    func disconnect() {
        isConnected = false
        print("Disconnected from \(serverURL)")
    }
    
    func retry() {
        retryCount += 1
        print("Retry attempt #\(retryCount)")
    }
}

// Multiple references to same instance
let primaryConnection = ConnectionManager(serverURL: "wss://chat.example.com")
let backupReference = primaryConnection

primaryConnection.connect()
print(backupReference.isConnected)  // true (same instance)

backupReference.retry()
print(primaryConnection.retryCount)  // 1 (same instance)
```

### Identity vs Equality

Classes support identity comparison (checking if two references point to the same instance) using `===` and `!==`.

```swift
class User {
    let id: String
    let username: String
    
    init(id: String, username: String) {
        self.id = id
        self.username = username
    }
}

let user1 = User(id: "123", username: "alice")
let user2 = User(id: "123", username: "alice")
let user3 = user1

// Identity comparison (same instance?)
print(user1 === user2)  // false (different instances)
print(user1 === user3)  // true (same instance)

// For equality comparison, implement Equatable protocol
extension User: Equatable {
    static func == (lhs: User, rhs: User) -> Bool {
        return lhs.id == rhs.id
    }
}

print(user1 == user2)  // true (same id)

// Chat app examples
class ChatRoom {
    let id: String
    let name: String
    private var participants: Set<String> = []
    
    init(id: String, name: String) {
        self.id = id
        self.name = name
    }
    
    func addParticipant(_ userID: String) {
        participants.insert(userID)
    }
    
    func removeParticipant(_ userID: String) {
        participants.remove(userID)
    }
    
    func hasParticipant(_ userID: String) -> Bool {
        return participants.contains(userID)
    }
}

extension ChatRoom: Equatable {
    static func == (lhs: ChatRoom, rhs: ChatRoom) -> Bool {
        return lhs.id == rhs.id
    }
}

let room1 = ChatRoom(id: "general", name: "General Chat")
let room2 = ChatRoom(id: "general", name: "General Discussion")
let room3 = room1

print(room1 === room2)  // false (different instances)
print(room1 === room3)  // true (same instance)
print(room1 == room2)   // true (same id)
```

---

## 4. Properties and Stored Properties

### Understanding Properties

Properties associate values with a particular class, structure, or enumeration. They provide a way to store and access data within your types.

**Types of Properties:**
- **Stored Properties**: Store constant and variable values as part of an instance
- **Computed Properties**: Calculate values rather than storing them
- **Property Observers**: Respond to changes in property values
- **Type Properties**: Belong to the type itself, not instances

### Stored Properties

Stored properties can be either variable (`var`) or constant (`let`) properties.

```swift
struct MessageMetadata {
    let messageID: Int           // Constant stored property
    let senderID: String         // Constant stored property
    var readTimestamp: Date?     // Variable stored property
    var editCount: Int = 0       // Variable with default value
    
    // Lazy stored property - computed when first accessed
    lazy var formattedID: String = {
        return "MSG-\(String(format: "%06d", messageID))"
    }()
}

// Chat app examples
class ChatUser {
    let userID: String           // Immutable after creation
    var username: String         // Can be changed
    var avatar: String?          // Optional property
    var status: String = "online" // Default value
    var lastSeen: Date           // Must be set during initialization
    
    // Lazy property for expensive computation
    lazy var profileSummary: String = {
        return "User: \(username) (ID: \(userID)) - Status: \(status)"
    }()
    
    init(userID: String, username: String) {
        self.userID = userID
        self.username = username
        self.lastSeen = Date()
    }
}

struct MessageContent {
    let originalText: String
    var editedText: String?
    var mentions: [String] = []
    var hashtags: [String] = []
    
    // Lazy parsing of content
    lazy var wordCount: Int = {
        let text = editedText ?? originalText
        return text.components(separatedBy: .whitespacesAndNewlines)
            .filter { !$0.isEmpty }
            .count
    }()
}
```

### Lazy Stored Properties

Lazy properties are calculated only when first accessed, useful for expensive computations or when the property depends on external factors.

```swift
class MessageAnalyzer {
    let message: String
    
    // Expensive computation done only when needed
    lazy var wordFrequency: [String: Int] = {
        print("Computing word frequency...")
        var frequency: [String: Int] = [:]
        let words = message.lowercased()
            .components(separatedBy: .punctuationCharacters)
            .joined()
            .components(separatedBy: .whitespacesAndNewlines)
            .filter { !$0.isEmpty }
        
        for word in words {
            frequency[word, default: 0] += 1
        }
        return frequency
    }()
    
    lazy var sentimentScore: Double = {
        print("Analyzing sentiment...")
        // Simulate complex sentiment analysis
        let positiveWords = ["good", "great", "awesome", "love", "happy"]
        let negativeWords = ["bad", "terrible", "hate", "sad", "angry"]
        
        let words = message.lowercased().components(separatedBy: .whitespacesAndNewlines)
        let positiveCount = words.filter { positiveWords.contains($0) }.count
        let negativeCount = words.filter { negativeWords.contains($0) }.count
        
        return Double(positiveCount - negativeCount)
    }()
    
    init(message: String) {
        self.message = message
    }
}

let analyzer = MessageAnalyzer(message: "This is a great day! I love Swift programming.")
// wordFrequency and sentimentScore are not computed yet

print(analyzer.sentimentScore)  // Now computed: "Analyzing sentiment..."
print(analyzer.wordFrequency)   // Now computed: "Computing word frequency..."
print(analyzer.sentimentScore)  // Already computed, no print statement
```

### Property Wrappers

Property wrappers provide a way to define reusable property behavior.

```swift
// Custom property wrapper for clamping values
@propertyWrapper
struct Clamped<T: Comparable> {
    private var value: T
    private let range: ClosedRange<T>
    
    var wrappedValue: T {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }
    
    init(wrappedValue: T, _ range: ClosedRange<T>) {
        self.range = range
        self.value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }
}

// Property wrapper for user defaults
@propertyWrapper
struct UserDefault<T> {
    let key: String
    let defaultValue: T
    
    var wrappedValue: T {
        get {
            return UserDefaults.standard.object(forKey: key) as? T ?? defaultValue
        }
        set {
            UserDefaults.standard.set(newValue, forKey: key)
        }
    }
}

// Chat app usage
struct ChatSettings {
    @Clamped(1...100) var fontSize: Int = 14
    @Clamped(0...1) var volume: Double = 0.5
    @UserDefault(key: "theme", defaultValue: "light") var theme: String
    @UserDefault(key: "notifications", defaultValue: true) var notificationsEnabled: Bool
}

var settings = ChatSettings()
settings.fontSize = 150  // Clamped to 100
settings.volume = -0.5   // Clamped to 0
print(settings.fontSize)  // 100
print(settings.volume)    // 0.0
```

---

## 5. Computed Properties

### Understanding Computed Properties

Computed properties don't store values directly. Instead, they provide a getter and optional setter to retrieve and set other properties and values indirectly.

```swift
struct Rectangle {
    var width: Double
    var height: Double
    
    // Computed property with getter and setter
    var area: Double {
        get {
            return width * height
        }
        set {
            // When area is set, adjust width proportionally
            let aspectRatio = width / height
            height = sqrt(newValue / aspectRatio)
            width = height * aspectRatio
        }
    }
    
    // Read-only computed property
    var perimeter: Double {
        return 2 * (width + height)
    }
}

var rect = Rectangle(width: 10, height: 5)
print(rect.area)       // 50.0
print(rect.perimeter)  // 30.0

rect.area = 100        // Adjusts width and height
print(rect.width)      // ~14.14
print(rect.height)     // ~7.07

// Chat app examples
struct ChatMessage {
    let content: String
    let timestamp: Date
    let senderID: String
    private var _isEdited: Bool = false
    
    // Computed property for formatted timestamp
    var formattedTime: String {
        let formatter = DateFormatter()
        formatter.timeStyle = .short
        return formatter.string(from: timestamp)
    }
    
    // Computed property for relative time
    var relativeTime: String {
        let now = Date()
        let interval = now.timeIntervalSince(timestamp)
        
        switch interval {
        case 0..<60:
            return "Just now"
        case 60..<3600:
            let minutes = Int(interval / 60)
            return "\(minutes)m ago"
        case 3600..<86400:
            let hours = Int(interval / 3600)
            return "\(hours)h ago"
        default:
            let days = Int(interval / 86400)
            return "\(days)d ago"
        }
    }
    
    // Computed property with getter and setter
    var isEdited: Bool {
        get {
            return _isEdited
        }
        set {
            _isEdited = newValue
        }
    }
    
    // Read-only computed property
    var characterCount: Int {
        return content.count
    }
    
    var wordCount: Int {
        return content.components(separatedBy: .whitespacesAndNewlines)
            .filter { !$0.isEmpty }
            .count
    }
}
```

### Advanced Computed Properties

```swift
class UserProfile {
    var firstName: String
    var lastName: String
    var birthDate: Date
    private var _avatarURL: String?
    
    init(firstName: String, lastName: String, birthDate: Date) {
        self.firstName = firstName
        self.lastName = lastName
        self.birthDate = birthDate
    }
    
    // Computed property combining stored properties
    var fullName: String {
        get {
            return "\(firstName) \(lastName)"
        }
        set {
            let components = newValue.components(separatedBy: " ")
            if components.count >= 2 {
                firstName = components[0]
                lastName = components.dropFirst().joined(separator: " ")
            }
        }
    }
    
    // Computed property with complex logic
    var age: Int {
        let calendar = Calendar.current
        let ageComponents = calendar.dateComponents([.year], from: birthDate, to: Date())
        return ageComponents.year ?? 0
    }
    
    var isAdult: Bool {
        return age >= 18
    }
    
    // Computed property with fallback logic
    var avatarURL: String {
        get {
            return _avatarURL ?? "https://example.com/default-avatar.png"
        }
        set {
            _avatarURL = newValue.isEmpty ? nil : newValue
        }
    }
    
    var initials: String {
        let firstInitial = firstName.first?.uppercased() ?? ""
        let lastInitial = lastName.first?.uppercased() ?? ""
        return firstInitial + lastInitial
    }
}

// Chat app usage
let user = UserProfile(firstName: "Alice", lastName: "Johnson", birthDate: Date(timeIntervalSince1970: 631152000)) // 1990

print(user.fullName)    // "Alice Johnson"
print(user.age)         // Age based on current date
print(user.initials)    // "AJ"

user.fullName = "Alice Smith Williams"
print(user.firstName)   // "Alice"
print(user.lastName)    // "Smith Williams"
```

### Computed Properties in Structures vs Classes

```swift
// Structure with computed properties
struct MessageStats {
    let messages: [ChatMessage]
    
    var totalMessages: Int {
        return messages.count
    }
    
    var averageLength: Double {
        guard !messages.isEmpty else { return 0.0 }
        let totalChars = messages.reduce(0) { $0 + $1.content.count }
        return Double(totalChars) / Double(messages.count)
    }
    
    var messagesByHour: [Int: Int] {
        var hourCounts: [Int: Int] = [:]
        let calendar = Calendar.current
        
        for message in messages {
            let hour = calendar.component(.hour, from: message.timestamp)
            hourCounts[hour, default: 0] += 1
        }
        
        return hourCounts
    }
}

// Class with computed properties
class ChatRoomAnalytics {
    private var messages: [ChatMessage] = []
    private var users: Set<String> = []
    
    func addMessage(_ message: ChatMessage) {
        messages.append(message)
        users.insert(message.senderID)
    }
    
    var activeUsers: Int {
        return users.count
    }
    
    var messagesPerUser: Double {
        guard activeUsers > 0 else { return 0.0 }
        return Double(messages.count) / Double(activeUsers)
    }
    
    var mostActiveUser: String? {
        let userMessageCounts = Dictionary(grouping: messages, by: { $0.senderID })
            .mapValues { $0.count }
        
        return userMessageCounts.max(by: { $0.value < $1.value })?.key
    }
    
    var peakHours: [Int] {
        let hourCounts = Dictionary(grouping: messages) { message in
            Calendar.current.component(.hour, from: message.timestamp)
        }.mapValues { $0.count }
        
        guard let maxCount = hourCounts.values.max() else { return [] }
        return hourCounts.compactMap { hour, count in
            count == maxCount ? hour : nil
        }.sorted()
    }
}
```

---

## 6. Property Observers

### Understanding Property Observers

Property observers are called every time a property's value is set, even if the new value is the same as the current value.

**Observer Types:**
- **willSet**: Called just before the value is stored
- **didSet**: Called immediately after the new value is stored

```swift
struct UserStatus {
    var status: String = "offline" {
        willSet {
            print("Status will change from '\(status)' to '\(newValue)'")
        }
        didSet {
            print("Status changed from '\(oldValue)' to '\(status)'")
            if status != oldValue {
                notifyStatusChange()
            }
        }
    }
    
    var lastStatusChange: Date = Date() {
        didSet {
            print("Last status change updated to \(lastStatusChange)")
        }
    }
    
    private func notifyStatusChange() {
        lastStatusChange = Date()
        print("Notifying other users of status change")
    }
}

var userStatus = UserStatus()
userStatus.status = "online"   // Triggers both willSet and didSet
userStatus.status = "away"     // Triggers both observers again

// Chat app examples
class ChatUser {
    let userID: String
    
    var isTyping: Bool = false {
        willSet {
            if newValue != isTyping {
                print("\(userID) \(newValue ? "started" : "stopped") typing")
            }
        }
        didSet {
            if isTyping != oldValue {
                broadcastTypingStatus()
            }
        }
    }
    
    var messageCount: Int = 0 {
        didSet {
            print("\(userID) message count: \(oldValue) -> \(messageCount)")
            
            // Award badges based on message count
            if messageCount == 1 && oldValue == 0 {
                awardBadge("First Message")
            } else if messageCount == 100 && oldValue < 100 {
                awardBadge("Chatty User")
            } else if messageCount == 1000 && oldValue < 1000 {
                awardBadge("Super Chatty")
            }
        }
    }
    
    var connectionStatus: String = "disconnected" {
        willSet(newStatus) {  // Custom parameter name
            print("[\(userID)] Connection changing: \(connectionStatus) -> \(newStatus)")
        }
        didSet(previousStatus) {  // Custom parameter name
            updateLastSeen()
            logConnectionChange(from: previousStatus, to: connectionStatus)
        }
    }
    
    private var lastSeen: Date = Date()
    
    init(userID: String) {
        self.userID = userID
    }
    
    private func broadcastTypingStatus() {
        // Notify other users about typing status
        print("Broadcasting typing status for \(userID): \(isTyping)")
    }
    
    private func awardBadge(_ badge: String) {
        print("🏆 \(userID) earned badge: \(badge)")
    }
    
    private func updateLastSeen() {
        lastSeen = Date()
    }
    
    private func logConnectionChange(from: String, to: String) {
        print("LOG: \(userID) connection \(from) -> \(to) at \(lastSeen)")
    }
}
```

### Advanced Property Observers

```swift
class MessageValidation {
    var content: String = "" {
        willSet {
            // Validate before setting
            if newValue.count > 500 {
                print("Warning: Message exceeds 500 characters")
            }
            
            if newValue.contains("@everyone") {
                print("Warning: Using @everyone mention")
            }
        }
        didSet {
            // Process after setting
            processContent()
            
            // Log changes
            if content != oldValue {
                logContentChange(from: oldValue, to: content)
            }
        }
    }
    
    private var mentions: [String] = [] {
        didSet {
            print("Mentions updated: \(mentions)")
            notifyMentionedUsers()
        }
    }
    
    private var hashtags: [String] = [] {
        didSet {
            print("Hashtags updated: \(hashtags)")
            indexHashtags()
        }
    }
    
    private func processContent() {
        // Extract mentions
        let mentionRegex = try! NSRegularExpression(pattern: "@(\\w+)")
        let mentionMatches = mentionRegex.matches(in: content, range: NSRange(content.startIndex..., in: content))
        mentions = mentionMatches.compactMap { match in
            guard let range = Range(match.range(at: 1), in: content) else { return nil }
            return String(content[range])
        }
        
        // Extract hashtags
        let hashtagRegex = try! NSRegularExpression(pattern: "#(\\w+)")
        let hashtagMatches = hashtagRegex.matches(in: content, range: NSRange(content.startIndex..., in: content))
        hashtags = hashtagMatches.compactMap { match in
            guard let range = Range(match.range(at: 1), in: content) else { return nil }
            return String(content[range])
        }
    }
    
    private func logContentChange(from: String, to: String) {
        print("Content changed from '\(from)' to '\(to)'")
    }
    
    private func notifyMentionedUsers() {
        for mention in mentions {
            print("Notifying user: @\(mention)")
        }
    }
    
    private func indexHashtags() {
        for hashtag in hashtags {
            print("Indexing hashtag: #\(hashtag)")
        }
    }
}

let validator = MessageValidation()
validator.content = "Hello @alice and @bob! Check out #swift programming!"
// This triggers content processing and extraction of mentions and hashtags
```

### Property Observers with Inheritance

```swift
class BaseMessage {
    var timestamp: Date = Date() {
        didSet {
            print("BaseMessage: timestamp changed to \(timestamp)")
        }
    }
}

class ChatMessage: BaseMessage {
    var content: String = "" {
        didSet {
            print("ChatMessage: content changed to '\(content)'")
        }
    }
    
    override var timestamp: Date {
        didSet {
            print("ChatMessage: overridden timestamp changed to \(timestamp)")
            updateDisplayTime()
        }
    }
    
    private func updateDisplayTime() {
        print("Updating display time for message")
    }
}

let message = ChatMessage()
message.content = "Hello world"     // Triggers ChatMessage observer
message.timestamp = Date()          // Triggers both BaseMessage and ChatMessage observers
```

---

## 7. Initialization

### Understanding Initialization

Initialization is the process of preparing an instance of a class, structure, or enumeration for use. This process involves setting an initial value for each stored property and performing any other setup required.

### Basic Initializers

```swift
// Structure with custom initializer
struct ChatMessage {
    let id: Int
    let content: String
    let senderID: String
    let timestamp: Date
    var isRead: Bool
    
    // Custom initializer
    init(id: Int, content: String, senderID: String) {
        self.id = id
        self.content = content
        self.senderID = senderID
        self.timestamp = Date()  // Set to current time
        self.isRead = false      // Default to unread
    }
    
    // Convenience initializer with timestamp
    init(id: Int, content: String, senderID: String, timestamp: Date) {
        self.id = id
        self.content = content
        self.senderID = senderID
        self.timestamp = timestamp
        self.isRead = false
    }
}

// Class with designated initializer
class ChatUser {
    let userID: String
    let username: String
    var displayName: String
    var isOnline: Bool
    var joinDate: Date
    
    // Designated initializer - must initialize all properties
    init(userID: String, username: String, displayName: String? = nil) {
        self.userID = userID
        self.username = username
        self.displayName = displayName ?? username  // Use username if no display name
        self.isOnline = false                       // Default to offline
        self.joinDate = Date()                      // Set to current date
    }
}

// Usage
let message = ChatMessage(id: 1, content: "Hello!", senderID: "alice")
let user = ChatUser(userID: "123", username: "alice")
let userWithDisplay = ChatUser(userID: "456", username: "bob", displayName: "Bob Smith")
```

### Failable Initializers

Failable initializers can return `nil` if initialization fails.

```swift
struct EmailAddress {
    let address: String
    
    // Failable initializer
    init?(address: String) {
        let emailRegex = "[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}"
        let emailPredicate = NSPredicate(format: "SELF MATCHES %@", emailRegex)
        
        guard emailPredicate.evaluate(with: address) else {
            return nil  // Failed to initialize
        }
        
        self.address = address
    }
}

class SecureChatRoom {
    let id: String
    let name: String
    private let password: String
    
    // Failable initializer with validation
    init?(id: String, name: String, password: String) {
        // Validate inputs
        guard !id.isEmpty,
              !name.isEmpty,
              password.count >= 8,
              password.rangeOfCharacter(from: .letters) != nil,
              password.rangeOfCharacter(from: .decimalDigits) != nil else {
            return nil
        }
        
        self.id = id
        self.name = name
        self.password = password
    }
    
    func verifyPassword(_ input: String) -> Bool {
        return input == password
    }
}

// Usage
let validEmail = EmailAddress(address: "user@example.com")    // Success
let invalidEmail = EmailAddress(address: "invalid-email")     // nil

let validRoom = SecureChatRoom(id: "secure1", name: "Secret Chat", password: "password123")  // Success
let invalidRoom = SecureChatRoom(id: "", name: "Test", password: "weak")                     // nil

if let email = validEmail {
    print("Valid email: \(email.address)")
}

if let room = validRoom {
    print("Created secure room: \(room.name)")
}
```

### Required and Convenience Initializers

```swift
class BaseUser {
    let userID: String
    var username: String
    
    // Required initializer - must be implemented by subclasses
    required init(userID: String, username: String) {
        self.userID = userID
        self.username = username
    }
    
    // Convenience initializer - calls designated initializer
    convenience init(userID: String) {
        self.init(userID: userID, username: "User\(userID)")
    }
}

class AdminUser: BaseUser {
    let adminLevel: Int
    
    // Must implement required initializer
    required init(userID: String, username: String) {
        self.adminLevel = 1  // Default admin level
        super.init(userID: userID, username: username)
    }
    
    // Custom designated initializer
    init(userID: String, username: String, adminLevel: Int) {
        self.adminLevel = adminLevel
        super.init(userID: userID, username: username)
    }
    
    // Convenience initializer
    convenience init(userID: String, adminLevel: Int) {
        self.init(userID: userID, username: "Admin\(userID)", adminLevel: adminLevel)
    }
}

// Usage
let baseUser = BaseUser(userID: "123", username: "alice")
let autoNamedUser = BaseUser(userID: "456")  // username becomes "User456"

let admin1 = AdminUser(userID: "789", username: "admin", adminLevel: 3)
let admin2 = AdminUser(userID: "999", adminLevel: 2)  // username becomes "Admin999"
```

### Initialization with Property Wrappers

```swift
@propertyWrapper
struct Validated<T> {
    private var value: T
    private let validator: (T) -> Bool
    
    var wrappedValue: T {
        get { value }
        set {
            if validator(newValue) {
                value = newValue
            } else {
                print("Validation failed for value: \(newValue)")
            }
        }
    }
    
    init(wrappedValue: T, validator: @escaping (T) -> Bool) {
        self.validator = validator
        if validator(wrappedValue) {
            self.value = wrappedValue
        } else {
            fatalError("Initial value failed validation")
        }
    }
}

struct UserProfile {
    @Validated(validator: { $0.count >= 3 && $0.count <= 20 })
    var username: String
    
    @Validated(validator: { $0.count >= 8 })
    var password: String
    
    @Validated(validator: { $0 >= 13 })
    var age: Int
    
    init(username: String, password: String, age: Int) {
        self.username = username
        self.password = password
        self.age = age
    }
}

// Usage
let profile = UserProfile(username: "alice", password: "securepass123", age: 25)
// profile.username = "ab"  // Would fail validation
```

---

## 8. Inheritance and Method Overriding

### Understanding Inheritance

Inheritance allows classes to inherit properties, methods, and characteristics from another class. The inheriting class is called a subclass, and the class it inherits from is called its superclass.

```swift
// Base class
class Message {
    let id: Int
    let timestamp: Date
    var content: String
    
    init(id: Int, content: String) {
        self.id = id
        self.content = content
        self.timestamp = Date()
    }
    
    func display() {
        print("[\(id)] \(content)")
    }
    
    func getInfo() -> String {
        return "Message \(id) sent at \(timestamp)"
    }
}

// Subclass inheriting from Message
class TextMessage: Message {
    let senderID: String
    var isEdited: Bool = false
    
    init(id: Int, content: String, senderID: String) {
        self.senderID = senderID
        super.init(id: id, content: content)  // Call superclass initializer
    }
    
    // Override superclass method
    override func display() {
        let editedMarker = isEdited ? " (edited)" : ""
        print("[\(senderID)]: \(content)\(editedMarker)")
    }
    
    // Override and extend superclass method
    override func getInfo() -> String {
        let baseInfo = super.getInfo()  // Call superclass method
        return "\(baseInfo) from \(senderID)"
    }
    
    // New method specific to TextMessage
    func editContent(_ newContent: String) {
        content = newContent
        isEdited = true
    }
}

// Another subclass
class ImageMessage: Message {
    let imageURL: String
    let caption: String?
    let fileSize: Int
    
    init(id: Int, imageURL: String, caption: String? = nil, fileSize: Int) {
        self.imageURL = imageURL
        self.caption = caption
        self.fileSize = fileSize
        super.init(id: id, content: caption ?? "Image")
    }
    
    override func display() {
        print("📷 Image: \(imageURL)")
        if let caption = caption {
            print("Caption: \(caption)")
        }
        print("Size: \(formatFileSize(fileSize))")
    }
    
    override func getInfo() -> String {
        let baseInfo = super.getInfo()
        return "\(baseInfo) - Image (\(formatFileSize(fileSize)))"
    }
    
    private func formatFileSize(_ bytes: Int) -> String {
        if bytes < 1024 {
            return "\(bytes) B"
        } else if bytes < 1024 * 1024 {
            return "\(bytes / 1024) KB"
        } else {
            return "\(bytes / (1024 * 1024)) MB"
        }
    }
}

// Usage
let textMsg = TextMessage(id: 1, content: "Hello world", senderID: "alice")
let imageMsg = ImageMessage(id: 2, imageURL: "photo.jpg", caption: "Sunset", fileSize: 1024000)

textMsg.display()     // [alice]: Hello world
imageMsg.display()    // 📷 Image: photo.jpg, Caption: Sunset, Size: 1000 KB

textMsg.editContent("Hello Swift world")
textMsg.display()     // [alice]: Hello Swift world (edited)
```

### Method Overriding Rules

```swift
class ChatRoom {
    let id: String
    let name: String
    private var participants: [String] = []
    
    init(id: String, name: String) {
        self.id = id
        self.name = name
    }
    
    // Method that can be overridden
    func addParticipant(_ userID: String) {
        participants.append(userID)
        print("\(userID) joined \(name)")
    }
    
    func removeParticipant(_ userID: String) {
        participants.removeAll { $0 == userID }
        print("\(userID) left \(name)")
    }
    
    // Final method - cannot be overridden
    final func getParticipantCount() -> Int {
        return participants.count
    }
    
    // Method marked for overriding
    func onMessageSent(_ message: String, by userID: String) {
        print("Message in \(name): \(message)")
    }
}

class ModeratedChatRoom: ChatRoom {
    private var moderators: Set<String> = []
    private var bannedUsers: Set<String> = []
    
    func addModerator(_ userID: String) {
        moderators.insert(userID)
    }
    
    func banUser(_ userID: String, by moderator: String) {
        guard moderators.contains(moderator) else {
            print("Only moderators can ban users")
            return
        }
        bannedUsers.insert(userID)
        removeParticipant(userID)
    }
    
    // Override to add moderation logic
    override func addParticipant(_ userID: String) {
        guard !bannedUsers.contains(userID) else {
            print("User \(userID) is banned from \(name)")
            return
        }
        super.addParticipant(userID)  // Call superclass method
    }
    
    // Override to add message filtering
    override func onMessageSent(_ message: String, by userID: String) {
        // Filter inappropriate content
        let filteredMessage = filterInappropriateContent(message)
        
        if filteredMessage != message {
            print("Message filtered for user \(userID)")
        }
        
        super.onMessageSent(filteredMessage, by: userID)
    }
    
    private func filterInappropriateContent(_ message: String) -> String {
        // Simple content filtering
        let bannedWords = ["spam", "inappropriate"]
        var filtered = message
        
        for word in bannedWords {
            filtered = filtered.replacingOccurrences(of: word, with: "***")
        }
        
        return filtered
    }
}

// Usage
let regularRoom = ChatRoom(id: "general", name: "General Chat")
let moderatedRoom = ModeratedChatRoom(id: "moderated", name: "Moderated Chat")

moderatedRoom.addModerator("admin")
moderatedRoom.addParticipant("alice")           // Normal addition
moderatedRoom.banUser("bob", by: "admin")       // Ban user
moderatedRoom.addParticipant("bob")             // Rejected - banned

moderatedRoom.onMessageSent("This is spam content", by: "alice")  // Filtered message
```

### Preventing Overrides

```swift
// Final class - cannot be subclassed
final class SystemMessage: Message {
    let systemType: String
    
    init(id: Int, systemType: String, content: String) {
        self.systemType = systemType
        super.init(id: id, content: content)
    }
    
    override func display() {
        print("🔔 SYSTEM [\(systemType)]: \(content)")
    }
}

// This would cause a compile error:
// class ExtendedSystemMessage: SystemMessage { }

class UserMessage: Message {
    let userID: String
    
    init(id: Int, content: String, userID: String) {
        self.userID = userID
        super.init(id: id, content: content)
    }
    
    // Final method - cannot be overridden in subclasses
    final func getUserID() -> String {
        return userID
    }
    
    // Can be overridden
    func formatForDisplay() -> String {
        return "[\(userID)]: \(content)"
    }
}

class AdminMessage: UserMessage {
    let adminLevel: Int
    
    init(id: Int, content: String, userID: String, adminLevel: Int) {
        self.adminLevel = adminLevel
        super.init(id: id, content: content, userID: userID)
    }
    
    // This would cause a compile error:
    // override func getUserID() -> String { return "admin_\(userID)" }
    
    // This is allowed
    override func formatForDisplay() -> String {
        return "👑 [ADMIN \(userID)]: \(content)"
    }
}
```

### Type Casting and Inheritance

```swift
// Type checking and casting with inheritance
class MediaMessage: Message {
    let mediaType: String
    let fileURL: String
    
    init(id: Int, mediaType: String, fileURL: String) {
        self.mediaType = mediaType
        self.fileURL = fileURL
        super.init(id: id, content: "\(mediaType) file")
    }
}

class VideoMessage: MediaMessage {
    let duration: TimeInterval
    let resolution: String
    
    init(id: Int, fileURL: String, duration: TimeInterval, resolution: String) {
        self.duration = duration
        self.resolution = resolution
        super.init(id: id, mediaType: "video", fileURL: fileURL)
    }
    
    func playVideo() {
        print("Playing video: \(fileURL) (\(resolution))")
    }
}

// Array of mixed message types
let messages: [Message] = [
    TextMessage(id: 1, content: "Hello", senderID: "alice"),
    ImageMessage(id: 2, imageURL: "photo.jpg", fileSize: 1024),
    VideoMessage(id: 3, fileURL: "video.mp4", duration: 120, resolution: "1080p"),
    SystemMessage(id: 4, systemType: "join", content: "User joined")
]

// Type checking and casting
for message in messages {
    // Type checking with 'is'
    if message is TextMessage {
        print("Found text message")
    }
    
    // Downcasting with 'as?'
    if let textMessage = message as? TextMessage {
        print("Text from \(textMessage.senderID): \(textMessage.content)")
    } else if let videoMessage = message as? VideoMessage {
        print("Video: \(videoMessage.duration)s at \(videoMessage.resolution)")
        videoMessage.playVideo()
    } else if let systemMessage = message as? SystemMessage {
        systemMessage.display()
    }
    
    // Force downcasting with 'as!' (use carefully)
    // let textMessage = message as! TextMessage  // Could crash if not TextMessage
}

// Type checking function
func processMessage(_ message: Message) {
    switch message {
    case let textMessage as TextMessage:
        print("Processing text from \(textMessage.senderID)")
    case let imageMessage as ImageMessage:
        print("Processing image: \(imageMessage.imageURL)")
    case let videoMessage as VideoMessage:
        print("Processing video: \(videoMessage.duration)s")
    case let systemMessage as SystemMessage:
        print("Processing system message: \(systemMessage.systemType)")
    default:
        print("Processing unknown message type")
    }
}
```

### Common Pitfalls - Classes and Inheritance

**❌ Common Mistakes:**
```swift
// Mistake 1: Not calling super.init() in subclass
class BadSubclass: Message {
    let senderID: String
    
    init(id: Int, content: String, senderID: String) {
        self.senderID = senderID
        // Missing super.init() call - won't compile
    }
}

// Mistake 2: Calling super methods after modifying state
class ProblematicMessage: TextMessage {
    override func display() {
        isEdited = true  // Modify state
        super.display()  // Then call super - wrong order
    }
}

// Mistake 3: Not handling optionals from type casting
func processVideoMessage(_ message: Message) {
    let videoMessage = message as? VideoMessage
    videoMessage.playVideo()  // Crash! videoMessage might be nil
}

// Mistake 4: Creating reference cycles
class ChatRoom {
    var messages: [Message] = []
}

class Message {
    var room: ChatRoom?  // Strong reference cycle if room holds message
}
```

**✅ Better Approaches:**
```swift
// Properly call super.init()
class GoodSubclass: Message {
    let senderID: String
    
    init(id: Int, content: String, senderID: String) {
        self.senderID = senderID
        super.init(id: id, content: content)  // Call super first
    }
}

// Call super methods before modifying state
class WellOrderedMessage: TextMessage {
    override func display() {
        super.display()   // Call super first
        isEdited = true   // Then modify state
    }
}

// Safely handle optional casting
func processVideoMessage(_ message: Message) {
    guard let videoMessage = message as? VideoMessage else {
        print("Not a video message")
        return
    }
    videoMessage.playVideo()  // Safe to call
}

// Use weak references to break cycles
class ChatRoom {
    var messages: [Message] = []
}

class Message {
    weak var room: ChatRoom?  // Weak reference prevents cycle
}
```

---

## Quick Reference - Day 2 Part 3

### Structures vs Classes
```swift
// Structure (value type)
struct User { let id: String; var name: String }
let user1 = User(id: "1", name: "Alice")
var user2 = user1  // Independent copy

// Class (reference type)
class Session { let id: String; init(id: String) { self.id = id } }
let session1 = Session(id: "1")
let session2 = session1  // Same instance
```

### Properties
```swift
// Stored properties
struct Message {
    let id: Int                    // Constant
    var content: String            // Variable
    lazy var processed: String = { /* expensive */ }()  // Lazy
}

// Computed properties
var fullName: String {
    get { return "\(first) \(last)" }
    set { /* parse newValue */ }
}

// Property observers
var status: String = "offline" {
    willSet { print("Changing to \(newValue)") }
    didSet { print("Changed from \(oldValue)") }
}
```

### Initialization
```swift
// Basic initializer
init(id: String, name: String) {
    self.id = id
    self.name = name
}

// Failable initializer
init?(email: String) {
    guard isValidEmail(email) else { return nil }
    self.email = email
}

// Required initializer
required init(id: String) { self.id = id }
```

### Inheritance
```swift
class BaseMessage {
    let id: Int
    init(id: Int) { self.id = id }
    func display() { print("Message \(id)") }
}

class TextMessage: BaseMessage {
    let content: String
    init(id: Int, content: String) {
        self.content = content
        super.init(id: id)
    }
    override func display() { print("Text: \(content)") }
}
```

---

## Summary - Day 2 Part 3

In Day 2 Part 3, we explored:

1. **Structures vs Classes**: Value types vs reference types, when to use each
2. **Structure Fundamentals**: Value semantics, memberwise initializers, mutating methods
3. **Class Fundamentals**: Reference semantics, identity vs equality, shared instances
4. **Properties**: Stored properties, lazy properties, property wrappers
5. **Computed Properties**: Getters and setters, read-only properties, complex logic
6. **Property Observers**: willSet and didSet, responding to property changes
7. **Initialization**: Basic, failable, required, and convenience initializers
8. **Inheritance**: Subclassing, method overriding, type casting, preventing overrides

**Key Takeaways:**
- Choose structures for simple data models and value semantics
- Use classes for complex objects requiring inheritance and reference semantics
- Computed properties provide dynamic values without storage overhead
- Property observers enable reactive programming patterns
- Inheritance creates flexible, extensible class hierarchies
- Proper initialization ensures object validity and safety

**Completion**: This concludes Day 2 of the Swift study guide series, covering all fundamental concepts needed for building robust chat applications with Swift's type system, object-oriented features, and memory management patterns.

<function_calls>
<invoke name="manage_todo_list">
<parameter name="operation">write