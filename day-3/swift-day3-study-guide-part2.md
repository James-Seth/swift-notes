# 🎨 SwiftUI Views and Modifiers Study Guide - Part 2 (Chat App Edition)

> 🎯 **Learning Objective**: Master view modifiers, state management, and navigation for interactive chat interfaces

Continuing with view modifiers, state management, and data binding in SwiftUI through building dynamic, interactive chat application features.

## 📚 Table of Contents - Part 2
5. [View Modifiers](#5-view-modifiers) - Transforming views
6. [State Management](#6-state-management-state-binding) - Reactive data flow
7. [List and Navigation](#7-list-and-navigation) - Content organization
8. [Forms and Input Handling](#8-forms-and-input-handling) - User interaction

---

> 💡 **State-Driven UI**: SwiftUI automatically updates your interface when data changes!

## 5. View Modifiers

### Understanding View Modifiers

View modifiers are methods that transform a view by returning a new view with modified properties. They follow a functional programming approach where each modifier creates a new view instance.

**Key Concepts:**
- **Immutable**: Modifiers don't change the original view
- **Chainable**: Multiple modifiers can be chained together
- **Order matters**: The sequence of modifiers affects the final result
- **Type-safe**: Compile-time checking prevents invalid combinations

### Basic Modifiers

#### Text Styling Modifiers

```swift
struct ChatMessageStylingView: View {
    var body: some View {
        VStack(spacing: 20) {
            // Font modifiers
            Text("Welcome to ChatApp")
                .font(.largeTitle)
                .fontWeight(.bold)
                .italic()
            
            Text("Start connecting with friends")
                .font(.custom("Helvetica", size: 18))
                .fontWeight(.medium)
            
            // Color modifiers
            Text("You have 3 new messages")
                .foregroundColor(.blue)
                .background(Color.blue.opacity(0.1))
            
            // Combined styling
            Text("Premium User")
                .font(.caption)
                .fontWeight(.semibold)
                .foregroundColor(.white)
                .padding(.horizontal, 12)
                .padding(.vertical, 4)
                .background(Color.orange)
                .cornerRadius(12)
        }
        .padding()
    }
}
```

#### Layout and Spacing Modifiers

```swift
struct ChatMessageLayoutView: View {
    let message: String
    let isCurrentUser: Bool
    
    var body: some View {
        HStack {
            if isCurrentUser {
                Spacer()
            }
            
            Text(message)
                .padding(.horizontal, 16)        // Internal padding
                .padding(.vertical, 10)
                .background(
                    isCurrentUser ? Color.blue : Color.gray.opacity(0.3)
                )
                .foregroundColor(
                    isCurrentUser ? .white : .primary
                )
                .cornerRadius(18)
                .frame(maxWidth: 280, alignment: .leading)  // Maximum width
                .shadow(color: .black.opacity(0.1), radius: 2, x: 0, y: 1)
            
            if !isCurrentUser {
                Spacer()
            }
        }
        .padding(.horizontal)                    // Outer padding
        .padding(.vertical, 2)
    }
}
```

### Advanced Modifiers

#### Custom Button Styles

```swift
struct ChatButtonModifiers: View {
    @State private var isPressed = false
    
    var body: some View {
        VStack(spacing: 20) {
            // Primary button style
            Button("Send Message") {
                // Action
            }
            .font(.headline)
            .foregroundColor(.white)
            .frame(maxWidth: .infinity)
            .padding()
            .background(
                LinearGradient(
                    gradient: Gradient(colors: [Color.blue, Color.purple]),
                    startPoint: .leading,
                    endPoint: .trailing
                )
            )
            .cornerRadius(12)
            .shadow(color: .blue.opacity(0.3), radius: 5, x: 0, y: 3)
            .scaleEffect(isPressed ? 0.95 : 1.0)
            .animation(.easeInOut(duration: 0.1), value: isPressed)
            .onLongPressGesture(minimumDuration: 0, maximumDistance: .infinity, pressing: { pressing in
                isPressed = pressing
            }, perform: {})
            
            // Destructive button style
            Button("Delete Chat") {
                // Action
            }
            .font(.body)
            .foregroundColor(.red)
            .padding()
            .background(Color.red.opacity(0.1))
            .cornerRadius(8)
            .overlay(
                RoundedRectangle(cornerRadius: 8)
                    .stroke(Color.red.opacity(0.3), lineWidth: 1)
            )
        }
        .padding()
    }
}
```

#### Image Modifiers

```swift
struct ProfileImageModifiers: View {
    let imageUrl: String?
    let isOnline: Bool
    
    var body: some View {
        ZStack(alignment: .bottomTrailing) {
            // Profile image with modifiers
            AsyncImage(url: URL(string: imageUrl ?? "")) { image in
                image
                    .resizable()
                    .aspectRatio(contentMode: .fill)
            } placeholder: {
                Image(systemName: "person.circle.fill")
                    .foregroundColor(.gray)
                    .font(.system(size: 40))
            }
            .frame(width: 60, height: 60)
            .clipShape(Circle())
            .overlay(
                Circle()
                    .stroke(Color.white, lineWidth: 2)
            )
            .shadow(color: .black.opacity(0.2), radius: 3, x: 0, y: 2)
            
            // Online status indicator
            if isOnline {
                Circle()
                    .fill(Color.green)
                    .frame(width: 16, height: 16)
                    .overlay(
                        Circle()
                            .stroke(Color.white, lineWidth: 2)
                    )
                    .offset(x: 2, y: 2)
            }
        }
    }
}
```

### Modifier Order Importance

The order of modifiers matters because each modifier wraps the previous view:

```swift
struct ModifierOrderExample: View {
    var body: some View {
        VStack(spacing: 20) {
            // Background applied first, then padding
            Text("Background First")
                .background(Color.blue)
                .padding()
                .border(Color.red, width: 2)
            
            // Padding applied first, then background
            Text("Padding First")
                .padding()
                .background(Color.blue)
                .border(Color.red, width: 2)
        }
        .padding()
    }
}
```

---

## 6. State Management (@State, @Binding)

### Understanding State in SwiftUI

SwiftUI uses property wrappers to manage state and data flow. The framework automatically updates the UI when state changes.

**Property Wrappers for State:**
- **@State**: Local state owned by the view
- **@Binding**: Reference to state owned by parent view
- **@ObservedObject**: External state from ObservableObject
- **@StateObject**: Owned ObservableObject instance

### @State Property Wrapper

Use `@State` for simple local state that belongs to a specific view.

```swift
struct ChatInputView: View {
    @State private var messageText = ""
    @State private var isEmojiPickerShown = false
    @State private var selectedAttachment: AttachmentType?
    
    enum AttachmentType {
        case photo, video, document
    }
    
    var body: some View {
        VStack {
            // Message input field
            HStack {
                TextField("Type a message...", text: $messageText)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .onSubmit {
                        if !messageText.isEmpty {
                            sendMessage()
                        }
                    }
                
                Button(action: { isEmojiPickerShown.toggle() }) {
                    Image(systemName: "face.smiling")
                        .foregroundColor(.blue)
                }
                
                Button(action: sendMessage) {
                    Image(systemName: "paperplane.fill")
                        .foregroundColor(messageText.isEmpty ? .gray : .blue)
                }
                .disabled(messageText.isEmpty)
            }
            .padding()
            
            // Attachment options
            if isEmojiPickerShown {
                HStack(spacing: 20) {
                    AttachmentButton(type: .photo, selectedType: $selectedAttachment)
                    AttachmentButton(type: .video, selectedType: $selectedAttachment)
                    AttachmentButton(type: .document, selectedType: $selectedAttachment)
                }
                .padding()
                .background(Color(.systemGray6))
                .cornerRadius(12)
                .padding(.horizontal)
                .transition(.slide)
            }
        }
        .animation(.easeInOut, value: isEmojiPickerShown)
    }
    
    private func sendMessage() {
        print("Sending: \(messageText)")
        messageText = ""
        isEmojiPickerShown = false
    }
}

struct AttachmentButton: View {
    let type: ChatInputView.AttachmentType
    @Binding var selectedType: ChatInputView.AttachmentType?
    
    var body: some View {
        Button(action: { selectedType = type }) {
            VStack {
                Image(systemName: iconName)
                    .font(.title2)
                Text(title)
                    .font(.caption)
            }
            .foregroundColor(selectedType == type ? .white : .blue)
            .padding()
            .background(selectedType == type ? Color.blue : Color.clear)
            .cornerRadius(8)
        }
    }
    
    private var iconName: String {
        switch type {
        case .photo: return "camera.fill"
        case .video: return "video.fill"
        case .document: return "doc.fill"
        }
    }
    
    private var title: String {
        switch type {
        case .photo: return "Photo"
        case .video: return "Video"
        case .document: return "Document"
        }
    }
}
```

### @Binding Property Wrapper

Use `@Binding` when a child view needs to modify state owned by its parent.

```swift
struct ChatSettingsView: View {
    @State private var isNotificationsEnabled = true
    @State private var selectedTheme = ChatTheme.light
    @State private var fontSize = 16.0
    
    enum ChatTheme: String, CaseIterable {
        case light = "Light"
        case dark = "Dark"
        case auto = "Auto"
    }
    
    var body: some View {
        NavigationView {
            VStack(spacing: 20) {
                // Notifications toggle
                SettingsToggle(
                    title: "Push Notifications",
                    isEnabled: $isNotificationsEnabled
                )
                
                // Theme picker
                SettingsPicker(
                    title: "Theme",
                    selection: $selectedTheme,
                    options: ChatTheme.allCases
                )
                
                // Font size slider
                SettingsSlider(
                    title: "Font Size",
                    value: $fontSize,
                    range: 12...24
                )
                
                Spacer()
            }
            .padding()
            .navigationTitle("Chat Settings")
        }
    }
}

// Reusable settings components using @Binding
struct SettingsToggle: View {
    let title: String
    @Binding var isEnabled: Bool
    
    var body: some View {
        HStack {
            Text(title)
                .font(.body)
            
            Spacer()
            
            Toggle("", isOn: $isEnabled)
        }
        .padding()
        .background(Color(.systemGray6))
        .cornerRadius(12)
    }
}

struct SettingsPicker<T: Hashable & RawRepresentable>: View where T.RawValue == String {
    let title: String
    @Binding var selection: T
    let options: [T]
    
    var body: some View {
        VStack(alignment: .leading) {
            Text(title)
                .font(.headline)
                .padding(.bottom, 5)
            
            Picker(title, selection: $selection) {
                ForEach(options, id: \.self) { option in
                    Text(option.rawValue).tag(option)
                }
            }
            .pickerStyle(SegmentedPickerStyle())
        }
        .padding()
        .background(Color(.systemGray6))
        .cornerRadius(12)
    }
}

struct SettingsSlider: View {
    let title: String
    @Binding var value: Double
    let range: ClosedRange<Double>
    
    var body: some View {
        VStack(alignment: .leading) {
            HStack {
                Text(title)
                    .font(.headline)
                
                Spacer()
                
                Text("\(Int(value))")
                    .foregroundColor(.secondary)
            }
            
            Slider(value: $value, in: range, step: 1)
        }
        .padding()
        .background(Color(.systemGray6))
        .cornerRadius(12)
    }
}
```

### State Management Best Practices

1. **Use @State for local state**: Simple properties owned by the view
2. **Use @Binding for shared state**: When child views need to modify parent state
3. **Keep state minimal**: Only store what's necessary for the UI
4. **Private state**: Mark @State properties as private when possible

```swift
struct ChatRoomView: View {
    // Local state
    @State private var messages: [ChatMessage] = []
    @State private var newMessage = ""
    @State private var isLoading = false
    
    // Passed from parent
    let roomId: String
    
    var body: some View {
        VStack {
            // Messages list
            ScrollView {
                LazyVStack {
                    ForEach(messages) { message in
                        ChatMessageRow(message: message)
                    }
                }
            }
            
            // Input area
            ChatInputBar(
                text: $newMessage,
                isLoading: $isLoading,
                onSend: sendMessage
            )
        }
        .onAppear {
            loadMessages()
        }
    }
    
    private func sendMessage() {
        // Send message implementation
    }
    
    private func loadMessages() {
        // Load messages implementation
    }
}

struct ChatMessage: Identifiable {
    let id = UUID()
    let text: String
    let sender: String
    let timestamp: Date
}
```

---

## 7. List and Navigation

### List View

The `List` view efficiently displays scrollable collections of data.

#### Basic List Usage

```swift
struct ChatListView: View {
    let conversations = [
        Conversation(id: 1, name: "Alice Johnson", lastMessage: "See you tomorrow!", timestamp: Date()),
        Conversation(id: 2, name: "Work Team", lastMessage: "Meeting at 2 PM", timestamp: Date().addingTimeInterval(-3600)),
        Conversation(id: 3, name: "Family Group", lastMessage: "Happy birthday! 🎉", timestamp: Date().addingTimeInterval(-7200))
    ]
    
    var body: some View {
        NavigationView {
            List(conversations) { conversation in
                NavigationLink(destination: ChatDetailView(conversation: conversation)) {
                    ConversationRow(conversation: conversation)
                }
            }
            .navigationTitle("Messages")
            .navigationBarTitleDisplayMode(.large)
        }
    }
}

struct Conversation: Identifiable {
    let id: Int
    let name: String
    let lastMessage: String
    let timestamp: Date
    let unreadCount: Int = 0
    let isOnline: Bool = false
}

struct ConversationRow: View {
    let conversation: Conversation
    
    var body: some View {
        HStack {
            // Profile image
            Circle()
                .fill(Color.blue.opacity(0.3))
                .frame(width: 50, height: 50)
                .overlay(
                    Text(String(conversation.name.prefix(1)))
                        .font(.title2)
                        .fontWeight(.semibold)
                        .foregroundColor(.blue)
                )
            
            VStack(alignment: .leading, spacing: 4) {
                HStack {
                    Text(conversation.name)
                        .font(.headline)
                        .foregroundColor(.primary)
                    
                    Spacer()
                    
                    Text(timeString(from: conversation.timestamp))
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
                
                HStack {
                    Text(conversation.lastMessage)
                        .font(.subheadline)
                        .foregroundColor(.secondary)
                        .lineLimit(1)
                    
                    Spacer()
                    
                    if conversation.unreadCount > 0 {
                        Text("\(conversation.unreadCount)")
                            .font(.caption)
                            .fontWeight(.semibold)
                            .foregroundColor(.white)
                            .padding(.horizontal, 8)
                            .padding(.vertical, 4)
                            .background(Color.blue)
                            .clipShape(Capsule())
                    }
                }
            }
        }
        .padding(.vertical, 8)
    }
    
    private func timeString(from date: Date) -> String {
        let formatter = DateFormatter()
        formatter.dateStyle = .none
        formatter.timeStyle = .short
        return formatter.string(from: date)
    }
}
```

#### Advanced List Features

```swift
struct AdvancedChatListView: View {
    @State private var conversations: [Conversation] = sampleConversations
    @State private var searchText = ""
    @State private var isEditing = false
    
    var filteredConversations: [Conversation] {
        if searchText.isEmpty {
            return conversations
        } else {
            return conversations.filter { $0.name.localizedCaseInsensitiveContains(searchText) }
        }
    }
    
    var body: some View {
        NavigationView {
            VStack {
                // Search bar
                SearchBar(text: $searchText)
                
                // Conversations list
                List {
                    ForEach(filteredConversations) { conversation in
                        NavigationLink(destination: ChatDetailView(conversation: conversation)) {
                            ConversationRow(conversation: conversation)
                        }
                    }
                    .onDelete(perform: deleteConversations)
                    .onMove(perform: moveConversations)
                }
                .listStyle(PlainListStyle())
                .environment(\.editMode, isEditing ? .constant(.active) : .constant(.inactive))
            }
            .navigationTitle("Messages")
            .navigationBarTitleDisplayMode(.large)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button(isEditing ? "Done" : "Edit") {
                        withAnimation {
                            isEditing.toggle()
                        }
                    }
                }
                
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button(action: {}) {
                        Image(systemName: "square.and.pencil")
                    }
                }
            }
        }
    }
    
    private func deleteConversations(offsets: IndexSet) {
        conversations.remove(atOffsets: offsets)
    }
    
    private func moveConversations(from: IndexSet, to: Int) {
        conversations.move(fromOffsets: from, toOffset: to)
    }
}

struct SearchBar: View {
    @Binding var text: String
    
    var body: some View {
        HStack {
            Image(systemName: "magnifyingglass")
                .foregroundColor(.secondary)
            
            TextField("Search conversations", text: $text)
                .textFieldStyle(PlainTextFieldStyle())
            
            if !text.isEmpty {
                Button("Clear") {
                    text = ""
                }
                .foregroundColor(.blue)
                .font(.caption)
            }
        }
        .padding()
        .background(Color(.systemGray6))
        .cornerRadius(12)
        .padding(.horizontal)
    }
}
```

### Navigation

SwiftUI provides declarative navigation through `NavigationView` and `NavigationLink`.

```swift
struct ChatDetailView: View {
    let conversation: Conversation
    @State private var messages: [ChatMessage] = []
    @State private var newMessageText = ""
    
    var body: some View {
        VStack {
            // Messages
            ScrollView {
                LazyVStack {
                    ForEach(messages) { message in
                        MessageBubble(message: message)
                    }
                }
            }
            
            // Input area
            HStack {
                TextField("Message", text: $newMessageText)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                
                Button("Send") {
                    sendMessage()
                }
                .disabled(newMessageText.isEmpty)
            }
            .padding()
        }
        .navigationTitle(conversation.name)
        .navigationBarTitleDisplayMode(.inline)
        .toolbar {
            ToolbarItem(placement: .navigationBarTrailing) {
                Button("Info") {
                    // Show conversation info
                }
            }
        }
        .onAppear {
            loadMessages()
        }
    }
    
    private func sendMessage() {
        let message = ChatMessage(
            text: newMessageText,
            sender: "You",
            timestamp: Date()
        )
        messages.append(message)
        newMessageText = ""
    }
    
    private func loadMessages() {
        // Load sample messages
        messages = [
            ChatMessage(text: "Hello!", sender: "You", timestamp: Date().addingTimeInterval(-300)),
            ChatMessage(text: "Hi there! How are you?", sender: conversation.name, timestamp: Date().addingTimeInterval(-240)),
            ChatMessage(text: "I'm good, thanks for asking!", sender: "You", timestamp: Date().addingTimeInterval(-180))
        ]
    }
}

struct MessageBubble: View {
    let message: ChatMessage
    
    private var isCurrentUser: Bool {
        message.sender == "You"
    }
    
    var body: some View {
        HStack {
            if isCurrentUser {
                Spacer()
            }
            
            VStack(alignment: isCurrentUser ? .trailing : .leading) {
                Text(message.text)
                    .padding()
                    .background(isCurrentUser ? Color.blue : Color.gray.opacity(0.3))
                    .foregroundColor(isCurrentUser ? .white : .primary)
                    .cornerRadius(12)
                
                Text(timeString(from: message.timestamp))
                    .font(.caption2)
                    .foregroundColor(.secondary)
            }
            .frame(maxWidth: 250, alignment: isCurrentUser ? .trailing : .leading)
            
            if !isCurrentUser {
                Spacer()
            }
        }
        .padding(.horizontal)
        .padding(.vertical, 2)
    }
    
    private func timeString(from date: Date) -> String {
        let formatter = DateFormatter()
        formatter.timeStyle = .short
        return formatter.string(from: date)
    }
}
```

---

## 8. Forms and Input Handling

### Form View

SwiftUI's `Form` view provides a structured way to collect user input.

```swift
struct ChatProfileFormView: View {
    @State private var displayName = ""
    @State private var statusMessage = ""
    @State private var isAvailableForChat = true
    @State private var selectedTheme = Theme.auto
    @State private var notificationPreference = NotificationPreference.all
    
    enum Theme: String, CaseIterable {
        case light = "Light"
        case dark = "Dark"
        case auto = "Auto"
    }
    
    enum NotificationPreference: String, CaseIterable {
        case all = "All Messages"
        case mentions = "Mentions Only"
        case none = "None"
    }
    
    var body: some View {
        NavigationView {
            Form {
                // Profile section
                Section(header: Text("Profile")) {
                    HStack {
                        Image(systemName: "person.circle.fill")
                            .foregroundColor(.blue)
                            .font(.title)
                        
                        VStack(alignment: .leading) {
                            TextField("Display Name", text: $displayName)
                                .font(.headline)
                            
                            TextField("Status message", text: $statusMessage)
                                .font(.caption)
                                .foregroundColor(.secondary)
                        }
                    }
                    .padding(.vertical, 8)
                    
                    Toggle("Available for chat", isOn: $isAvailableForChat)
                }
                
                // Appearance section
                Section(header: Text("Appearance")) {
                    Picker("Theme", selection: $selectedTheme) {
                        ForEach(Theme.allCases, id: \.self) { theme in
                            Text(theme.rawValue).tag(theme)
                        }
                    }
                    .pickerStyle(MenuPickerStyle())
                }
                
                // Notifications section
                Section(header: Text("Notifications")) {
                    Picker("Notification Preference", selection: $notificationPreference) {
                        ForEach(NotificationPreference.allCases, id: \.self) { preference in
                            Text(preference.rawValue).tag(preference)
                        }
                    }
                    .pickerStyle(MenuPickerStyle())
                }
                
                // Actions section
                Section {
                    Button("Save Changes") {
                        saveProfile()
                    }
                    .foregroundColor(.blue)
                    
                    Button("Reset to Defaults") {
                        resetToDefaults()
                    }
                    .foregroundColor(.red)
                }
            }
            .navigationTitle("Edit Profile")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .navigationBarLeading) {
                    Button("Cancel") {
                        // Dismiss view
                    }
                }
                
                ToolbarItem(placement: .navigationBarTrailing) {
                    Button("Save") {
                        saveProfile()
                    }
                    .fontWeight(.semibold)
                }
            }
        }
    }
    
    private func saveProfile() {
        // Save profile logic
        print("Saving profile: \(displayName)")
    }
    
    private func resetToDefaults() {
        displayName = ""
        statusMessage = ""
        isAvailableForChat = true
        selectedTheme = .auto
        notificationPreference = .all
    }
}
```

### Advanced Form Controls

```swift
struct ChatRoomCreationForm: View {
    @State private var roomName = ""
    @State private var roomDescription = ""
    @State private var isPrivate = false
    @State private var maxParticipants = 50.0
    @State private var selectedCategory = RoomCategory.general
    @State private var allowedFileTypes: Set<FileType> = [.images, .documents]
    
    enum RoomCategory: String, CaseIterable {
        case general = "General"
        case work = "Work"
        case social = "Social"
        case gaming = "Gaming"
        case study = "Study"
    }
    
    enum FileType: String, CaseIterable {
        case images = "Images"
        case videos = "Videos"
        case documents = "Documents"
        case audio = "Audio"
    }
    
    var body: some View {
        NavigationView {
            Form {
                Section(header: Text("Room Details")) {
                    TextField("Room Name", text: $roomName)
                    
                    TextField("Description (optional)", text: $roomDescription, axis: .vertical)
                        .lineLimit(3...6)
                    
                    Picker("Category", selection: $selectedCategory) {
                        ForEach(RoomCategory.allCases, id: \.self) { category in
                            Text(category.rawValue).tag(category)
                        }
                    }
                }
                
                Section(header: Text("Privacy & Access")) {
                    Toggle("Private Room", isOn: $isPrivate)
                    
                    if !isPrivate {
                        VStack(alignment: .leading) {
                            Text("Maximum Participants: \(Int(maxParticipants))")
                                .font(.subheadline)
                            
                            Slider(value: $maxParticipants, in: 10...1000, step: 10)
                        }
                    }
                }
                
                Section(header: Text("Allowed File Types")) {
                    ForEach(FileType.allCases, id: \.self) { fileType in
                        Toggle(fileType.rawValue, isOn: Binding(
                            get: { allowedFileTypes.contains(fileType) },
                            set: { isSelected in
                                if isSelected {
                                    allowedFileTypes.insert(fileType)
                                } else {
                                    allowedFileTypes.remove(fileType)
                                }
                            }
                        ))
                    }
                }
                
                Section {
                    Button("Create Room") {
                        createRoom()
                    }
                    .disabled(roomName.isEmpty)
                    .foregroundColor(roomName.isEmpty ? .gray : .blue)
                }
            }
            .navigationTitle("New Chat Room")
            .navigationBarTitleDisplayMode(.inline)
        }
    }
    
    private func createRoom() {
        print("Creating room: \(roomName)")
        print("Private: \(isPrivate)")
        print("Max participants: \(Int(maxParticipants))")
        print("Allowed file types: \(allowedFileTypes)")
    }
}
```

### Input Validation

```swift
struct ValidatedChatForm: View {
    @State private var username = ""
    @State private var email = ""
    @State private var password = ""
    @State private var confirmPassword = ""
    
    private var isUsernameValid: Bool {
        username.count >= 3 && username.allSatisfy { $0.isLetter || $0.isNumber || $0 == "_" }
    }
    
    private var isEmailValid: Bool {
        email.contains("@") && email.contains(".")
    }
    
    private var isPasswordValid: Bool {
        password.count >= 8
    }
    
    private var doPasswordsMatch: Bool {
        password == confirmPassword && !password.isEmpty
    }
    
    private var isFormValid: Bool {
        isUsernameValid && isEmailValid && isPasswordValid && doPasswordsMatch
    }
    
    var body: some View {
        NavigationView {
            Form {
                Section(header: Text("Account Information")) {
                    VStack(alignment: .leading) {
                        TextField("Username", text: $username)
                        
                        if !username.isEmpty && !isUsernameValid {
                            Text("Username must be at least 3 characters and contain only letters, numbers, or underscores")
                                .font(.caption)
                                .foregroundColor(.red)
                        }
                    }
                    
                    VStack(alignment: .leading) {
                        TextField("Email", text: $email)
                            .keyboardType(.emailAddress)
                            .autocapitalization(.none)
                        
                        if !email.isEmpty && !isEmailValid {
                            Text("Please enter a valid email address")
                                .font(.caption)
                                .foregroundColor(.red)
                        }
                    }
                    
                    VStack(alignment: .leading) {
                        SecureField("Password", text: $password)
                        
                        if !password.isEmpty && !isPasswordValid {
                            Text("Password must be at least 8 characters")
                                .font(.caption)
                                .foregroundColor(.red)
                        }
                    }
                    
                    VStack(alignment: .leading) {
                        SecureField("Confirm Password", text: $confirmPassword)
                        
                        if !confirmPassword.isEmpty && !doPasswordsMatch {
                            Text("Passwords do not match")
                                .font(.caption)
                                .foregroundColor(.red)
                        }
                    }
                }
                
                Section {
                    Button("Create Account") {
                        createAccount()
                    }
                    .disabled(!isFormValid)
                    .foregroundColor(isFormValid ? .blue : .gray)
                }
            }
            .navigationTitle("Sign Up")
        }
    }
    
    private func createAccount() {
        print("Creating account for: \(username)")
    }
}
```

---

## Summary - Part 2

In Part 2, we explored advanced SwiftUI concepts:

1. **View Modifiers**: Transform views with chainable, order-dependent modifiers
2. **State Management**: Use @State for local state and @Binding for shared state
3. **List and Navigation**: Display collections and navigate between views
4. **Forms and Input**: Collect user input with validation and proper styling

**Key Takeaways:**
- Modifiers create new view instances and order matters
- State management enables reactive UI updates
- Lists efficiently display large collections of data
- Forms provide structured input collection with validation

**Next**: Part 3 will cover Animations, Gestures, Custom Views, and Performance Optimization with practical chat app examples.

// Sample data for examples
let sampleConversations = [
    Conversation(id: 1, name: "Alice Johnson", lastMessage: "See you tomorrow!", timestamp: Date()),
    Conversation(id: 2, name: "Bob Smith", lastMessage: "Thanks for the help!", timestamp: Date().addingTimeInterval(-1800)),
    Conversation(id: 3, name: "Work Team", lastMessage: "Meeting at 2 PM", timestamp: Date().addingTimeInterval(-3600))
]