<img src="https://github.com/BezzuA/recipedia/blob/main/pics/Lab%2001%20-%20Draft%20of%20the%20navigation.png?raw=true" width="800">

## 1. Authentication Pages

### Login Page
- **Layout:**
  - **Header:** Displays the application logo and a link to return to the home page.
  - **Main Content:**
    - Centered login form with fields:
      - Username/Email
      - Password
    - "Forgot Password" and "Register" links below the form.
  - **Footer:** Links to Privacy Policy and Contact Us.

### Registration Page
- **Layout:**
  - **Header:** Same as Login Page.
  - **Main Content:**
    - Centered registration form with fields:
      - Username
      - Email
      - Password
      - Bio (optional)
    - Submit button.
  - **Footer:** Same as Login Page.

## 2. User Management Pages

### Profile Page
- **Layout:**
  - **Header:** Includes navigation menu: Home, Recipes, Discussions, Challenges, Logout.
  - **Main Content:**
    - Section for displaying user details:
      - Username
      - Email
      - Bio
    - Buttons for:
      - Update Profile
      - Change Password
      - Delete Account
  - **Footer:** Standard footer with quick links and social icons.

## 3. Recipe Management Pages

### Recipe List Page
- **Layout:**
  - **Header:** Navigation menu with search bar and category filters below.
  - **Main Content:**
    - Grid of recipe cards, each showing:
      - Title
      - Short description
      - Category
      - View count and average rating.
    - Pagination or infinite scrolling for large datasets.
  - **Footer:** Standard footer.

### Recipe Details Page
- **Layout:**
  - **Header:** Includes navigation menu and "Back to Recipes" button.
  - **Main Content:**
    - Left column:
      - Recipe details: Title, description, ingredients, and instructions.
    - Right column:
      - User actions:
        - Rate the recipe.
        - Add a comment.
      - Display of existing comments and ratings.
  - **Footer:** Standard footer.

### Recipe Editor Page
- **Layout:**
  - **Header:** Navigation menu and "Back to Recipes" button.
  - **Main Content:**
    - Form for recipe creation/editing with fields:
      - Title
      - Description
      - Category (dropdown)
      - Ingredients (add/remove items dynamically)
      - Instructions
    - Submit button.
  - **Footer:** Standard footer.

## 4. Discussion Forum Pages

### Discussion List Page
- **Layout:**
  - **Header:** Navigation menu.
  - **Main Content:**
    - List of discussions with each item showing:
      - Title
      - Creator
      - Reply count
    - Filters for topics and users.
  - **Footer:** Standard footer.

### Discussion Details Page
- **Layout:**
  - **Header:** Navigation menu and "Back to Discussions" button.
  - **Main Content:**
    - Topic details at the top.
    - List of replies below, sorted chronologically.
    - Reply form at the bottom for posting new replies.
  - **Footer:** Standard footer.

## 5. Cooking Challenges Pages

### Challenges List Page
- **Layout:**
  - **Header:** Navigation menu.
  - **Main Content:**
    - List of challenges with each item showing:
      - Title
      - Description
      - Start and end dates.
  - **Footer:** Standard footer.

### Challenge Details Page
- **Layout:**
  - **Header:** Navigation menu and "Back to Challenges" button.
  - **Main Content:**
    - Challenge details at the top.
    - List of recipes submitted for the challenge below.
    - Highlighted winning recipe.
  - **Footer:** Standard footer.

### Challenge Editor Page (Admin Only)
- **Layout:**
  - **Header:** Navigation menu and "Back to Challenges" button.
  - **Main Content:**
    - Form for challenge creation/editing with fields:
      - Title
      - Description
      - Start Date
      - End Date
    - Submit button.
  - **Footer:** Standard footer.

## 6. Navigation Concept

### Navigation Menu (Header)
- Consistent across all pages:
  - Home (Recipe List)
  - Discussions
  - Challenges
  - Profile (or Login/Register when logged out)
  - Logout (when logged in)

### Footer
- Standard across all pages:
  - Links: About, Contact, Privacy Policy.
  - Social media icons.

