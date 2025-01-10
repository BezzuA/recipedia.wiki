## 1. User Management

### UM-01
**Name:** User Registration  
**Description:** The system must allow new users to register by providing a unique username, a valid email address, and a secure password. The registration process should validate inputs to ensure data integrity and uniqueness.  
**Priority:** High  
**Actors/Roles:** New User, System

### UM-02
**Name:** User Login  
**Description:** Registered users must be able to log in using their credentials (username/email and password). The system should handle login failures securely and prevent unauthorized access (e.g., through incorrect passwords or blocked accounts).  
**Priority:** High  
**Actors/Roles:** Registered User, System

### UM-03
**Name:** Profile Management  
**Description:** Users can update their profile details, including username, email, and personal bio. Changes should be reflected in any public or private user information displays throughout the system.  
**Priority:** Medium  
**Actors/Roles:** Registered User, System

### UM-04
**Name:** Password Update  
**Description:** The system must allow users to change their passwords upon providing the current password and setting a new one. Password changes should be validated for complexity, and security best practices should be applied (e.g., hashing).  
**Priority:** High  
**Actors/Roles:** Registered User, System

### UM-05
**Name:** Account Deletion  
**Description:** Users should be able to permanently delete their accounts. This process should remove (or anonymize) personal data while preserving any necessary data for system integrity (e.g., their posted recipes might remain but be marked “deleted user”).  
**Priority:** Medium  
**Actors/Roles:** Registered User, System

## 2. Recipe Management

### RM-01
**Name:** Create, Edit, and Delete Recipes  
**Description:** Users can create new recipes by providing a title, description, category, ingredients list, and cooking instructions. They should also be able to edit or delete their own recipes as needed.  
**Priority:** High  
**Actors/Roles:** Registered User, System

### RM-02
**Name:** Recipe Browsing and Searching  
**Description:** The system allows users to browse through available recipes and perform keyword or category-based searches. Results should be displayed in a user-friendly format, with relevant filters for narrowing down the results.  
**Priority:** High  
**Actors/Roles:** All Users (Registered & Guests), System

### RM-03
**Name:** View Popular Recipes  
**Description:** A list or section should display recipes with the highest view count. This helps users discover trending or popular recipes.  
**Priority:** Medium  
**Actors/Roles:** All Users, System

### RM-04
**Name:** Recipe View Count Tracking  
**Description:** Each time a recipe is viewed, the system increments a counter to track popularity. This data is used to populate the “most popular” or “trending” recipes.  
**Priority:** Medium  
**Actors/Roles:** All Users, System

## 3. Rating and Comments

### RC-01
**Name:** Recipe Rating (1-5 Stars)  
**Description:** Users can rate recipes on a scale of 1 to 5. These ratings should be aggregated to display an average rating for each recipe.  
**Priority:** High  
**Actors/Roles:** Registered User, System

### RC-02
**Name:** Display Average Recipe Ratings  
**Description:** For each recipe, the system calculates and displays the average of all user-submitted ratings. This gives users a quick overview of a recipe’s perceived quality.  
**Priority:** Medium  
**Actors/Roles:** All Users, System

### RC-03
**Name:** Comments System  
**Description:** Users can post comments on a recipe to provide feedback, tips, or ask questions. The system should store comments, display them chronologically, and allow users to delete their own comments.  
**Priority:** High  
**Actors/Roles:** Registered User, System

## 4. Discussion Forum

### DF-01
**Name:** Create Discussion Topics  
**Description:** Users can start new discussion threads on cooking-related topics. Each thread has a title, and other users can view and respond.  
**Priority:** Medium  
**Actors/Roles:** Registered User, System

### DF-02
**Name:** Reply to Discussions  
**Description:** Users can post replies within any discussion thread. Replies should appear in chronological order under the original topic.  
**Priority:** Medium  
**Actors/Roles:** Registered User, System

### DF-03
**Name:** View All Discussions  
**Description:** The system presents a list of all available discussion topics. Users can browse or filter them to find relevant conversations.  
**Priority:** Medium  
**Actors/Roles:** All Users, System

### DF-04
**Name:** Filter Discussions by User  
**Description:** Users can filter or view discussions created or replied to by a specific user. This feature helps track a user’s activity and topics of interest.  
**Priority:** Low  
**Actors/Roles:** All Users, System

### DF-05
**Name:** Show Reply Counts  
**Description:** Each discussion should display the total number of replies it has received, providing a quick metric for topic activity.  
**Priority:** Low  
**Actors/Roles:** All Users, System

### DF-06
**Name:** Manage Replies (Create, Delete)  
**Description:** Users should be able to edit or delete their own replies to maintain accuracy and clarity in the forum.  
**Priority:** Medium  
**Actors/Roles:** Registered User, System


## 5. Cooking Challenges

### CC-01
**Name:** Create Cooking Challenges  
**Description:** Administrators (or authorized users) can create themed cooking challenges, specifying rules or required ingredients. Challenges should have a clear start and end date.  
**Priority:** High  
**Actors/Roles:** Administrator (or Authorized User), System

### CC-02
**Name:** Set Challenge Start and End Dates  
**Description:** Challenge creators must define the duration of the challenge, after which no more submissions are accepted. This ensures all participants compete within the same timeframe.  
**Priority:** Medium  
**Actors/Roles:** Administrator (or Authorized User), System

### CC-03
**Name:** Submit Recipes for Challenges  
**Description:** Users can submit new or existing recipes to a specific challenge. Submissions are only valid within the challenge’s time window.  
**Priority:** High  
**Actors/Roles:** Registered User, System

### CC-04
**Name:** View Submitted Recipes for a Challenge  
**Description:** Users should be able to view all recipe submissions for a particular challenge, allowing them to see what others have created.  
**Priority:** Medium  
**Actors/Roles:** All Users, System

### CC-05
**Name:** Automatic Selection of Winners  
**Description:** Once the challenge ends, the system automatically determines winners based on weighted criteria: average rating (40%), comment count (40%), and view count (20%).  
**Priority:** Medium  
**Actors/Roles:** System

### CC-06
**Name:** Manage Challenges  
**Description:** Authorized users can update or delete a challenge if needed. This includes extending deadlines or adjusting challenge details.  
**Priority:** Medium  
**Actors/Roles:** Administrator (or Authorized User), System