# 🎨 SwiftUI Views and Modifiers Study Guide - Part 3 (Chat App Edition)

> 🎯 **Learning Objective**: Master advanced SwiftUI features for polished, production-ready chat applications

Completing the SwiftUI fundamentals with animations, gestures, custom views, and performance optimization for professional-grade chat application development.

## 📚 Table of Contents - Part 3
9. [Animations and Transitions](#9-animations-and-transitions) - Smooth interactions
10. [Gestures and User Interactions](#10-gestures-and-user-interactions) - Touch handling
11. [Custom Views and ViewModifiers](#11-custom-views-and-viewmodifiers) - Reusable components
12. [Performance Optimization and Best Practices](#12-performance-optimization-and-best-practices) - Production readiness

---

> 💡 **Polish & Performance**: Animations and gestures make your app feel alive and responsive!

## 9. Animations and Transitions

### Understanding SwiftUI Animations

SwiftUI provides a powerful animation system that automatically animates changes to view properties. Animations are declarative and work by interpolating between state changes.

**Key Animation Concepts:**
- **Implicit animations**: Applied to view changes automatically
- **Explicit animations**: Triggered by specific state changes
- **Transitions**: Animations for view insertion/removal
- **Timing curves**: Control animation pacing (linear, ease-in, etc.)

### Basic Animations

#### Implicit Animations

```swift
struct ChatMessageAnimation: View {
    @State private var isLiked = false
    @State private var likeCount = 42
    
    var body: some View {
        VStack(spacing: 20) {
            // Message with animated like button
            HStack {
                VStack(alignment: .leading) {
                    Text("Hey everyone! Check out this new feature 🚀")
                        .padding()
                        .background(Color.blue.opacity(0.1))
                        .cornerRadius(12)
                    
                    HStack {
                        Button(action: toggleLike) {
                            Image(systemName: isLiked ? "heart.fill" : "heart")
                                .foregroundColor(isLiked ? .red : .gray)
                                .font(.title2)
                                .scaleEffect(isLiked ? 1.2 : 1.0)  // Animated scale
                        }
                        
                        Text("\(likeCount)")
                            .foregroundColor(.secondary)
                    }
                }
                
                Spacer()
            }
            .padding()
        }
        .animation(.spring(response: 0.5, dampingFraction: 0.6), value: isLiked)
    }
    
    private func toggleLike() {
        isLiked.toggle()
        likeCount += isLiked ? 1 : -1
    }
}
```

#### Explicit Animations

```swift
struct ChatTypingIndicator: View {
    @State private var isTyping = false
    @State private var dotScale: [CGFloat] = [1.0, 1.0, 1.0]
    
    var body: some View {
        HStack {
            Text("Alice is typing")
                .font(.caption)
                .foregroundColor(.secondary)
            
            HStack(spacing: 4) {
                ForEach(0..<3, id: \.self) { index in
                    Circle()
                        .fill(Color.gray)
                        .frame(width: 6, height: 6)
                        .scaleEffect(dotScale[index])
                }
            }
        }
        .padding(.horizontal)
        .opacity(isTyping ? 1.0 : 0.0)
        .onAppear {
            startTypingAnimation()
        }
        .onTapGesture {
            isTyping.toggle()
            if isTyping {
                startTypingAnimation()
            }
        }
    }
    
    private func startTypingAnimation() {
        guard isTyping else { return }
        
        for index in 0..<3 {
            withAnimation(
                Animation.easeInOut(duration: 0.6)
                    .repeatForever()
                    .delay(Double(index) * 0.2)
            ) {
                dotScale[index] = 1.5
            }
        }
    }
}
```

### Advanced Animations

#### Message Send Animation

```swift
struct AnimatedMessageSend: View {
    @State private var messageText = ""
    @State private var sentMessages: [SentMessage] = []
    @State private var isButtonPressed = false
    
    struct SentMessage: Identifiable {
        let id = UUID()
        let text: String
        let timestamp = Date()
    }
    
    var body: some View {
        VStack {
            // Messages list
            ScrollView {
                LazyVStack {
                    ForEach(sentMessages) { message in
                        MessageBubbleWithAnimation(message: message)
                    }
                }
            }
            
            // Input area
            HStack {
                TextField("Type a message...", text: $messageText)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                
                Button(action: sendMessage) {
                    Image(systemName: "paperplane.fill")
                        .foregroundColor(.white)
                        .frame(width: 40, height: 40)
                        .background(
                            Circle()
                                .fill(messageText.isEmpty ? Color.gray : Color.blue)
                                .scaleEffect(isButtonPressed ? 0.9 : 1.0)
                        )
                }
                .disabled(messageText.isEmpty)
                .animation(.easeInOut(duration: 0.1), value: isButtonPressed)
                .onLongPressGesture(minimumDuration: 0, maximumDistance: .infinity, pressing: { pressing in
                    isButtonPressed = pressing
                }, perform: {})
            }
            .padding()
        }
    }
    
    private func sendMessage() {
        guard !messageText.isEmpty else { return }
        
        let newMessage = SentMessage(text: messageText)
        
        // Animate message addition
        withAnimation(.spring()) {
            sentMessages.append(newMessage)
        }
        
        messageText = ""
    }
}

struct MessageBubbleWithAnimation: View {
    let message: AnimatedMessageSend.SentMessage
    @State private var showMessage = false
    
    var body: some View {
        HStack {
            Spacer()
            
            VStack(alignment: .trailing) {
                Text(message.text)
                    .padding()
                    .background(Color.blue)
                    .foregroundColor(.white)
                    .cornerRadius(18)
                    .scaleEffect(showMessage ? 1.0 : 0.5)
                    .opacity(showMessage ? 1.0 : 0.0)
                
                Text(timeString(from: message.timestamp))
                    .font(.caption2)
                    .foregroundColor(.secondary)
                    .opacity(showMessage ? 1.0 : 0.0)
            }
        }
        .padding(.horizontal)
        .onAppear {
            withAnimation(.spring(response: 0.6, dampingFraction: 0.8)) {
                showMessage = true
            }
        }
    }
    
    private func timeString(from date: Date) -> String {
        let formatter = DateFormatter()
        formatter.timeStyle = .short
        return formatter.string(from: date)
    }
}
```

### Transitions

Transitions animate the insertion and removal of views.

```swift
struct ChatNotificationBanner: View {
    @State private var showNotification = false
    @State private var notificationMessage = ""
    
    var body: some View {
        VStack {
            // Notification banner
            if showNotification {
                HStack {
                    Image(systemName: "bell.fill")
                        .foregroundColor(.orange)
                    
                    Text(notificationMessage)
                        .font(.subheadline)
                        .foregroundColor(.primary)
                    
                    Spacer()
                    
                    Button("Dismiss") {
                        withAnimation(.easeOut(duration: 0.3)) {
                            showNotification = false
                        }
                    }
                    .font(.caption)
                    .foregroundColor(.blue)
                }
                .padding()
                .background(Color.orange.opacity(0.1))
                .cornerRadius(12)
                .padding(.horizontal)
                .transition(.asymmetric(
                    insertion: .move(edge: .top).combined(with: .opacity),
                    removal: .move(edge: .top).combined(with: .opacity)
                ))
            }
            
            Spacer()
            
            // Demo buttons
            VStack(spacing: 15) {
                Button("Show Message Notification") {
                    showMessageNotification()
                }
                
                Button("Show Call Notification") {
                    showCallNotification()
                }
            }
            .padding()
        }
    }
    
    private func showMessageNotification() {
        notificationMessage = "New message from Alice"
        withAnimation(.spring()) {
            showNotification = true
        }
        
        // Auto-dismiss after 3 seconds
        DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
            withAnimation(.easeOut(duration: 0.3)) {
                showNotification = false
            }
        }
    }
    
    private func showCallNotification() {
        notificationMessage = "Incoming call from Bob"
        withAnimation(.spring()) {
            showNotification = true
        }
    }
}
```

---

## 10. Gestures and User Interactions

### Basic Gestures

SwiftUI provides built-in gesture recognizers for common interactions.

#### Tap Gestures

```swift
struct ChatReactionView: View {
    @State private var selectedReaction: Reaction?
    @State private var reactionCounts: [Reaction: Int] = [
        .like: 5,
        .love: 2,
        .laugh: 1,
        .wow: 0,
        .sad: 0,
        .angry: 0
    ]
    
    enum Reaction: String, CaseIterable {
        case like = "👍"
        case love = "❤️"
        case laugh = "😂"
        case wow = "😮"
        case sad = "😢"
        case angry = "😡"
    }
    
    var body: some View {
        VStack(spacing: 20) {
            // Message
            HStack {
                VStack(alignment: .leading) {
                    Text("Check out this amazing sunset photo!")
                        .padding()
                        .background(Color.blue.opacity(0.1))
                        .cornerRadius(12)
                    
                    // Reaction picker
                    HStack {
                        ForEach(Reaction.allCases, id: \.self) { reaction in
                            ReactionButton(
                                reaction: reaction,
                                count: reactionCounts[reaction] ?? 0,
                                isSelected: selectedReaction == reaction
                            ) {
                                selectReaction(reaction)
                            }
                        }
                    }
                }
                
                Spacer()
            }
            .padding()
        }
    }
    
    private func selectReaction(_ reaction: Reaction) {
        // Remove previous reaction
        if let previousReaction = selectedReaction {
            reactionCounts[previousReaction] = max(0, (reactionCounts[previousReaction] ?? 0) - 1)
        }
        
        // Add new reaction
        if selectedReaction == reaction {
            selectedReaction = nil
        } else {
            selectedReaction = reaction
            reactionCounts[reaction] = (reactionCounts[reaction] ?? 0) + 1
        }
    }
}

struct ReactionButton: View {
    let reaction: ChatReactionView.Reaction
    let count: Int
    let isSelected: Bool
    let action: () -> Void
    
    @State private var isPressed = false
    
    var body: some View {
        Button(action: action) {
            VStack(spacing: 2) {
                Text(reaction.rawValue)
                    .font(.title3)
                
                if count > 0 {
                    Text("\(count)")
                        .font(.caption2)
                        .foregroundColor(.secondary)
                }
            }
            .padding(.horizontal, 8)
            .padding(.vertical, 4)
            .background(
                RoundedRectangle(cornerRadius: 8)
                    .fill(isSelected ? Color.blue.opacity(0.2) : Color.clear)
            )
            .scaleEffect(isPressed ? 0.9 : 1.0)
        }
        .animation(.easeInOut(duration: 0.1), value: isPressed)
        .onLongPressGesture(minimumDuration: 0, maximumDistance: .infinity, pressing: { pressing in
            isPressed = pressing
        }, perform: {})
    }
}
```

#### Drag Gestures

```swift
struct SwipeableMessageRow: View {
    let message: String
    let sender: String
    @State private var offset = CGSize.zero
    @State private var showReplyOptions = false
    
    var body: some View {
        ZStack {
            // Background actions (revealed on swipe)
            HStack {
                // Reply action
                Button(action: replyToMessage) {
                    VStack {
                        Image(systemName: "arrowshape.turn.up.left.fill")
                        Text("Reply")
                            .font(.caption)
                    }
                    .foregroundColor(.blue)
                    .frame(width: 60)
                }
                
                // More actions
                Button(action: showMoreOptions) {
                    VStack {
                        Image(systemName: "ellipsis")
                        Text("More")
                            .font(.caption)
                    }
                    .foregroundColor(.gray)
                    .frame(width: 60)
                }
                
                Spacer()
            }
            .opacity(offset.width < -50 ? 1.0 : 0.0)
            
            // Main message content
            HStack {
                VStack(alignment: .leading, spacing: 4) {
                    Text(sender)
                        .font(.caption)
                        .fontWeight(.semibold)
                        .foregroundColor(.secondary)
                    
                    Text(message)
                        .padding()
                        .background(Color.gray.opacity(0.1))
                        .cornerRadius(12)
                }
                
                Spacer()
            }
            .offset(offset)
            .gesture(
                DragGesture()
                    .onChanged { value in
                        // Only allow left swipe
                        if value.translation.width < 0 {
                            offset = value.translation
                        }
                    }
                    .onEnded { value in
                        withAnimation(.spring()) {
                            if offset.width < -100 {
                                // Trigger action
                                replyToMessage()
                                offset = .zero
                            } else if offset.width < -50 {
                                // Snap to action position
                                offset = CGSize(width: -120, height: 0)
                            } else {
                                // Snap back
                                offset = .zero
                            }
                        }
                    }
            )
        }
        .padding(.horizontal)
        .onTapGesture {
            // Reset offset on tap
            withAnimation(.spring()) {
                offset = .zero
            }
        }
    }
    
    private func replyToMessage() {
        print("Replying to: \(message)")
        withAnimation(.spring()) {
            offset = .zero
        }
    }
    
    private func showMoreOptions() {
        print("Showing more options for: \(message)")
    }
}
```

#### Long Press Gestures

```swift
struct LongPressMessageMenu: View {
    let message: String
    @State private var showingMenu = false
    @State private var menuPosition = CGPoint.zero
    
    var body: some View {
        ZStack {
            // Main message
            HStack {
                Spacer()
                
                Text(message)
                    .padding()
                    .background(Color.blue)
                    .foregroundColor(.white)
                    .cornerRadius(18)
                    .onLongPressGesture {
                        showContextMenu()
                    }
            }
            .padding(.horizontal)
            
            // Context menu overlay
            if showingMenu {
                Color.black.opacity(0.3)
                    .ignoresSafeArea()
                    .onTapGesture {
                        hideContextMenu()
                    }
                
                MessageContextMenu(
                    message: message,
                    onDismiss: hideContextMenu
                )
                .position(menuPosition)
            }
        }
    }
    
    private func showContextMenu() {
        // Calculate menu position (simplified)
        menuPosition = CGPoint(x: UIScreen.main.bounds.width * 0.5, y: 300)
        
        withAnimation(.easeOut(duration: 0.2)) {
            showingMenu = true
        }
        
        // Add haptic feedback
        let impactFeedback = UIImpactFeedbackGenerator(style: .medium)
        impactFeedback.impactOccurred()
    }
    
    private func hideContextMenu() {
        withAnimation(.easeIn(duration: 0.2)) {
            showingMenu = false
        }
    }
}

struct MessageContextMenu: View {
    let message: String
    let onDismiss: () -> Void
    
    var body: some View {
        VStack(spacing: 0) {
            // Quick reactions
            HStack(spacing: 20) {
                ForEach(["👍", "❤️", "😂", "😮", "😢", "😡"], id: \.self) { emoji in
                    Button(emoji) {
                        reactToMessage(emoji)
                    }
                    .font(.title2)
                }
            }
            .padding()
            .background(Color(.systemGray6))
            .cornerRadius(12)
            
            // Action menu
            VStack(spacing: 0) {
                ContextMenuButton(icon: "arrowshape.turn.up.left", title: "Reply") {
                    replyToMessage()
                }
                
                ContextMenuButton(icon: "square.and.arrow.up", title: "Forward") {
                    forwardMessage()
                }
                
                ContextMenuButton(icon: "doc.on.clipboard", title: "Copy") {
                    copyMessage()
                }
                
                ContextMenuButton(icon: "trash", title: "Delete", isDestructive: true) {
                    deleteMessage()
                }
            }
            .background(Color(.systemGray6))
            .cornerRadius(12)
        }
        .shadow(color: .black.opacity(0.2), radius: 10, x: 0, y: 5)
        .scaleEffect(showingMenu ? 1.0 : 0.8)
        .opacity(showingMenu ? 1.0 : 0.0)
        .onAppear {
            withAnimation(.spring(response: 0.4, dampingFraction: 0.8)) {
                showingMenu = true
            }
        }
    }
    
    @State private var showingMenu = false
    
    private func reactToMessage(_ emoji: String) {
        print("Reacting with: \(emoji)")
        onDismiss()
    }
    
    private func replyToMessage() {
        print("Replying to message")
        onDismiss()
    }
    
    private func forwardMessage() {
        print("Forwarding message")
        onDismiss()
    }
    
    private func copyMessage() {
        UIPasteboard.general.string = message
        onDismiss()
    }
    
    private func deleteMessage() {
        print("Deleting message")
        onDismiss()
    }
}

struct ContextMenuButton: View {
    let icon: String
    let title: String
    let isDestructive: Bool
    let action: () -> Void
    
    init(icon: String, title: String, isDestructive: Bool = false, action: @escaping () -> Void) {
        self.icon = icon
        self.title = title
        self.isDestructive = isDestructive
        self.action = action
    }
    
    var body: some View {
        Button(action: action) {
            HStack {
                Image(systemName: icon)
                    .frame(width: 20)
                
                Text(title)
                
                Spacer()
            }
            .foregroundColor(isDestructive ? .red : .primary)
            .padding()
        }
    }
}
```

### Gesture Composition

```swift
struct InteractiveMessageBubble: View {
    let message: String
    @State private var scale: CGFloat = 1.0
    @State private var rotation: Angle = .zero
    @State private var offset = CGSize.zero
    
    var body: some View {
        Text(message)
            .padding()
            .background(Color.blue)
            .foregroundColor(.white)
            .cornerRadius(12)
            .scaleEffect(scale)
            .rotationEffect(rotation)
            .offset(offset)
            .gesture(
                SimultaneousGesture(
                    MagnificationGesture()
                        .onChanged { value in
                            scale = value
                        }
                        .onEnded { _ in
                            withAnimation(.spring()) {
                                scale = 1.0
                            }
                        },
                    
                    RotationGesture()
                        .onChanged { value in
                            rotation = value
                        }
                        .onEnded { _ in
                            withAnimation(.spring()) {
                                rotation = .zero
                            }
                        }
                )
                .simultaneously(with:
                    DragGesture()
                        .onChanged { value in
                            offset = value.translation
                        }
                        .onEnded { _ in
                            withAnimation(.spring()) {
                                offset = .zero
                            }
                        }
                )
            )
    }
}
```

---

## 11. Custom Views and ViewModifiers

### Custom Views

Creating reusable custom views helps maintain clean, organized code.

#### Custom Chat Bubble

```swift
struct ChatBubble: View {
    let text: String
    let isCurrentUser: Bool
    let timestamp: Date
    let status: MessageStatus
    
    enum MessageStatus {
        case sending
        case sent
        case delivered
        case read
        case failed
    }
    
    var body: some View {
        VStack(alignment: isCurrentUser ? .trailing : .leading, spacing: 4) {
            HStack {
                if isCurrentUser {
                    Spacer(minLength: 50)
                }
                
                VStack(alignment: isCurrentUser ? .trailing : .leading, spacing: 6) {
                    Text(text)
                        .padding(.horizontal, 16)
                        .padding(.vertical, 10)
                        .background(bubbleColor)
                        .foregroundColor(textColor)
                        .cornerRadius(20, corners: bubbleCorners)
                    
                    HStack(spacing: 4) {
                        Text(formattedTime)
                            .font(.caption2)
                            .foregroundColor(.secondary)
                        
                        if isCurrentUser {
                            statusIcon
                        }
                    }
                }
                
                if !isCurrentUser {
                    Spacer(minLength: 50)
                }
            }
        }
        .padding(.horizontal)
    }
    
    private var bubbleColor: Color {
        if isCurrentUser {
            return Color.blue
        } else {
            return Color(.systemGray5)
        }
    }
    
    private var textColor: Color {
        isCurrentUser ? .white : .primary
    }
    
    private var bubbleCorners: UIRectCorner {
        if isCurrentUser {
            return [.topLeft, .topRight, .bottomLeft]
        } else {
            return [.topLeft, .topRight, .bottomRight]
        }
    }
    
    private var formattedTime: String {
        let formatter = DateFormatter()
        formatter.timeStyle = .short
        return formatter.string(from: timestamp)
    }
    
    @ViewBuilder
    private var statusIcon: some View {
        switch status {
        case .sending:
            Image(systemName: "clock")
                .foregroundColor(.gray)
                .font(.caption2)
        case .sent:
            Image(systemName: "checkmark")
                .foregroundColor(.gray)
                .font(.caption2)
        case .delivered:
            Image(systemName: "checkmark.circle")
                .foregroundColor(.gray)
                .font(.caption2)
        case .read:
            Image(systemName: "checkmark.circle.fill")
                .foregroundColor(.blue)
                .font(.caption2)
        case .failed:
            Image(systemName: "exclamationmark.circle")
                .foregroundColor(.red)
                .font(.caption2)
        }
    }
}

// Extension for custom corner radius
extension View {
    func cornerRadius(_ radius: CGFloat, corners: UIRectCorner) -> some View {
        clipShape(RoundedCorner(radius: radius, corners: corners))
    }
}

struct RoundedCorner: Shape {
    var radius: CGFloat = .infinity
    var corners: UIRectCorner = .allCorners

    func path(in rect: CGRect) -> Path {
        let path = UIBezierPath(
            roundedRect: rect,
            byRoundingCorners: corners,
            cornerRadii: CGSize(width: radius, height: radius)
        )
        return Path(path.cgPath)
    }
}
```

#### Custom User Avatar

```swift
struct UserAvatar: View {
    let user: User
    let size: AvatarSize
    let showOnlineStatus: Bool
    
    enum AvatarSize {
        case small, medium, large
        
        var dimension: CGFloat {
            switch self {
            case .small: return 32
            case .medium: return 48
            case .large: return 80
            }
        }
        
        var statusSize: CGFloat {
            switch self {
            case .small: return 10
            case .medium: return 14
            case .large: return 20
            }
        }
    }
    
    var body: some View {
        ZStack(alignment: .bottomTrailing) {
            // Profile image
            Group {
                if let imageURL = user.profileImageURL,
                   let url = URL(string: imageURL) {
                    AsyncImage(url: url) { image in
                        image
                            .resizable()
                            .aspectRatio(contentMode: .fill)
                    } placeholder: {
                        fallbackAvatar
                    }
                } else {
                    fallbackAvatar
                }
            }
            .frame(width: size.dimension, height: size.dimension)
            .clipShape(Circle())
            .overlay(
                Circle()
                    .stroke(Color(.systemBackground), lineWidth: 2)
            )
            
            // Online status indicator
            if showOnlineStatus && user.isOnline {
                Circle()
                    .fill(Color.green)
                    .frame(width: size.statusSize, height: size.statusSize)
                    .overlay(
                        Circle()
                            .stroke(Color(.systemBackground), lineWidth: 2)
                    )
                    .offset(x: 2, y: 2)
            }
        }
    }
    
    @ViewBuilder
    private var fallbackAvatar: some View {
        ZStack {
            Circle()
                .fill(LinearGradient(
                    gradient: Gradient(colors: [Color.blue, Color.purple]),
                    startPoint: .topLeading,
                    endPoint: .bottomTrailing
                ))
            
            Text(user.initials)
                .font(.system(size: size.dimension * 0.4, weight: .semibold))
                .foregroundColor(.white)
        }
    }
}

struct User {
    let id: String
    let name: String
    let profileImageURL: String?
    let isOnline: Bool
    
    var initials: String {
        let components = name.components(separatedBy: " ")
        let firstInitial = components.first?.prefix(1) ?? ""
        let lastInitial = components.count > 1 ? components.last?.prefix(1) ?? "" : ""
        return "\(firstInitial)\(lastInitial)".uppercased()
    }
}
```

### Custom ViewModifiers

ViewModifiers allow you to encapsulate common styling patterns.

#### Chat Style Modifiers

```swift
struct ChatButtonStyle: ViewModifier {
    let style: ButtonStyleType
    
    enum ButtonStyleType {
        case primary, secondary, destructive
    }
    
    func body(content: Content) -> some View {
        content
            .font(.headline)
            .foregroundColor(foregroundColor)
            .frame(maxWidth: .infinity)
            .padding()
            .background(backgroundColor)
            .cornerRadius(12)
            .shadow(color: shadowColor, radius: shadowRadius, x: 0, y: shadowOffset)
    }
    
    private var foregroundColor: Color {
        switch style {
        case .primary: return .white
        case .secondary: return .blue
        case .destructive: return .white
        }
    }
    
    private var backgroundColor: Color {
        switch style {
        case .primary: return .blue
        case .secondary: return .clear
        case .destructive: return .red
        }
    }
    
    private var shadowColor: Color {
        switch style {
        case .primary: return .blue.opacity(0.3)
        case .secondary: return .clear
        case .destructive: return .red.opacity(0.3)
        }
    }
    
    private var shadowRadius: CGFloat {
        switch style {
        case .primary, .destructive: return 5
        case .secondary: return 0
        }
    }
    
    private var shadowOffset: CGFloat {
        switch style {
        case .primary, .destructive: return 3
        case .secondary: return 0
        }
    }
}

// Extension for easier usage
extension View {
    func chatButtonStyle(_ style: ChatButtonStyle.ButtonStyleType) -> some View {
        modifier(ChatButtonStyle(style: style))
    }
}

// Usage example
struct ChatButtonsDemo: View {
    var body: some View {
        VStack(spacing: 20) {
            Button("Send Message") {}
                .chatButtonStyle(.primary)
            
            Button("Cancel") {}
                .chatButtonStyle(.secondary)
            
            Button("Delete Chat") {}
                .chatButtonStyle(.destructive)
        }
        .padding()
    }
}
```

#### Custom Card Modifier

```swift
struct CardModifier: ViewModifier {
    let cornerRadius: CGFloat
    let shadowRadius: CGFloat
    let shadowColor: Color
    
    init(
        cornerRadius: CGFloat = 12,
        shadowRadius: CGFloat = 5,
        shadowColor: Color = Color.black.opacity(0.1)
    ) {
        self.cornerRadius = cornerRadius
        self.shadowRadius = shadowRadius
        self.shadowColor = shadowColor
    }
    
    func body(content: Content) -> some View {
        content
            .background(Color(.systemBackground))
            .cornerRadius(cornerRadius)
            .shadow(color: shadowColor, radius: shadowRadius, x: 0, y: 2)
    }
}

extension View {
    func cardStyle(
        cornerRadius: CGFloat = 12,
        shadowRadius: CGFloat = 5,
        shadowColor: Color = Color.black.opacity(0.1)
    ) -> some View {
        modifier(CardModifier(
            cornerRadius: cornerRadius,
            shadowRadius: shadowRadius,
            shadowColor: shadowColor
        ))
    }
}

// Usage in chat card
struct ChatRoomCard: View {
    let room: ChatRoom
    
    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack {
                Text(room.name)
                    .font(.headline)
                    .foregroundColor(.primary)
                
                Spacer()
                
                Text("\(room.memberCount) members")
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
            
            Text(room.description)
                .font(.subheadline)
                .foregroundColor(.secondary)
                .lineLimit(2)
            
            HStack {
                ForEach(room.recentMembers.prefix(3), id: \.id) { member in
                    UserAvatar(user: member, size: .small, showOnlineStatus: false)
                }
                
                if room.memberCount > 3 {
                    Text("+\(room.memberCount - 3)")
                        .font(.caption)
                        .foregroundColor(.secondary)
                }
                
                Spacer()
                
                Text(room.lastActivityTime)
                    .font(.caption2)
                    .foregroundColor(.secondary)
            }
        }
        .padding()
        .cardStyle()
    }
}

struct ChatRoom {
    let id: String
    let name: String
    let description: String
    let memberCount: Int
    let recentMembers: [User]
    let lastActivityTime: String
}
```

---

## 12. Performance Optimization and Best Practices

### Performance Optimization Techniques

#### Lazy Loading with LazyVStack and LazyHStack

```swift
struct OptimizedChatList: View {
    let messages: [ChatMessage]
    
    var body: some View {
        ScrollView {
            LazyVStack(spacing: 8) {
                ForEach(messages) { message in
                    ChatMessageView(message: message)
                        .id(message.id) // Explicit ID for better diff performance
                }
            }
            .padding()
        }
    }
}

struct ChatMessageView: View {
    let message: ChatMessage
    
    var body: some View {
        // Expensive view creation only when needed
        VStack(alignment: .leading) {
            Text(message.sender)
                .font(.caption)
                .foregroundColor(.secondary)
            
            Text(message.content)
                .padding()
                .background(Color.gray.opacity(0.1))
                .cornerRadius(12)
        }
        .onAppear {
            // Load additional data when message appears
            loadMessageMetadata(for: message.id)
        }
    }
    
    private func loadMessageMetadata(for messageId: String) {
        // Lazy load metadata like read receipts, reactions, etc.
        print("Loading metadata for message: \(messageId)")
    }
}
```

#### State Management Optimization

```swift
// Good: Minimal state, specific updates
struct EfficientChatInput: View {
    @State private var text = ""
    @State private var isTyping = false
    
    // Computed property instead of storing redundant state
    private var canSend: Bool {
        !text.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
    }
    
    var body: some View {
        HStack {
            TextField("Message", text: $text)
                .onChange(of: text) { _ in
                    updateTypingStatus()
                }
            
            Button("Send") {
                sendMessage()
            }
            .disabled(!canSend)
        }
        .animation(.easeInOut(duration: 0.2), value: canSend)
    }
    
    private func updateTypingStatus() {
        let wasTyping = isTyping
        isTyping = !text.isEmpty
        
        // Only trigger network call when status actually changes
        if wasTyping != isTyping {
            notifyTypingStatus(isTyping)
        }
    }
    
    private func sendMessage() {
        // Send message logic
        text = ""
        isTyping = false
    }
    
    private func notifyTypingStatus(_ typing: Bool) {
        // Network call to update typing status
        print("Typing status: \(typing)")
    }
}

// Bad: Too much state, unnecessary updates
struct InefficientChatInput: View {
    @State private var text = ""
    @State private var isTyping = false
    @State private var canSend = false  // Redundant
    @State private var characterCount = 0  // Redundant
    @State private var lastUpdateTime = Date()  // Unnecessary
    
    var body: some View {
        // Multiple state updates on every keystroke
        HStack {
            TextField("Message", text: $text)
                .onChange(of: text) { newValue in
                    isTyping = !newValue.isEmpty
                    canSend = !newValue.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
                    characterCount = newValue.count
                    lastUpdateTime = Date()
                }
            
            Button("Send") {
                sendMessage()
            }
            .disabled(!canSend)
        }
    }
    
    private func sendMessage() {
        text = ""
        isTyping = false
        canSend = false
        characterCount = 0
    }
}
```

#### Image Loading Optimization

```swift
struct OptimizedProfileImage: View {
    let imageURL: String?
    let size: CGFloat
    
    var body: some View {
        AsyncImage(url: URL(string: imageURL ?? "")) { phase in
            switch phase {
            case .empty:
                // Placeholder while loading
                ProgressView()
                    .frame(width: size, height: size)
                    .background(Color.gray.opacity(0.3))
                    .clipShape(Circle())
                
            case .success(let image):
                image
                    .resizable()
                    .aspectRatio(contentMode: .fill)
                    .frame(width: size, height: size)
                    .clipShape(Circle())
                    .transition(.opacity.combined(with: .scale))
                
            case .failure(_):
                // Fallback on error
                Image(systemName: "person.circle.fill")
                    .font(.system(size: size * 0.8))
                    .foregroundColor(.gray)
                    .frame(width: size, height: size)
                
            @unknown default:
                EmptyView()
            }
        }
        .animation(.easeInOut(duration: 0.3), value: imageURL)
    }
}
```

### Best Practices

#### 1. View Structure and Organization

```swift
// Good: Single responsibility, clear hierarchy
struct ChatConversationView: View {
    let conversation: Conversation
    @StateObject private var viewModel = ChatViewModel()
    
    var body: some View {
        VStack(spacing: 0) {
            ChatHeaderView(conversation: conversation)
            
            ChatMessagesView(messages: viewModel.messages)
            
            ChatInputView(onSend: viewModel.sendMessage)
        }
        .navigationBarHidden(true)
        .onAppear {
            viewModel.loadMessages(for: conversation.id)
        }
    }
}

// Separate components for clarity
struct ChatHeaderView: View {
    let conversation: Conversation
    
    var body: some View {
        HStack {
            BackButton()
            
            UserAvatar(user: conversation.participant, size: .medium, showOnlineStatus: true)
            
            VStack(alignment: .leading) {
                Text(conversation.participant.name)
                    .font(.headline)
                
                Text(conversation.participant.status)
                    .font(.caption)
                    .foregroundColor(.secondary)
            }
            
            Spacer()
            
            CallButton()
            VideoCallButton()
        }
        .padding()
        .background(Color(.systemBackground))
    }
}
```

#### 2. State Management Patterns

```swift
// Use ObservableObject for complex state
class ChatViewModel: ObservableObject {
    @Published var messages: [ChatMessage] = []
    @Published var isLoading = false
    @Published var error: ChatError?
    
    private let chatService: ChatService
    
    init(chatService: ChatService = ChatService.shared) {
        self.chatService = chatService
    }
    
    func loadMessages(for conversationId: String) {
        isLoading = true
        error = nil
        
        chatService.loadMessages(conversationId: conversationId) { [weak self] result in
            DispatchQueue.main.async {
                self?.isLoading = false
                switch result {
                case .success(let messages):
                    self?.messages = messages
                case .failure(let error):
                    self?.error = ChatError.loadingFailed(error)
                }
            }
        }
    }
    
    func sendMessage(_ text: String) {
        let message = ChatMessage(
            id: UUID().uuidString,
            content: text,
            sender: "current_user",
            timestamp: Date(),
            status: .sending
        )
        
        messages.append(message)
        
        chatService.sendMessage(message) { [weak self] result in
            DispatchQueue.main.async {
                self?.updateMessageStatus(message.id, result: result)
            }
        }
    }
    
    private func updateMessageStatus(_ messageId: String, result: Result<Void, Error>) {
        guard let index = messages.firstIndex(where: { $0.id == messageId }) else { return }
        
        switch result {
        case .success:
            messages[index].status = .sent
        case .failure:
            messages[index].status = .failed
        }
    }
}

enum ChatError: LocalizedError {
    case loadingFailed(Error)
    case sendingFailed(Error)
    
    var errorDescription: String? {
        switch self {
        case .loadingFailed(let error):
            return "Failed to load messages: \(error.localizedDescription)"
        case .sendingFailed(let error):
            return "Failed to send message: \(error.localizedDescription)"
        }
    }
}
```

#### 3. Error Handling

```swift
struct ErrorHandlingChatView: View {
    @StateObject private var viewModel = ChatViewModel()
    @State private var showingErrorAlert = false
    
    var body: some View {
        ZStack {
            if viewModel.isLoading {
                LoadingView()
            } else {
                ChatContentView(
                    messages: viewModel.messages,
                    onSend: viewModel.sendMessage
                )
            }
        }
        .alert("Error", isPresented: $showingErrorAlert) {
            Button("OK") {
                showingErrorAlert = false
            }
            Button("Retry") {
                viewModel.retry()
            }
        } message: {
            Text(viewModel.error?.errorDescription ?? "An unknown error occurred")
        }
        .onChange(of: viewModel.error) { error in
            showingErrorAlert = error != nil
        }
    }
}

struct LoadingView: View {
    var body: some View {
        VStack {
            ProgressView()
                .scaleEffect(1.5)
            
            Text("Loading messages...")
                .font(.caption)
                .foregroundColor(.secondary)
                .padding(.top)
        }
    }
}
```

#### 4. Accessibility

```swift
struct AccessibleChatMessage: View {
    let message: ChatMessage
    
    var body: some View {
        VStack(alignment: .leading) {
            Text(message.content)
                .accessibilityLabel("Message from \(message.sender): \(message.content)")
                .accessibilityHint("Double tap to reply")
                .accessibilityAction(.default) {
                    replyToMessage()
                }
            
            Text(formatTimestamp(message.timestamp))
                .font(.caption)
                .accessibilityHidden(true) // Hide from VoiceOver as it's included in main label
        }
        .accessibilityElement(children: .combine)
    }
    
    private func replyToMessage() {
        // Reply logic
    }
    
    private func formatTimestamp(_ date: Date) -> String {
        let formatter = DateFormatter()
        formatter.timeStyle = .short
        return formatter.string(from: date)
    }
}
```

---

## Summary - Part 3

In Part 3, we covered advanced SwiftUI concepts:

1. **Animations and Transitions**: Create engaging user experiences with smooth animations
2. **Gestures and Interactions**: Handle user input with tap, drag, and long press gestures
3. **Custom Views and Modifiers**: Build reusable components and styling patterns
4. **Performance Optimization**: Use lazy loading, efficient state management, and best practices

**Key Takeaways:**
- Animations make apps feel responsive and polished
- Gestures enable rich interactive experiences
- Custom views and modifiers promote code reuse and consistency
- Performance optimization ensures smooth user experiences

**Day 3 Complete**: You now have a comprehensive understanding of SwiftUI views, modifiers, and advanced patterns for building modern chat applications.

**Final Tips:**
- Always consider performance when building complex UIs
- Use preview providers extensively during development
- Follow accessibility guidelines for inclusive design
- Keep views focused and modular for maintainability

---

## Additional Resources

- [Apple's SwiftUI Documentation](https://developer.apple.com/documentation/swiftui/)
- [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Accessibility in SwiftUI](https://developer.apple.com/documentation/swiftui/accessibility)