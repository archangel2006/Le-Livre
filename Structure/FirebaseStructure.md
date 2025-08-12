# Firebase Data Structure

## Firebase data structure diagram
```
📂 books (Collection)
   📄 bookId1 (Document)
       ├── title: "Atomic Habits"
       ├── author: "James Clear"
       ├── coverImageUrl: "https://..."   // Optional (stored in Firebase Storage or external URL)
       ├── genre: "Self-help"
       ├── dateAdded: Timestamp
       ├── summary: "A practical guide to building good habits."
   📄 bookId2 (Document)
       ├── title: "1984"
       ├── author: "George Orwell"
       ├── coverImageUrl: "https://..."
       ├── genre: "Dystopian"
       ├── dateAdded: Timestamp
       ├── summary: "A chilling depiction of a totalitarian regime."

📂 reviews (Collection)
   📄 reviewId1 (Document)
       ├── bookId: "bookId1"              // Reference to books collection
       ├── userId: "user123"              // Optional if multi-user
       ├── reviewText: "Loved the clarity and practical tips."
       ├── ratings: {                     // Object for category-wise ratings
       │     overall: 4.5,
       │     writing: 5,
       │     characters: null,            // null if not applicable
       │     pacing: 4
       │  }
       ├── dateRead: "2025-08-10"
       ├── dateAdded: Timestamp

📂 users (Collection) [Optional — only if you add login]
   📄 userId (Document)
       ├── name: "Alex"
       ├── email: "alex@example.com"
       ├── joinedOn: Timestamp
       ├── profilePicUrl: "https://..."   // Optional
       ├── savedBooks: ["bookId1", "bookId3"]

📂 bookCovers
   📄 bookId1-cover.jpg
   📄 bookId2-cover.png
# Store the download URL in the coverImageUrl field of the books document.

```

## How This Works in Practice
1. books → Your master list of books you’ve read or plan to review.
  - Can be manually added via Firebase Console or via an "Add Book" form.
2. reviews → Stores the actual review content + star ratings.
  - Linked to bookId so you know which book it belongs to.
3. users (optional) → Only needed if you ever expand beyond yourself.

## Advantages of This Structure
1. Scalable → If later you allow multiple users, just add userId to reviews.
2. Organized → Books and reviews are separate, making it easy to query.
3. Flexible → You can store images in Firebase Storage or just use URLs.
