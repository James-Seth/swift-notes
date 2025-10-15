# 📱 Swift Basics Study Guide - Part 2 (Chat App Edition)

> 🎯 **Learning Objective**: Master Swift's type system and data handling for robust chat applications

Continuing with data types, type safety, and numeric operations in Swift through practical chat application development.

## 📚 Table of Contents - Part 2
5. [Data Types](#5-data-types) - Swift's rich type system
6. [Type Safety and Type Inference](#6-type-safety-and-type-inference) - Compile-time protection
7. [Numeric Type Conversion](#7-numeric-type-conversion) - Safe number handling
8. [Type Aliases](#8-type-aliases) - Custom type naming

---

> 💡 **Building On**: This part builds on Part 1's constants, variables, and type annotations

## 5. Data Types

### 🏗️ Swift's Type System Overview

Swift provides a rich set of built-in data types that are optimized for safety and performance. Understanding these types is crucial for building robust chat applications.

### 🔢 Integer Types

Swift provides multiple integer types with different sizes and sign capabilities:

> 📊 **Signed Integers:** Can represent positive, negative, and zero values
> - `Int8`: -128 to 127
> - `Int16`: -32,768 to 32,767  
> - `Int32`: -2,147,483,648 to 2,147,483,647
> - `Int64`: -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807
> - `Int`: Platform-dependent (64-bit on modern systems)

> 📊 **Unsigned Integers:** Can only represent zero and positive values
> - `UInt8`: 0 to 255
> - `UInt16`: 0 to 65,535
> - `UInt32`: 0 to 4,294,967,295
> - `UInt64`: 0 to 18,446,744,073,709,551,615  
> - `UInt`: Platform-dependent (64-bit on modern systems)

#### 💬 Chat App Integer Examples

```swift
// Message and user management
let maxRoomNameLength: UInt8 = 50        // Room names limited to 50 chars
let maxParticipants: UInt16 = 10_000     // Large chat rooms
let messageID: UInt64 = 123_456_789      // Unique message identifier
let userRating: Int8 = -5                // User rating (-10 to +10)

// Accessing integer bounds
let minRating = Int8.min     // -128
let maxRating = Int8.max     // 127
let maxFileSize = UInt32.max // 4,294,967,295 bytes (~4GB)
```

### Floating-Point Types

**Float:** 32-bit floating-point number
- Precision: ~6 decimal digits
- Range: ±3.4 × 10^38
- Use when memory is constrained

**Double:** 64-bit floating-point number  
- Precision: ~15 decimal digits
- Range: ±1.7 × 10^308
- Swift's preferred floating-point type

#### Chat App Floating-Point Examples

```swift
// Progress and metrics
let uploadProgress: Double = 0.847        // File upload progress (84.7%)
let messageDeliveryTime: Float = 1.23     // Seconds to deliver message
let userLocationLat: Double = 37.7749     // GPS coordinates need precision
let userLocationLng: Double = -122.4194   

// Performance metrics
let averageResponseTime: Double = 0.156   // Server response time in seconds
let compressionRatio: Float = 0.73        // File compression ratio
```

### Boolean Type

Swift's `Bool` type represents true/false values and is essential for control flow and state management.

```swift
// User status and permissions
let isUserOnline: Bool = true
let hasAdminPrivileges: Bool = false
let isMessageEncrypted: Bool = true
let canSendFiles: Bool = false

// Feature flags
let isVoiceMessagingEnabled = true
let isDarkModeActive = false
let isNotificationSoundOn = true

// Conditional logic
if isUserOnline && hasAdminPrivileges {
    print("Admin user is online")
}
```

**Important:** Swift requires explicit boolean values. You cannot use integers (0/1) as booleans:

```swift
let count = 1
// This won't compile:
// if count { ... }

// Correct way:
if count > 0 {
    print("Count is positive")
}
```

### String Type

Strings in Swift are Unicode-compliant and provide powerful text manipulation capabilities.

#### Basic String Operations

```swift
// Basic string creation
let welcomeMessage = "Welcome to ChatApp!"
let appName = "ChatApp"
let version = "2.1.0"

// Multi-line strings
let termsOfService = """
By using this chat application, you agree to:
1. Use respectful language
2. Not share personal information
3. Report inappropriate behavior
"""

// Empty strings
let emptyMessage = ""
let anotherEmptyMessage = String()

// Checking if string is empty
if welcomeMessage.isEmpty {
    print("No welcome message set")
}
```

#### String Interpolation

String interpolation allows you to embed expressions within string literals:

```swift
let username = "Alice"
let messageCount = 42
let isOnline = true

// Basic interpolation
let greeting = "Hello, \(username)!"
let status = "You have \(messageCount) unread messages"

// Complex expressions
let detailedStatus = "User \(username) is \(isOnline ? "online" : "offline") with \(messageCount) messages"

// Formatting numbers
let progress = 0.847
let progressText = "Upload: \(String(format: "%.1f", progress * 100))%"
```

#### Unicode Support

Swift strings fully support Unicode, making international chat apps possible:

```swift
// Emoji support
let reactionEmojis = "👍👎❤️😂😮😢😡"
let statusEmoji = "🟢"  // Online indicator

// International text
let greetings = [
    "en": "Hello!",
    "es": "¡Hola!",
    "fr": "Bonjour!",
    "zh": "你好!",
    "ar": "مرحبا!",
    "ru": "Привет!"
]

// Mixed content
let mixedMessage = "Meeting at 3pm 📅 Don't be late! ⏰"
```

### Character Type

Swift's `Character` type represents a single Unicode character:

```swift
// Individual characters
let exclamation: Character = "!"
let heartEmoji: Character = "❤️"
let letterA: Character = "A"

// Building strings from characters
let chars: [Character] = ["H", "e", "l", "l", "o"]
let greeting = String(chars)  // "Hello"

// Iterating through string characters
let message = "Hi there!"
for char in message {
    print(char)  // H, i, space, t, h, e, r, e, !
}
```

### Common Pitfalls - Data Types

**❌ Common Mistakes:**
```swift
// Mistake 1: Using wrong integer type for the data range
let userAge: UInt8 = 200    // Could exceed 255, might overflow
let fileSize: Int8 = 1000   // Definitely overflows (-128 to 127)

// Mistake 2: Using integers when floating-point is needed
let progress: Int = 75      // Should be 0.75 (percentage as decimal)
let rating: Int = 4         // Loses precision if 4.5 stars possible

// Mistake 3: Force unwrapping string operations
let userInput = "abc"
let number = Int(userInput)!  // Crashes if conversion fails

// Mistake 4: Not considering Unicode in string operations
let text = "👨‍👩‍👧‍👦"  // Family emoji (actually 4 Unicode scalars)
let charCount = text.count    // Returns 1, not 4 (correct behavior)
let byteLength = text.utf8.count  // Different from character count
```

**✅ Better Approaches:**
```swift
// Choose appropriate integer types
let userAge: UInt8 = 25     // Good for ages (0-255 range)
let fileSize: UInt64 = 1000 // Good for file sizes (large range)

// Use floating-point for fractional values
let progress: Double = 0.75 // Percentage as decimal (0.0-1.0)
let rating: Double = 4.5    // Allows fractional ratings

// Safe string conversions
let userInput = "abc"
if let number = Int(userInput) {
    print("Valid number: \(number)")
} else {
    print("Invalid number format")
}

// Understand Unicode character handling
let text = "Hello 👋"
let displayLength = text.count        // User-perceived characters
let storageSize = text.utf8.count     // Bytes needed for storage
```

---

## 6. Type Safety and Type Inference

### Understanding Type Safety

Swift is a type-safe language, which means:
- **Compile-time checking**: Type mismatches are caught before your app runs
- **No implicit conversions**: You must be explicit about type conversions
- **Runtime safety**: Prevents crashes from type-related errors

#### Type Safety in Action

```swift
// These won't compile - type safety prevents errors
let messageCount: Int = 10
let progress: Double = 0.5

// This won't work:
// let result = messageCount + progress  // Error: Cannot add Int and Double

// Correct approach:
let result = Double(messageCount) + progress  // Explicit conversion
```

### Type Inference

Swift can automatically determine types based on the values you provide:

```swift
// Swift infers these types automatically
let userID = 12345              // Inferred as Int
let serverVersion = 2.1         // Inferred as Double
let isConnected = true          // Inferred as Bool
let welcomeText = "Welcome!"    // Inferred as String

// Mixed numeric expressions
let calculation = 3 + 0.14159   // Inferred as Double (due to decimal)
let timeInSeconds = 5 * 60      // Inferred as Int
```

#### When Inference Isn't Enough

Sometimes you need to be explicit about types:

```swift
// Want Float instead of Double
let progress: Float = 0.5

// Want UInt instead of Int
let participantCount: UInt = 100

// Empty collections need type annotations
var usernames: [String] = []
var userRoles: [String: String] = [:]
var uniqueIDs: Set<Int> = []
```

### Numeric Literals and Inference

Swift supports various numeric literal formats:

#### Integer Literals

```swift
// Different number systems
let decimal = 17
let binary = 0b10001        // 17 in binary
let octal = 0o21           // 17 in octal
let hexadecimal = 0x11     // 17 in hexadecimal

// Chat app examples
let messageFlags = 0b1010_1100    // Binary for bit flags
let colorCode = 0xFF5733          // Hex color code
let permissions = 0o755           // Unix-style permissions
```

#### Floating-Point Literals

```swift
// Standard decimal notation
let progress = 12.1875

// Scientific notation
let lightSpeed = 2.998e8        // 2.998 × 10^8 m/s
let smallValue = 1.25e-4        // 0.000125

// Hexadecimal floating-point
let hexFloat = 0xC.3p0          // 12.1875 in hex
```

#### Formatting for Readability

Swift allows underscores in numeric literals for better readability:

```swift
// Large numbers
let maxUsers = 1_000_000        // One million users
let serverCapacity = 50_000     // Server message capacity
let fileSize = 1_048_576        // 1 MB in bytes

// Decimal numbers
let precisePi = 3.141_592_653_589_793
let exchangeRate = 1_234.567_89
```

### Common Pitfalls - Type Safety and Type Inference

**❌ Common Mistakes:**
```swift
// Mistake 1: Mixing types without explicit conversion
let messageCount: Int = 10
let progress: Double = 0.5
// let result = messageCount + progress  // Error: type mismatch

// Mistake 2: Assuming type inference chooses what you want
let percentage = 75          // Inferred as Int, but you wanted Double
let userID = 123456789012345 // Might overflow Int on 32-bit systems

// Mistake 3: Not being explicit with collection types
var numbers = []             // Error: cannot infer type
var mixedData = [1, "hello"] // Error: arrays must be homogeneous

// Mistake 4: Wrong literal format
let binary = 0b11111111111111111111111111111111111  // Too long
let hex = 0xGG              // Invalid hex digits
```

**✅ Better Approaches:**
```swift
// Explicit type conversion
let messageCount: Int = 10
let progress: Double = 0.5
let result = Double(messageCount) + progress  // Clear intent

// Be explicit about desired types
let percentage: Double = 75  // Explicitly Double for calculations
let userID: Int64 = 123456789012345  // Safe for large numbers

// Specify collection types
var numbers: [Int] = []      // Clear type for empty array
var userInfo: [String: Any] = [:]  // Mixed value types allowed

// Proper literal formats
let maxValue: UInt32 = 0xFFFFFFFF   // Correct hex format
let permissions: Int = 0o755        // Valid octal format
```

---

## 7. Numeric Type Conversion

### Why Explicit Conversion?

Swift requires explicit conversion between numeric types to prevent data loss and make your intentions clear:

```swift
let smallNumber: UInt8 = 250
let largeNumber: UInt16 = 1000

// This won't compile:
// let combined = smallNumber + largeNumber

// Explicit conversion required:
let combined = UInt16(smallNumber) + largeNumber
```

### Integer Conversions

#### Safe Conversions (No Data Loss)

```swift
// Converting to larger types (always safe)
let roomCount: UInt8 = 25
let totalRooms: UInt16 = UInt16(roomCount)  // Safe: 25 fits in UInt16

let messageID: UInt32 = 12345
let longMessageID: UInt64 = UInt64(messageID)  // Safe: always fits
```

#### Potentially Unsafe Conversions

```swift
// Converting to smaller types (can lose data)
let largeUserCount: UInt32 = 70000
let smallUserCount: UInt16 = UInt16(largeUserCount)  // Truncates if > 65535

// Better approach with bounds checking
let maxUserCount: UInt32 = 70000
let safeUserCount: UInt16

if maxUserCount <= UInt16.max {
    safeUserCount = UInt16(maxUserCount)
} else {
    safeUserCount = UInt16.max  // Cap at maximum value
    print("Warning: User count capped at \(UInt16.max)")
}
```

### Integer to Floating-Point Conversion

Converting integers to floating-point is generally safe:

```swift
// Chat app timing examples
let secondsElapsed = 125
let minutesElapsed = Double(secondsElapsed) / 60.0  // 2.083... minutes

let messageCount = 1500
let messagesPerSecond = Double(messageCount) / 3600.0  // Messages per hour

// File size conversions
let fileSizeBytes = 2_048_576
let fileSizeMB = Double(fileSizeBytes) / (1024.0 * 1024.0)  // 2.0 MB
```

### Floating-Point to Integer Conversion

Converting floating-point to integers truncates the decimal portion:

```swift
// Progress calculations
let uploadProgress = 87.6  // 87.6% complete
let progressInt = Int(uploadProgress)  // 87 (truncated)

// Rating systems
let userRating = 4.8
let starsToShow = Int(userRating)  // 4 stars

// Negative numbers
let temperature = -3.9
let roundedTemp = Int(temperature)  // -3 (truncates toward zero)
```

#### Rounding vs Truncation

```swift
import Foundation

let rating = 4.6

// Truncation (default conversion)
let truncated = Int(rating)  // 4

// Proper rounding
let rounded = Int(rating.rounded())  // 5
let roundedDown = Int(rating.rounded(.down))  // 4
let roundedUp = Int(rating.rounded(.up))    // 5
```

### Practical Chat App Examples

```swift
// Message timing conversions
let timestampSeconds: Double = 1634567890.123
let timestampMilliseconds = Int64(timestampSeconds * 1000)

// File size display
let fileSizeBytes: UInt64 = 15_728_640
let fileSizeKB = Double(fileSizeBytes) / 1024.0        // 15360.0 KB
let fileSizeMB = fileSizeKB / 1024.0                   // 15.0 MB

// User statistics
let totalMessages: UInt32 = 1_234_567
let messagesPerDay = Double(totalMessages) / 365.0     // Average per day

// Percentage calculations
let unreadCount = 23
let totalCount = 150
let unreadPercentage = (Double(unreadCount) / Double(totalCount)) * 100.0  // 15.33%
```

### Common Pitfalls - Numeric Type Conversion

**❌ Common Mistakes:**
```swift
// Mistake 1: Losing precision with unnecessary conversions
let preciseValue: Double = 3.14159265359
let rounded: Float = Float(preciseValue)  // Loses precision
let backToDouble: Double = Double(rounded)  // 3.141592741012573

// Mistake 2: Not handling potential overflow
let largeValue: UInt64 = 18_446_744_073_709_551_615  // UInt64.max
let smallValue: UInt32 = UInt32(largeValue)  // Truncates to 4294967295

// Mistake 3: Truncation when rounding is intended
let userRating: Double = 4.7
let displayStars: Int = Int(userRating)  // 4 (should probably be 5)

// Mistake 4: Multiple unnecessary conversions
let messageCount: Int = 100
let percentage = Double(Int(Double(messageCount) * 0.85))  // Overly complex
```

**✅ Better Approaches:**
```swift
// Preserve precision when possible
let preciseValue: Double = 3.14159265359
// Only convert when necessary for specific APIs
if needsFloat {
    let floatValue = Float(preciseValue)  // Explicit precision trade-off
}

// Safe conversion with bounds checking
let largeValue: UInt64 = 1_000_000
let smallValue: UInt32 = largeValue <= UInt32.max ? UInt32(largeValue) : UInt32.max

// Proper rounding for user display
let userRating: Double = 4.7
let displayStars: Int = Int(userRating.rounded())  // 5 (proper rounding)

// Simplify conversion chains
let messageCount: Int = 100
let percentage = Double(messageCount) * 0.85  // Direct calculation
```

---

## 8. Type Aliases

### Purpose of Type Aliases

Type aliases create alternative names for existing types, making your code more readable and maintainable:

```swift
typealias NewName = ExistingType
```

### Benefits

1. **Semantic clarity**: Makes the purpose of a type obvious
2. **Consistency**: Ensures same types are used throughout codebase
3. **Maintainability**: Easy to change underlying type in one place
4. **Documentation**: Self-documenting code

### Chat App Type Aliases

#### User and Identity Management

```swift
typealias UserID = String
typealias ChatRoomID = String
typealias MessageID = UInt64
typealias Timestamp = Double

// Usage in chat app
let currentUser: UserID = "user_alice_2023"
let privateRoom: ChatRoomID = "room_dev_team"
let latestMessage: MessageID = 9_876_543_210
let messageSentAt: Timestamp = Date().timeIntervalSince1970
```

#### Network and API Types

```swift
typealias HTTPStatusCode = Int
typealias APIResponse = [String: Any]
typealias RequestHeaders = [String: String]
typealias JSONData = Data

// Implementation
func handleResponse(status: HTTPStatusCode, data: APIResponse) {
    switch status {
    case 200:
        print("Success: \(data)")
    case 401:
        print("Unauthorized access")
    default:
        print("Error code: \(status)")
    }
}
```

#### Measurement and Metrics

```swift
typealias Bytes = UInt64
typealias Percentage = Double
typealias Milliseconds = Int
typealias Coordinates = (latitude: Double, longitude: Double)

// File handling
let maxFileSize: Bytes = 25_000_000  // 25 MB
let uploadProgress: Percentage = 0.847  // 84.7%
let responseTime: Milliseconds = 156

// Location sharing
let userLocation: Coordinates = (37.7749, -122.4194)
```

#### Collection Type Aliases

```swift
typealias UserList = [UserID]
typealias MessageHistory = [MessageID]
typealias UserPermissions = [UserID: Bool]
typealias RoomParticipants = Set<UserID>

// Chat room management
var activeUsers: UserList = ["alice", "bob", "charlie"]
var messageArchive: MessageHistory = []
var adminUsers: UserPermissions = [
    "alice": true,
    "bob": false,
    "charlie": true
]
var roomMembers: RoomParticipants = ["alice", "bob"]
```

### Advanced Type Alias Examples

#### Function Type Aliases

```swift
// Completion handlers
typealias MessageSentCallback = (Bool, Error?) -> Void
typealias UserListCallback = ([UserID]) -> Void
typealias ValidationFunction = (String) -> Bool

// Message validation
let messageValidator: ValidationFunction = { message in
    return message.count > 0 && message.count <= 280
}

// Async operations
func sendMessage(text: String, completion: MessageSentCallback) {
    // Send message implementation
    completion(true, nil)  // Success
}
```

#### Generic Type Aliases

```swift
typealias Result<T> = Swift.Result<T, Error>
typealias Promise<T> = (Result<T>) -> Void

// API responses
typealias UserResult = Result<UserProfile>
typealias MessageResult = Result<[ChatMessage]>

// Usage
func fetchUserProfile(completion: Promise<UserProfile>) {
    // Fetch implementation
    let profile = UserProfile(name: "Alice")
    completion(.success(profile))
}
```

### When to Use Type Aliases

**Good Use Cases:**
```swift
// Clarify purpose
typealias Temperature = Double
typealias UserAge = Int
typealias FilePath = String

// Complex types
typealias ConfigurationDictionary = [String: [String: Any]]
typealias NetworkCompletionHandler = (Data?, URLResponse?, Error?) -> Void

// Domain-specific terminology
typealias ChatRoomConfiguration = [String: Any]
typealias MessageEncryptionKey = Data
```

**Avoid Overuse:**
```swift
// Don't create aliases for simple, clear types
// typealias Name = String  // "String" is already clear enough
// typealias Count = Int    // "Int" is sufficient

// Instead, use meaningful context
typealias DisplayName = String    // Better: shows specific purpose
typealias MessageCount = Int      // Better: domain-specific
```

### Common Pitfalls - Type Aliases

**❌ Common Mistakes:**
```swift
// Mistake 1: Over-aliasing simple types
typealias Name = String        // Unnecessary
typealias Count = Int          // Adds no value
typealias Flag = Bool          // Too generic

// Mistake 2: Inconsistent alias usage
typealias UserID = String
let user1: UserID = "alice"
let user2: String = "bob"      // Should use UserID for consistency

// Mistake 3: Confusing or misleading aliases
typealias Speed = String       // Speed should be numeric, not String
typealias Size = Bool          // Size should be numeric, not Boolean

// Mistake 4: Creating too many similar aliases
typealias UserName = String
typealias DisplayName = String
typealias FullName = String    // All essentially the same thing
```

**✅ Better Approaches:**
```swift
// Use aliases for complex or meaningful types
typealias JSONDictionary = [String: Any]    // Clarifies purpose
typealias CompletionHandler = (Bool, Error?) -> Void  // Simplifies syntax

// Be consistent with alias usage
typealias UserID = String
let user1: UserID = "alice"
let user2: UserID = "bob"      // Consistent typing

// Aliases should match their semantic meaning
typealias Speed = Double       // Numeric type for speed
typealias FileSize = UInt64    // Appropriate type for size

// Consolidate similar concepts
typealias UserIdentifier = String  // One alias for all user identification
// Use context to distinguish: displayName, loginName, etc.
```

---

## Quick Reference - Part 2

### Data Types
```swift
// Integer types
let smallInt: Int8 = 127       // -128 to 127
let bigInt: Int64 = 9_223_372_036_854_775_807

// Floating-point types
let precise: Double = 3.14159  // 64-bit, ~15 digits
let compact: Float = 3.14      // 32-bit, ~6 digits

// String and Character
let text = "Hello, 世界! 👋"    // Unicode support
let char: Character = "A"      // Single character
```

### Type Safety & Inference
```swift
let inferred = 42              // Int (inferred)
let explicit: Double = 42      // Double (explicit)
let result = 3 + 0.14         // Double (mixed expression)
```

### Numeric Conversion
```swift
let int: Int = 42
let double = Double(int)       // Safe: Int → Double
let back = Int(double)         // Truncates: Double → Int
let rounded = Int(double.rounded())  // Proper rounding
```

### Type Aliases
```swift
typealias UserID = String      // Simple alias
typealias Handler = (Bool) -> Void  // Function type alias
typealias JSONData = [String: Any]  // Complex type alias
```

---

## Summary - Part 2

In Part 2, we explored:

1. **Data Types**: Swift's rich type system including integers, floating-point, booleans, and strings
2. **Type Safety**: How Swift prevents type-related errors at compile time
3. **Type Inference**: Swift's ability to automatically determine types
4. **Numeric Conversion**: Safe and explicit type conversion between numeric types
5. **Type Aliases**: Creating meaningful names for existing types to improve code clarity

**Key Takeaways:**
- Swift prioritizes safety through strong typing
- Always be explicit about type conversions
- Use type aliases to make code more readable and maintainable
- Leverage type inference when it makes code cleaner

**Next**: Part 3 will cover Tuples, Optionals, Error Handling, and Assertions with comprehensive explanations and practical examples.