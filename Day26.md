#  MERN Stack Training Diary – Day 26
**Date:** 27 July 2026

#  Topic: Password Hashing using bcrypt.js and Introduction to JWT Authentication

Today was the twenty-sixth day of my MERN Stack training. The session focused on implementing **bcrypt.js** for password hashing and understanding the concept of **JWT (JSON Web Token)** for authentication. I learned why passwords should never be stored in plain text and how hashing enhances application security. I also studied the purpose of JWT and its role in securing user authentication and protecting routes in MERN Stack applications.

---

#  Installing bcrypt.js

The session began with installing the **bcrypt.js** package in the backend project using the following command:

```bash
npm i bcryptjs
```

I learned that **bcrypt.js** is a JavaScript library used to securely hash passwords before storing them in the database. Instead of saving the original password, bcrypt converts it into an encrypted hash, making it almost impossible to retrieve the original password even if the database is compromised.

### Advantages of bcrypt.js

- Encrypts user passwords before storing them.
- Prevents plain-text password storage.
- Uses salt to make hashes more secure.
- Protects against brute-force attacks.
- Improves authentication security.
- Widely used in modern web applications.

---

#  Implementing bcrypt.js in User Controller

After understanding the theory, I implemented bcrypt.js in the backend project.

First, I imported the bcrypt library:

```javascript
import bcrypt from "bcrypt";
```

While registering a new user, I hashed the password (age field in this practice project) before saving it into MongoDB.

### Hashing Example

```javascript
const hashedAge = await bcrypt.hash(age.toString(), 10);

const new_user = await User.create({
  name,
  age: hashedAge,
});
```

I learned that:

- `bcrypt.hash()` converts the original value into a secure hashed string.
- The value **10** represents the salt rounds used during hashing.
- The original password cannot be recovered from the hashed value.

---

#  Password Verification During Login

After storing the hashed value, I learned how user authentication works during login.

Since hashed passwords cannot be compared using the equality operator (`==`), bcrypt provides the **compare()** function.

### Login Verification

```javascript
const isMatch = await bcrypt.compare(
  age.toString(),
  user.age
);

if (isMatch) {
  res.status(200).json({
    message: "User login successful",
  });
}
```

This helped me understand how applications securely verify user credentials without exposing the original password.

---

#  Introduction to JWT (JSON Web Token)

The next topic covered was **JWT (JSON Web Token)**.

I learned that JWT is a secure authentication mechanism used to verify the identity of users after successful login. Once authenticated, the server generates a unique token and sends it to the client. The client stores this token and includes it in future requests to access protected APIs without logging in repeatedly.

### Importance of JWT

- Provides secure user authentication.
- Protects private routes and APIs.
- Enables stateless authentication.
- Prevents unauthorized access.
- Improves application security.
- Commonly used in MERN Stack applications.

Although today's session mainly focused on the theory of JWT, I understood its importance in developing secure full-stack web applications.

---

#  Practical Implementation

During today's practical session, I updated the **userController.js** file by integrating bcrypt into different controller functions.

The implementation included:

- Hashing user passwords before storing them in MongoDB.
- Comparing hashed passwords during login.
- Hashing passwords again while updating user information.
- Maintaining secure authentication practices throughout the backend.

---

#  Key Learning Outcomes

- Installed **bcrypt.js** using npm.
- Learned the importance of password hashing.
- Implemented password hashing using `bcrypt.hash()`.
- Verified passwords using `bcrypt.compare()`.
- Understood the concept of salt rounds.
- Learned the definition and working of JWT.
- Understood why JWT is used in MERN Stack applications.
- Improved knowledge of backend security and authentication.

---

**Status:**  Day 26 Successfully Completed
