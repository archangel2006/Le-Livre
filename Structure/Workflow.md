# Step 1 : React Project Setup
```
npm create vite@latest book-review-journal --template react
cd book-review-journal
npm install
npm install react-router-dom tailwindcss firebase react-rating-stars-component
npx tailwindcss init -p

```

1. vite → sets up a fast React development environment.
2. react-router-dom → lets us have multiple pages.
3. tailwindcss → styling framework.
4. firebase → connects React to Firebase.
5. react-rating-stars-component → makes dynamic star ratings.

---

# Step 2 :  Tailwind Setup
Edit tailwind.config.js
```
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}

```

In src/index.css add:

```
@tailwind base;
@tailwind components;
@tailwind utilities;

```
---

# Step 3 : Firebase Setup

Go to [Firebase Console](https://console.firebase.google.com/), create a new project, enable Firestore Database.

In src/firebase.js:
```
// Import Firebase SDK
import { initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";

// Firebase config (from Firebase console)
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};

// Initialize Firebase
const app = initializeApp(firebaseConfig);

// Initialize Firestore
export const db = getFirestore(app);

```
1. initializeApp() starts Firebase with your project settings.
2. getFirestore() lets us talk to the Firestore database

---

# Step 4: Routing (App.jsx)

```
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import LandingPage from "./pages/LandingPage";
import ReviewForm from "./pages/ReviewForm";
import MyReviews from "./pages/MyReviews";
import Navbar from "./components/Navbar";

function App() {
  return (
    <Router>
      <Navbar />
      <Routes>
        <Route path="/" element={<LandingPage />} />
        <Route path="/review/:id" element={<ReviewForm />} />
        <Route path="/myreviews" element={<MyReviews />} />
      </Routes>
    </Router>
  );
}

export default App;

```
1. We wrap the app in Router so we can have different pages.
2. / → shows all books.
3. /review/:id → opens review form for a specific book.
4. /myreviews → shows your saved reviews.

Step 5 : LandingPAge.jsx

```
import { useEffect, useState } from "react";
import { collection, getDocs } from "firebase/firestore";
import { db } from "../firebase";
import BookCard from "../components/BookCard";

export default function LandingPage() {
  const [books, setBooks] = useState([]);

  useEffect(() => {
    const fetchBooks = async () => {
      const querySnapshot = await getDocs(collection(db, "books"));
      const booksData = querySnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      setBooks(booksData);
    };
    fetchBooks();
  }, []);

  return (
    <div className="p-6 grid grid-cols-3 gap-4">
      {books.map(book => (
        <BookCard key={book.id} book={book} />
      ))}
    </div>
  );
}

```
1. useState → stores books we fetch from Firestore.
2. useEffect → runs once to get books when page loads.
3. collection(db, "books") → looks in Firestore’s “books” collection.

---
# Step 6 : ReviewForm.jsx

```
import { useState } from "react";
import { useParams } from "react-router-dom";
import { collection, addDoc } from "firebase/firestore";
import { db } from "../firebase";
import ReactStars from "react-rating-stars-component";

export default function ReviewForm() {
  const { id } = useParams();
  const [review, setReview] = useState("");
  const [rating, setRating] = useState(0);

  const handleSubmit = async (e) => {
    e.preventDefault();
    await addDoc(collection(db, "reviews"), {
      bookId: id,
      reviewText: review,
      rating: rating,
      date: new Date()
    });
    alert("Review saved!");
  };

  return (
    <form className="max-w-lg mx-auto p-6 bg-white shadow" onSubmit={handleSubmit}>
      <textarea
        className="w-full border p-2"
        placeholder="Write your thoughts..."
        value={review}
        onChange={(e) => setReview(e.target.value)}
      ></textarea>

      <ReactStars
        count={5}
        value={rating}
        onChange={(newRating) => setRating(newRating)}
        size={30}
        activeColor="#ffd700"
      />

      <button className="bg-blue-500 text-white px-4 py-2 mt-4">Save</button>
    </form>
  );
}

```

1. useParams() → gets id from the URL.
2. ReactStars → interactive star rating component.
3. addDoc() → saves the review in Firestore.
