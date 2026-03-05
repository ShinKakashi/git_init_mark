# Task Plan: Image Full Screen View with Reactions and Messaging

## Feature Requirements:
1. When clicking on an image in a post, it enlarges to full screen view
2. Users can react with emojis on the image
3. Users can send messages through that view
4. Messages can be seen by the recipient

## Implementation Steps:

### Step 1: Create FullScreenImageView widget
- Location: lib/widgets/full_screen_image_view.dart
- Features:
  - Full screen image display with zoom capability
  - Close button to return to previous screen
  - Display post info (username, caption)

### Step 2: Add Emoji Reactions functionality
- Add emoji reaction bar in FullScreenImageView
- Store reactions in post data
- Display existing reactions on the image

### Step 3: Add Message Sending functionality  
- Add message input field in FullScreenImageView
- Send message to the post author via chat
- Navigate to chat screen after sending

### Step 4: Modify PostWidget
- Add onTap handler for images to open FullScreenImageView
- Pass post data to the full screen view

## Files to be created/modified:
- NEW: lib/widgets/full_screen_image_view.dart
- MODIFY: lib/widgets/post_widget.dart

## Status: COMPLETED

## Implementation Completed:
- ✅ Created FullScreenImageView widget with full screen image display
- ✅ Added zoom capability using InteractiveViewer
- ✅ Added emoji reaction bar with 6 emojis (❤️, 😂, 😮, 😢, 👍, 🔥)
- ✅ Added message sending functionality to post author
- ✅ Modified PostWidget to make images clickable
- ✅ Modified stories_bar.dart to make story avatars clickable
- ✅ Added storyReactions storage in mock_data.dart
- ✅ Added STORY label for story view
- ✅ Messages go to chat_page.dart (IndividualChatScreen)

