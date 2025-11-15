# CLAUDE.md - AI Assistant Guide for Threads Clone

> **Last Updated**: 2025-11-15
> **Project Status**: Early Development
> **Tech Stack**: React Native (Expo) + Express.js + MongoDB

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Directory Structure](#directory-structure)
4. [Code Conventions](#code-conventions)
5. [Development Workflows](#development-workflows)
6. [API Reference](#api-reference)
7. [Data Models](#data-models)
8. [Frontend Components](#frontend-components)
9. [Navigation Structure](#navigation-structure)
10. [Common Tasks](#common-tasks)
11. [Security Considerations](#security-considerations)
12. [Testing Guidelines](#testing-guidelines)
13. [Troubleshooting](#troubleshooting)

---

## Project Overview

This is a **Threads clone** - a social media application inspired by Meta's Threads platform. The project is in early-stage development with basic authentication screens and backend API structure in place.

### Key Features (Planned)

- User authentication (register/login with email verification)
- User profiles with profile pictures
- Post creation with text content
- Like/unlike posts
- Reply to posts (threaded conversations)
- Follow/unfollow users
- Follow request system
- Feed of posts from followed users

### Technology Stack

**Frontend**:
- React Native 0.72.5
- Expo SDK ~49.0.13
- React Navigation v6 (Native Stack + Bottom Tabs)
- JavaScript (ES2021)

**Backend**:
- Express.js 4.18.2
- MongoDB (Mongoose ODM 7.6.1)
- JWT for authentication
- Nodemailer for email services

**Development Tools**:
- ESLint (Airbnb style guide)
- Prettier
- Babel
- Nodemon (backend)

---

## Architecture

### System Architecture

```
┌─────────────────────────────────────┐
│     React Native App (Expo)         │
│  ┌─────────────────────────────┐   │
│  │   Screens (UI Components)   │   │
│  └─────────────┬───────────────┘   │
│                │                     │
│  ┌─────────────▼───────────────┐   │
│  │   React Navigation Stack    │   │
│  └─────────────┬───────────────┘   │
│                │                     │
│  ┌─────────────▼───────────────┐   │
│  │      Utilities/Helpers      │   │
│  └─────────────────────────────┘   │
└────────────────┬────────────────────┘
                 │ HTTP Requests
                 │
┌────────────────▼────────────────────┐
│       Express.js API Server         │
│  ┌─────────────────────────────┐   │
│  │    Routes & Controllers     │   │
│  └─────────────┬───────────────┘   │
│                │                     │
│  ┌─────────────▼───────────────┐   │
│  │    Mongoose Models (ODM)    │   │
│  └─────────────┬───────────────┘   │
└────────────────┬────────────────────┘
                 │
┌────────────────▼────────────────────┐
│          MongoDB Database           │
│     (Users, Posts Collections)      │
└─────────────────────────────────────┘
```

### Application Flow

1. **App Entry**: `App.js` → Renders `StackNavigator`
2. **Navigation**: `StackNavigator.js` → Manages screen routing
3. **Screens**: Individual UI components in `screens/`
4. **API Calls**: Screens → Express API (`api/index.js`)
5. **Data Layer**: Express routes → Mongoose models → MongoDB

---

## Directory Structure

```
/home/user/Threads-clone/
│
├── api/                          # Backend Express server
│   ├── models/                   # Mongoose data models
│   │   ├── user.js              # User schema (auth, profile, followers)
│   │   └── post.js              # Post schema (content, likes, replies)
│   ├── index.js                 # Main server file with API endpoints
│   └── package.json             # Backend dependencies
│
├── screens/                      # React Native screen components
│   ├── LoginScreen.js           # Login UI (email/password)
│   └── RegisterScreen.js        # Registration UI (username/email/password)
│
├── utils/                        # Utility functions and constants
│   └── routes.js                # Screen name constants for navigation
│
├── assets/                       # Static assets (images, icons)
│   ├── icon.png                 # App icon
│   ├── splash.png               # Splash screen
│   ├── adaptive-icon.png        # Android adaptive icon
│   └── favicon.png              # Web favicon
│
├── App.js                        # Root React Native component
├── StackNavigator.js            # Navigation configuration
├── package.json                 # Frontend dependencies
├── babel.config.js              # Babel configuration
├── app.json                     # Expo configuration
│
├── .eslintrc.json               # ESLint rules and configuration
├── .prettierrc                  # Prettier formatting rules
├── .gitignore                   # Git ignore patterns
│
└── CLAUDE.md                    # This file - AI assistant guide
```

### File Purposes

| File/Directory | Purpose | Key Responsibility |
|---------------|---------|-------------------|
| `api/index.js` | Backend server | Express routes, middleware, DB connection |
| `api/models/` | Data schemas | Mongoose model definitions |
| `App.js` | Entry point | Renders root navigation component |
| `StackNavigator.js` | Navigation | Screen routing and navigation config |
| `screens/` | UI components | User-facing screens and forms |
| `utils/routes.js` | Constants | Centralized screen name definitions |

---

## Code Conventions

### ESLint Configuration

**File**: `.eslintrc.json`

**Rules Summary**:
- **Style Guide**: Airbnb base
- **Formatting**: Prettier integration
- **React Version**: 18.2.0 (JSX transform enabled)
- **React-specific**:
  - No React import required in JSX files
  - PropTypes validation disabled
- **Environment**: Browser, ES2021, Node.js

**Key ESLint Rules**:
```json
{
  "rules": {
    "react/react-in-jsx-scope": "off",    // React 18+ auto-import
    "react/prop-types": "off"             // No PropTypes enforcement
  }
}
```

### Prettier Configuration

**File**: `.prettierrc`

**Formatting Rules**:
```json
{
  "trailingComma": "none",        // No trailing commas
  "tabWidth": 2,                   // 2-space indentation
  "semi": true,                    // Semicolons required
  "singleQuote": false,            // Use double quotes
  "importOrderSeparation": true    // Separate import groups
}
```

### Coding Standards

#### JavaScript Style

✅ **DO**:
```javascript
// Use double quotes
const message = "Hello World";

// Use semicolons
const user = { name: "John" };

// 2-space indentation
function greet() {
  console.log("Hello");
}

// Import React components without React import
export default function MyComponent() {
  return <View />;
}

// Use constants for screen names
navigation.navigate(SCREEN_NAMES.login);
```

❌ **DON'T**:
```javascript
// Single quotes
const message = 'Hello World';

// Missing semicolons
const user = { name: "John" }

// Hardcoded screen names
navigation.navigate("login");

// Importing React unnecessarily (React 18+)
import React from "react";
```

#### File Naming

- **Screens**: PascalCase with "Screen" suffix (e.g., `LoginScreen.js`)
- **Models**: lowercase (e.g., `user.js`, `post.js`)
- **Utilities**: camelCase (e.g., `routes.js`)
- **Components**: PascalCase (e.g., `UserProfile.js`)

#### Import Order

```javascript
// 1. React and React Native core
import { useState } from "react";
import { View, Text } from "react-native";

// 2. Third-party libraries
import { useNavigation } from "@react-navigation/native";

// 3. Local utilities and constants
import { SCREEN_NAMES } from "../utils/routes";

// 4. Local components
import CustomButton from "../components/CustomButton";
```

---

## Development Workflows

### Git Commit Conventions

This project uses **Gitmoji** - emoji-based commit messages for visual clarity.

#### Commit Message Format

```
:emoji: Short description

[Optional: Longer description or details]
```

#### Common Gitmoji Patterns

| Emoji | Code | Usage | Example |
|-------|------|-------|---------|
| 🚧 | `:construction:` | Work in progress | `:construction: Add user profile screen` |
| ⚡ | `:zap:` | Performance improvements | `:zap: Optimize image loading` |
| ♻️ | `:recycle:` | Refactoring code | `:recycle: Refactor navigation structure` |
| 🎨 | `:art:` | Code style/formatting | `:art: Apply ESLint fixes` |
| ✨ | `:sparkles:` | New features | `:sparkles: Add post creation feature` |
| 🐛 | `:bug:` | Bug fixes | `:bug: Fix login validation error` |
| 🔒 | `:lock:` | Security fixes | `:lock: Add input sanitization` |
| ➕ | `:heavy_plus_sign:` | Add dependencies | `:heavy_plus_sign: Install axios` |
| ➖ | `:heavy_minus_sign:` | Remove dependencies | `:heavy_minus_sign: Remove unused lib` |
| 📝 | `:memo:` | Documentation | `:memo: Update README` |
| 🚀 | `:rocket:` | Deployment | `:rocket: Deploy to production` |
| ✅ | `:white_check_mark:` | Add tests | `:white_check_mark: Add login tests` |

#### Recent Commit Examples

```
:construction: Work in progress
:construction: Create endpoints for application
:zap: Routes and performance
:recycle: Improve screens
:art: Add linter for the project
:heavy_plus_sign: Install new dependencies
:sparkles: Add screens for the application
```

### Branch Strategy

**Current Development Branch**:
```
claude/claude-md-mhzjhyj8jy938e9u-012i4hpbbehGQM4NHuXBK8uj
```

**Branch Naming Pattern**:
- Feature branches: `claude/[description-session-id]`
- All development on feature branches
- Push with: `git push -u origin <branch-name>`

### Development Commands

#### Frontend (React Native)

```bash
# Start Expo development server
npm start

# Run on Android
npm run android

# Run on iOS
npm run ios

# Run on web
npm run web

# Lint code
npx eslint .

# Format code
npx prettier --write .
```

#### Backend (Express API)

```bash
cd api

# Start server with nodemon (auto-reload)
npm start

# Start server without auto-reload
node index.js
```

**Backend runs on**: `http://localhost:3000`

---

## API Reference

### Base URL

```
http://localhost:3000
```

### Endpoints

#### 1. User Registration

**POST** `/register`

Creates a new user account and sends email verification.

**Request Body**:
```json
{
  "name": "string (required, unique)",
  "email": "string (required, unique)",
  "password": "string (required)"
}
```

**Response** (200 OK):
```json
{
  "message": "Registration successful"
}
```

**Process**:
1. Validates unique name and email
2. Hashes password (stored securely)
3. Generates verification token
4. Sends verification email via Nodemailer
5. Returns success message

**Error Responses**:
- `400 Bad Request`: Missing required fields
- `409 Conflict`: User already exists
- `500 Internal Server Error`: Database or email service error

**File**: `api/index.js:26-67`

### Planned Endpoints (Not Yet Implemented)

The following endpoints should be implemented based on the data models:

```
POST   /login                    # User login with JWT
POST   /verify/:token            # Email verification
GET    /user/:id                 # Get user profile
PUT    /user/:id                 # Update user profile
POST   /user/:id/follow          # Send follow request
POST   /user/:id/unfollow        # Unfollow user
GET    /user/:id/followers       # Get followers list
GET    /user/:id/following       # Get following list

POST   /post                     # Create new post
GET    /post/:id                 # Get single post
DELETE /post/:id                 # Delete post
POST   /post/:id/like            # Like a post
DELETE /post/:id/like            # Unlike a post
POST   /post/:id/reply           # Reply to a post
GET    /feed                     # Get user's feed
```

### Email Service

**Function**: `sendVerificationEmail(email, verificationToken)`
**File**: `api/index.js:20-24`

**Purpose**: Sends verification email with token link

**Current Implementation**:
- Uses Gmail SMTP
- ⚠️ **Warning**: Credentials are hardcoded (see [Security Considerations](#security-considerations))

**Email Template**:
```
From: "Threads" <threads.verify@gmail.com>
Subject: "Email Verification"
Body: "Click link to verify: http://localhost:3000/verify/{token}"
```

---

## Data Models

### User Model

**File**: `api/models/user.js`

**Schema**:
```javascript
{
  name: {
    type: String,
    required: true,
    unique: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  password: {
    type: String,
    required: true
  },
  profilePicture: {
    type: String
  },
  joinDate: {
    type: Date,
    default: Date.now
  },
  sentFollowRequest: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User"
  },
  receivedFollowRequest: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User"
  },
  followers: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User"
  },
  verified: {
    type: Boolean,
    default: false
  },
  verificationToken: {
    type: String
  }
}
```

**Indexes**:
- `name` (unique)
- `email` (unique)

**Relationships**:
- `sentFollowRequest` → User (outgoing follow requests)
- `receivedFollowRequest` → User (incoming follow requests)
- `followers` → User (users following this user)

### Post Model

**File**: `api/models/post.js`

⚠️ **Note**: Contains a typo on line 4 (`Type` should be `type`)

**Schema**:
```javascript
{
  content: {
    type: String
  },
  user: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User",
    required: true
  },
  likes: [
    {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User"
    }
  ],
  replies: [
    {
      user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: "User"
      },
      content: {
        type: String,
        required: true
      },
      createAt: {  // Note: typo - should be "createdAt"
        type: Date,
        default: Date.now
      }
    }
  ]
}
```

**Relationships**:
- `user` → User (post author, required)
- `likes` → User[] (users who liked the post)
- `replies.user` → User (reply author)

**Known Issues**:
1. Line 4: `Type` should be lowercase `type`
2. Reply schema: `createAt` should be `createdAt`

---

## Frontend Components

### Navigation Constants

**File**: `utils/routes.js`

**Purpose**: Centralized screen name constants to prevent typos and enable refactoring.

```javascript
export const SCREEN_NAMES = {
  home: "home",        // Planned - not implemented
  login: "login",
  register: "register"
};
```

**Usage**:
```javascript
import { SCREEN_NAMES } from "../utils/routes";

// Navigate to screen
navigation.navigate(SCREEN_NAMES.register);

// Define screen in navigator
<Stack.Screen name={SCREEN_NAMES.login} component={LoginScreen} />
```

### LoginScreen

**File**: `screens/LoginScreen.js`

**Purpose**: User login interface

**State Management**:
```javascript
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");
```

**UI Elements**:
- Email input (with Feather mail icon)
- Password input (with AntDesign lock icon)
- "Keep me login" checkbox
- "Forgot password" link (no handler yet)
- Login button (no API integration yet)
- Link to RegisterScreen

**Icons Used**:
- `@expo/vector-icons/Feather` - Mail icon
- `@expo/vector-icons/AntDesign` - Lock icon

**Layout**:
- `SafeAreaView` - Respects device safe areas
- `KeyboardAvoidingView` - Adjusts for keyboard
- Threads logo at top
- Form inputs in middle
- Navigation links at bottom

**Current Status**: ✅ UI Complete | ❌ API Integration Missing

**Next Steps**:
1. Add form validation
2. Implement login API call
3. Store JWT token
4. Navigate to home on success
5. Show error messages

### RegisterScreen

**File**: `screens/RegisterScreen.js`

**Purpose**: User registration interface

**State Management**:
```javascript
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");
const [user, setUser] = useState(null);
```

**UI Elements**:
- Username input (with FontAwesome user icon)
- Email input (with Feather mail icon)
- Password input (with AntDesign lock icon)
- "Keep me login" checkbox
- Register button (no API integration yet)
- Link back to LoginScreen

**Icons Used**:
- `@expo/vector-icons/FontAwesome` - User icon
- `@expo/vector-icons/Feather` - Mail icon
- `@expo/vector-icons/AntDesign` - Lock icon

**Layout**: Similar to LoginScreen

**Current Status**: ✅ UI Complete | ❌ API Integration Missing

**Next Steps**:
1. Add form validation (email format, password strength)
2. Implement registration API call to `/register`
3. Show success message
4. Navigate to verification screen or login
5. Handle error responses

---

## Navigation Structure

### Stack Navigator

**File**: `StackNavigator.js`

**Current Configuration**:
```javascript
<NavigationContainer>
  <Stack.Navigator>
    <Stack.Screen
      name={SCREEN_NAMES.login}
      component={LoginScreen}
      options={{ headerShown: false }}
    />
    <Stack.Screen
      name={SCREEN_NAMES.register}
      component={RegisterScreen}
      options={{ headerShown: false }}
    />
  </Stack.Navigator>
</NavigationContainer>
```

**Navigation Flow**:
```
LoginScreen ←→ RegisterScreen
     ↓
  (Future: HomeScreen with Bottom Tabs)
```

**Initial Route**: `LoginScreen`

**Header Configuration**: All screens have `headerShown: false` (custom headers in screens)

### Planned Navigation Structure

Based on installed dependencies (`@react-navigation/bottom-tabs`), the future navigation structure should be:

```javascript
<NavigationContainer>
  <Stack.Navigator>
    {/* Auth Stack */}
    <Stack.Screen name="login" component={LoginScreen} />
    <Stack.Screen name="register" component={RegisterScreen} />

    {/* Main App (Bottom Tabs) */}
    <Stack.Screen name="home" component={BottomTabNavigator} />
  </Stack.Navigator>
</NavigationContainer>

// BottomTabNavigator.js (to be created)
<Tab.Navigator>
  <Tab.Screen name="feed" component={FeedScreen} />
  <Tab.Screen name="search" component={SearchScreen} />
  <Tab.Screen name="create" component={CreatePostScreen} />
  <Tab.Screen name="activity" component={ActivityScreen} />
  <Tab.Screen name="profile" component={ProfileScreen} />
</Tab.Navigator>
```

### Navigation Patterns

**Navigate to screen**:
```javascript
navigation.navigate(SCREEN_NAMES.register);
```

**Go back**:
```javascript
navigation.goBack();
```

**Replace screen** (no back button):
```javascript
navigation.replace(SCREEN_NAMES.home);
```

**Pass parameters**:
```javascript
// Navigate with params
navigation.navigate(SCREEN_NAMES.profile, { userId: "123" });

// Access params in destination screen
const { userId } = route.params;
```

---

## Common Tasks

### Adding a New Screen

1. **Create screen component**:
   ```javascript
   // screens/HomeScreen.js
   import { View, Text } from "react-native";

   export default function HomeScreen() {
     return (
       <View>
         <Text>Home Screen</Text>
       </View>
     );
   }
   ```

2. **Add screen name constant**:
   ```javascript
   // utils/routes.js
   export const SCREEN_NAMES = {
     home: "home",
     login: "login",
     register: "register",
     profile: "profile"  // Add new screen
   };
   ```

3. **Register in navigator**:
   ```javascript
   // StackNavigator.js
   import HomeScreen from "./screens/HomeScreen";
   import { SCREEN_NAMES } from "./utils/routes";

   <Stack.Screen
     name={SCREEN_NAMES.home}
     component={HomeScreen}
     options={{ headerShown: false }}
   />
   ```

4. **Navigate to screen**:
   ```javascript
   navigation.navigate(SCREEN_NAMES.home);
   ```

### Adding a New API Endpoint

1. **Define route in Express**:
   ```javascript
   // api/index.js
   app.post("/endpoint-name", async (req, res) => {
     try {
       const { param1, param2 } = req.body;

       // Your logic here

       res.status(200).json({ message: "Success" });
     } catch (error) {
       console.log("Error:", error);
       res.status(500).json({ message: "Server error" });
     }
   });
   ```

2. **Use Mongoose models**:
   ```javascript
   const User = require("./models/user");

   const user = await User.findOne({ email: email });
   ```

3. **Call from frontend**:
   ```javascript
   // In screen component
   const handleSubmit = async () => {
     try {
       const response = await fetch("http://localhost:3000/endpoint-name", {
         method: "POST",
         headers: {
           "Content-Type": "application/json"
         },
         body: JSON.stringify({ param1, param2 })
       });

       const data = await response.json();
       console.log(data);
     } catch (error) {
       console.error("Error:", error);
     }
   };
   ```

### Adding a New Mongoose Model

1. **Create model file**:
   ```javascript
   // api/models/modelName.js
   const mongoose = require("mongoose");

   const modelSchema = new mongoose.Schema({
     field1: {
       type: String,
       required: true
     },
     field2: {
       type: Number,
       default: 0
     }
   });

   const Model = mongoose.model("ModelName", modelSchema);
   module.exports = Model;
   ```

2. **Import in api/index.js**:
   ```javascript
   const Model = require("./models/modelName");
   ```

3. **Use in endpoints**:
   ```javascript
   const newItem = new Model({
     field1: "value",
     field2: 42
   });
   await newItem.save();
   ```

### Connecting Frontend to Backend

**Example: Implementing Registration**

```javascript
// screens/RegisterScreen.js

const handleRegister = async () => {
  try {
    // Basic validation
    if (!user || !email || !password) {
      Alert.alert("Error", "Please fill all fields");
      return;
    }

    // API call
    const response = await fetch("http://localhost:3000/register", {
      method: "POST",
      headers: {
        "Content-Type": "application/json"
      },
      body: JSON.stringify({
        name: user,
        email: email,
        password: password
      })
    });

    const data = await response.json();

    if (response.ok) {
      Alert.alert("Success", data.message);
      navigation.navigate(SCREEN_NAMES.login);
    } else {
      Alert.alert("Error", data.message);
    }
  } catch (error) {
    console.error("Registration error:", error);
    Alert.alert("Error", "Something went wrong");
  }
};

// Update Register button:
<Pressable onPress={handleRegister} style={styles.button}>
  <Text>Register</Text>
</Pressable>
```

### Adding State Management (Future)

When the app grows, consider adding state management:

**Option 1: React Context**
```javascript
// context/AuthContext.js
import { createContext, useState } from "react";

export const AuthContext = createContext();

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(null);

  return (
    <AuthContext.Provider value={{ user, setUser, token, setToken }}>
      {children}
    </AuthContext.Provider>
  );
}
```

**Option 2: Redux Toolkit** (if needed for complex state)

---

## Security Considerations

### ⚠️ Critical Security Issues

#### 1. Hardcoded Credentials

**Location**: `api/index.js`

**Issues**:
- Line 17: MongoDB connection string with password
- Lines 71-72: Gmail credentials for Nodemailer

**Current Code** (INSECURE):
```javascript
// Line 17
mongoose.connect("mongodb+srv://username:PASSWORD@cluster.mongodb.net/", {
  // ...
});

// Lines 71-72
auth: {
  user: "threads.verify@gmail.com",
  pass: "actual-password-here"
}
```

**Fix**: Use environment variables

1. **Install dotenv**:
   ```bash
   cd api
   npm install dotenv
   ```

2. **Create .env file** (add to .gitignore):
   ```env
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/
   EMAIL_USER=threads.verify@gmail.com
   EMAIL_PASS=your-app-password
   JWT_SECRET=your-secret-key
   PORT=3000
   ```

3. **Update api/index.js**:
   ```javascript
   require("dotenv").config();

   mongoose.connect(process.env.MONGODB_URI, {
     useNewUrlParser: true,
     useUnifiedTopology: true
   });

   // In Nodemailer config:
   auth: {
     user: process.env.EMAIL_USER,
     pass: process.env.EMAIL_PASS
   }
   ```

4. **Update .gitignore**:
   ```
   .env
   api/.env
   ```

#### 2. Password Storage

**Current**: Passwords appear to be stored as plain text
**Required**: Hash passwords before storing

**Implementation** (in registration endpoint):
```javascript
const bcrypt = require("bcrypt");

// In /register endpoint:
const hashedPassword = await bcrypt.hash(password, 10);

const newUser = new User({
  name: name,
  email: email,
  password: hashedPassword  // Store hashed password
});
```

**For login**:
```javascript
// In /login endpoint:
const user = await User.findOne({ email: email });
if (!user) {
  return res.status(404).json({ message: "User not found" });
}

const validPassword = await bcrypt.compare(password, user.password);
if (!validPassword) {
  return res.status(401).json({ message: "Invalid password" });
}

// Generate JWT token
const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET, {
  expiresIn: "7d"
});

res.status(200).json({ token: token, userId: user._id });
```

#### 3. Input Validation

**Missing**: Server-side input validation and sanitization

**Add validation**:
```bash
cd api
npm install express-validator
```

**Example**:
```javascript
const { body, validationResult } = require("express-validator");

app.post(
  "/register",
  [
    body("email").isEmail().normalizeEmail(),
    body("password").isLength({ min: 6 }),
    body("name").trim().isLength({ min: 2 })
  ],
  async (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }

    // Continue with registration...
  }
);
```

#### 4. CORS Configuration

**Current**: CORS is enabled but not configured
**Recommendation**: Restrict origins in production

```javascript
const cors = require("cors");

// Development
app.use(cors());

// Production
app.use(cors({
  origin: process.env.FRONTEND_URL || "http://localhost:19006",
  credentials: true
}));
```

### Security Checklist for AI Assistants

When working on this codebase:

- [ ] Never commit `.env` files or secrets
- [ ] Always hash passwords with bcrypt
- [ ] Validate and sanitize all user inputs
- [ ] Use parameterized queries (Mongoose does this by default)
- [ ] Implement JWT authentication for protected routes
- [ ] Add rate limiting for API endpoints
- [ ] Use HTTPS in production
- [ ] Implement CSRF protection for state-changing operations
- [ ] Add content security policy headers
- [ ] Keep dependencies updated (run `npm audit`)

---

## Testing Guidelines

### Current Status

⚠️ **No tests are currently implemented.**

### Recommended Testing Strategy

#### Frontend Testing

**Tools to add**:
- Jest (included with React Native)
- React Native Testing Library
- Expo's testing tools

**Example test structure**:
```javascript
// __tests__/screens/LoginScreen.test.js
import { render, fireEvent } from "@testing-library/react-native";
import LoginScreen from "../../screens/LoginScreen";

describe("LoginScreen", () => {
  it("renders email and password inputs", () => {
    const { getByPlaceholderText } = render(<LoginScreen />);

    expect(getByPlaceholderText("Enter your email")).toBeTruthy();
    expect(getByPlaceholderText("Enter your password")).toBeTruthy();
  });

  it("calls login handler on button press", () => {
    const { getByText } = render(<LoginScreen />);
    const loginButton = getByText("Login");

    fireEvent.press(loginButton);
    // Assert API call or navigation
  });
});
```

#### Backend Testing

**Tools to add**:
```bash
cd api
npm install --save-dev jest supertest mongodb-memory-server
```

**Example test**:
```javascript
// api/__tests__/register.test.js
const request = require("supertest");
const app = require("../index");

describe("POST /register", () => {
  it("creates a new user", async () => {
    const response = await request(app)
      .post("/register")
      .send({
        name: "testuser",
        email: "test@example.com",
        password: "password123"
      });

    expect(response.status).toBe(200);
    expect(response.body.message).toBe("Registration successful");
  });

  it("rejects duplicate email", async () => {
    // Test duplicate email handling
  });
});
```

### Running Tests

```bash
# Frontend tests
npm test

# Backend tests
cd api
npm test

# Coverage report
npm test -- --coverage
```

---

## Troubleshooting

### Common Issues

#### 1. Metro Bundler Cache Issues

**Symptom**: Changes not reflecting, build errors

**Solution**:
```bash
# Clear Metro cache
npx expo start -c

# Or manually
rm -rf node_modules
rm package-lock.json
npm install
```

#### 2. Backend Server Won't Start

**Symptom**: `Error: listen EADDRINUSE :::3000`

**Solution**:
```bash
# Find process using port 3000
lsof -i :3000

# Kill the process
kill -9 <PID>

# Or use different port
PORT=3001 node api/index.js
```

#### 3. MongoDB Connection Errors

**Symptom**: `MongooseServerSelectionError`

**Checks**:
- Is MongoDB URI correct?
- Is IP address whitelisted in MongoDB Atlas?
- Is network connection stable?
- Are credentials correct?

#### 4. Expo Build Errors

**Symptom**: Build fails on iOS/Android

**Solutions**:
```bash
# Clear Expo cache
expo start -c

# Reset iOS simulator
expo start --ios --reset-cache

# Clear watchman (macOS)
watchman watch-del-all
```

#### 5. ESLint/Prettier Conflicts

**Symptom**: Conflicting formatting rules

**Solution**: ESLint and Prettier are already configured to work together via:
```json
"extends": [
  "airbnb-base",
  "prettier",  // Disables ESLint formatting rules
  "plugin:prettier/recommended"  // Uses Prettier for formatting
]
```

If issues persist:
```bash
# Format all files
npx prettier --write .

# Fix ESLint issues
npx eslint --fix .
```

### Debug Mode

**Enable React Native debugging**:
1. Shake device/simulator
2. Select "Debug" or "Show Inspector"

**Backend debugging with nodemon**:
```bash
cd api
npm start  # Nodemon auto-reloads on changes
```

**Check logs**:
```bash
# Frontend (Metro bundler)
npm start

# Backend
cd api
npm start

# MongoDB connection
# Check console output when server starts
```

### Environment Issues

**Check Node version**:
```bash
node --version  # Should be 16+ for Expo 49
```

**Check npm version**:
```bash
npm --version   # Should be 7+
```

**Check Expo CLI**:
```bash
npx expo --version
```

---

## Additional Resources

### Project Dependencies

**Key Libraries Documentation**:
- [Expo Documentation](https://docs.expo.dev/)
- [React Navigation](https://reactnavigation.org/)
- [React Native](https://reactnative.dev/)
- [Express.js](https://expressjs.com/)
- [Mongoose](https://mongoosejs.com/)
- [MongoDB](https://www.mongodb.com/docs/)

### Code Style Guides

- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Gitmoji Guide](https://gitmoji.dev/)
- [React Native Best Practices](https://github.com/facebook/react-native/blob/main/CONTRIBUTING.md)

### Useful Commands Reference

```bash
# Frontend
npm start                    # Start Expo dev server
npm run android             # Run on Android
npm run ios                 # Run on iOS
npm run web                 # Run on web
npx expo install <package>  # Install Expo-compatible package
npx expo upgrade            # Upgrade Expo SDK

# Backend
cd api
npm start                   # Start with nodemon
node index.js               # Start without auto-reload
npm install <package>       # Add backend dependency

# Code Quality
npx eslint .                # Run linter
npx eslint --fix .          # Auto-fix linting issues
npx prettier --write .      # Format all files
npx prettier --check .      # Check formatting

# Git
git status                  # Check current status
git add .                   # Stage all changes
git commit -m ":emoji: Message"  # Commit with Gitmoji
git push -u origin <branch>      # Push to remote
```

---

## AI Assistant Guidelines

### When Working on This Codebase

1. **Always follow existing conventions**:
   - Use Gitmoji for commits
   - Follow Airbnb style guide
   - Use Prettier formatting (double quotes, semicolons, 2 spaces)
   - Import screen names from `utils/routes.js`

2. **Security first**:
   - Never hardcode credentials
   - Always validate user inputs
   - Hash passwords with bcrypt
   - Use environment variables

3. **Code organization**:
   - Screens go in `screens/`
   - Models go in `api/models/`
   - Utilities go in `utils/`
   - Use PascalCase for components
   - Use camelCase for utilities

4. **API development**:
   - Add error handling to all endpoints
   - Use try-catch blocks
   - Return appropriate HTTP status codes
   - Log errors for debugging

5. **Testing** (when implemented):
   - Write tests for new features
   - Test error cases
   - Mock API calls in frontend tests
   - Use in-memory DB for backend tests

6. **Documentation**:
   - Update this CLAUDE.md when adding major features
   - Comment complex logic
   - Update API reference for new endpoints

### Before Making Changes

- [ ] Read relevant sections of this guide
- [ ] Check existing code patterns
- [ ] Ensure changes follow conventions
- [ ] Test locally before committing
- [ ] Use appropriate Gitmoji

### When Stuck

1. Check this CLAUDE.md file
2. Review similar existing code
3. Check documentation links
4. Look at recent commits for patterns

---

**Document Version**: 1.0.0
**Last Updated**: 2025-11-15
**Maintained By**: AI Assistants and Development Team

---

## Quick Reference Card

```
PROJECT: Threads Clone
TECH: React Native (Expo) + Express + MongoDB
STYLE: Airbnb + Prettier
COMMITS: Gitmoji
BRANCH: claude/claude-md-mhzjhyj8jy938e9u-012i4hpbbehGQM4NHuXBK8uj

COMMANDS:
  Frontend: npm start
  Backend:  cd api && npm start
  Format:   npx prettier --write .
  Lint:     npx eslint --fix .

IMPORTANT FILES:
  App.js                - Entry point
  StackNavigator.js     - Navigation
  api/index.js          - API server
  utils/routes.js       - Screen names
  .eslintrc.json        - Linting rules
  .prettierrc           - Format rules

SECURITY:
  ⚠️ Move credentials to .env
  ⚠️ Hash passwords with bcrypt
  ⚠️ Validate all inputs
  ⚠️ Use JWT for auth
```
