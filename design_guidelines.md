# Design Guidelines: Private Ephemeral Chat

## Design Approach
**Minimalist Utility-First Design** - This is a focused tool requiring extreme simplicity and clarity. The design must emphasize security, privacy, and ease of use with zero distractions.

## Core Visual Direction
- **Dark, secure aesthetic**: Background #0b0b0d (nearly black)
- **Soft, contained message bubbles**: Subtle elevation and rounded corners
- **Minimalist typography**: Clean, highly readable sans-serif
- **Muted accent tones**: Subtle differentiation between "You" and "Other person" without bright colors

## Layout Structure

### Password Gate (Initial State)
- Centered modal overlay covering entire viewport
- Semi-transparent dark backdrop
- Compact password input form (max-width: 400px)
- Single text input field with submit button
- Error state for incorrect password (subtle red indication)
- No dismiss option - password is required

### Chat Interface (Post-Authentication)
- **Full viewport utilization**: No wasted space, chat occupies entire screen
- **Three-zone vertical layout**:
  1. Minimal header (40-50px): Chat title/status indicator
  2. Message area (flex-grow): Scrollable conversation history
  3. Input zone (60-80px): Fixed at bottom, message composition

### Message Display Area
- Messages stack vertically with consistent spacing (8-12px between messages)
- Auto-scroll to latest message
- "You" messages: Aligned right, distinct styling
- "Other person" messages: Aligned left, visually differentiated
- Maximum message width: 70% of container (allows natural bubble shape)
- Timestamp subtle and small beneath each message

## Typography System

**Font Family**: System font stack for performance  
`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`

**Hierarchy**:
- Password modal title: 20-24px, medium weight
- Message text: 15-16px, regular weight
- Timestamps: 11-12px, lighter weight
- Input placeholder: 14-15px, lighter weight

## Spacing System
Use Tailwind units: **2, 3, 4, 6, 8, 12, 16** for consistency

- Message bubbles: p-3 or p-4 internally
- Between messages: gap-2 or gap-3
- Input area padding: p-4
- Modal padding: p-6 or p-8

## Component Specifications

### Password Modal
- Backdrop blur effect if browser supports
- Centered card with rounded corners (rounded-lg or rounded-xl)
- Input field: Full width, subtle border, focused state with outline
- Submit button: Full width below input, clear affordance
- Error message: Small text below input, appears only on error

### Message Bubbles
- Rounded corners (rounded-2xl for modern feel)
- Subtle shadow or border for definition against dark background
- Padding creates breathing room (12-16px)
- Max-width constraint prevents overly wide messages
- Different subtle background treatments for "You" vs "Other person"

### Message Input Area
- Fixed position at viewport bottom
- Text input field: Grows horizontally, single-line with overflow
- Send button: Adjacent to input (inline) or below on mobile
- Subtle border separating from message area above

### Status Indicators
- Connection status: Small indicator in header
- Typing indicator: Optional, appears above input when other person types
- Message delivery: No complex read receipts, keep ephemeral nature

## Interaction Patterns

### Message Sending
- Enter key sends message (no modifier required)
- Clear input field immediately after send
- Instant appearance in message area
- Smooth scroll animation to new message

### Password Validation
- Client submits to server
- Blocking behavior - no chat access without correct password
- Simple error state, no retry limits (this is feature, not bug)

## Responsive Behavior
- Desktop: Comfortable reading width for messages (60-70% max)
- Mobile: Messages can take 80-85% width for better use of space
- Input area always accessible, keyboard-aware on mobile
- No horizontal scroll ever

## Accessibility
- High contrast text on dark background
- Sufficient touch targets (44px minimum)
- Keyboard navigable password form
- Clear focus states throughout
- Screen reader friendly message announcements

## Key Design Principles
1. **Radical simplicity**: Every pixel serves the core function
2. **Trust through minimalism**: Sparse design communicates security and privacy
3. **Instant clarity**: No learning curve, obvious how to use immediately
4. **Ephemeral by design**: Visual language reinforces temporary nature

**Images**: None required - This is a pure utility interface focused on text communication.