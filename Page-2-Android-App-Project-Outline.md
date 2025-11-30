Haven Greene
COM437
Dr. Igbonagwam
16NOV2025
Title: Android App Project Outline – Green Is Their Favorite Color (Eco Shopping Assistant)
Preface:
Dr. Igbonagwam
Its shaping up to be another great Term. I am very much looking forward to making this happen. I believe this is the 4th or 5th time I have been lucky enough to take one of your courses. You and I have a GPA of 3.92 AS Professor and student, lets keep it going ! Ha
https://github.com/HavenSTLEO/Com437-Fall2-TERM-2025/tree/main
I. Project Description A. Working Title: Green Is Their Favorite Color – Eco Shopping Assistant B. Brief Overview
1. Android app that helps users choose more eco-friendly products while shopping.
2. Users can search or scan items and view a simple sustainability rating and description.
3. App focuses on clear, non-technical guidance so everyday shoppers can make greener choices. C. Target Users
4. Busy consumers who want to reduce their environmental impact.
5. College students, young professionals, and eco-conscious families.
II. Problem Addressing A. Business / Real-World Problem
1. Shoppers struggle to understand which products are truly eco-friendly.
2. Product labels are confusing, and “greenwashing” makes decision-making harder. B. User Pain Points
3. Too much information, not enough clear guidance at the point of purchase.
4. No quick way to compare sustainability between similar products. C. How the App Addresses the Problem
5. Provides a simple rating (e.g., color-coded or 1–5 leaf score).
6. Summarizes why a product is rated that way in plain language.
7. Lets users save favorite “green” products for future purchases.
III. Platform A. Operating System and Devices
1. Native Android app.
2. Target OS: Android 10 and above.
3. Target devices: Standard Android smartphones. B. Development Environment
4. Android Studio (latest stable version).
5. Language: Kotlin (or Java, depending on course expectation). C. Distribution (Future Consideration)
6. Initially for classroom / local APK install.
7. Future goal: prepare for Google Play Store deployment (if expanded).
IV. Front/Back End Support A. Front-End (Client Side)
1. Native Android UI with XML layouts and Material Design guidelines.
2. Activities and/or Fragments for each major screen.
3. RecyclerView for lists of products and favorites. B. Back-End (Data / Logic)
4. Phase 1 (Course Scope) a. Local mock data in JSON or Room database. b. Basic business logic for rating calculation and filtering.
5. Phase 2 (Future Enhancement) a. REST API integration with an external sustainability/product database. b. Cloud backend (e.g., Firebase or simple Node/Flask service).
V. Functionality A. Core Features (Planned for This Term)
1. Home screen with quick access to search and categories.
2. Product search by name or category.
3. Product detail screen showing: a. Name, brand, and category. b. Sustainability rating (e.g., green/yellow/red or leaf icons). c. Short explanation of rating (e.g., packaging, ingredients, sourcing).
4. Favorites / Saved Items a. User can bookmark products. b. List of saved eco-friendly choices for repeat purchases. B. Optional / Stretch Features (If Time Allows)
5. Barcode scanning for quick lookups.
6. Simple comparison view between two products.
7. Basic tips page: “5 quick ways to shop greener.” C. Non-Functional Requirements
8. Simple and responsive UI.
9. Fast loading of lists and details.
10. Clear navigation with minimal taps to reach key info.
VI. Design (Wireframes) A. Wireframe Overview
1. Wireframes will be initially hand-drawn on paper, then recreated using an online tool (e.g., Figma, Balsamiq, or similar). B. Planned Screens
2. Splash / Welcome Screen a. App name and simple tagline. b. “Continue” button to go to Home or Onboarding.
3. Home Screen a. Top app bar with title and menu icon. b. Search bar for product name. c. Category buttons (e.g., Food, Household, Personal Care). d. Bottom navigation (Home, Favorites, Info).
4. Product List Screen a. List of products with name, mini rating icon, and category. b. Tapping item opens Product Detail.
5. Product Detail Screen a. Product name and brand at top. b. Large rating icon / score. c. “Why this rating?” explanation section. d. “Add to Favorites” button.
6. Favorites Screen a. List of saved products. b. Option to remove from favorites.
7. Info / Tips Screen a. Short, friendly eco tips. b. About the app and disclaimer. C. Navigation Flow
8. Splash → Home.
9. Home → Product List → Product Detail.
10. Home → Favorites.
11. Home → Info / Tips.