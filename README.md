# JavaScript String Manipulation Tasks

A comprehensive collection of practical JavaScript string manipulation exercises covering authentication, data formatting, and backend data processing scenarios.

## 📋 Overview

This project contains real-world JavaScript string manipulation tasks organized into three main categories. Each task demonstrates essential string methods and techniques used in web development.

---

## 🔐 User Authentication & Registration

### 1. Email Normalization
Normalize user email input by converting to lowercase and trimming whitespace.
```javascript
let str1 = "   Praveen@Gmail.com   ";
str1 = str1.toLowerCase().trim();
// Output: "praveen@gmail.com"
```
**Methods Used:** `toLowerCase()`, `trim()`

### 2. Username Generator
Convert a full name to a username by replacing spaces with underscores.
```javascript
let str2 = "praveen dukeyy";
str2 = str2.toLowerCase().replace(" ", "_");
// Output: "praveen_dukeyy"
```
**Methods Used:** `toLowerCase()`, `replace()`

### 3. Admin Email Checker
Check if an email contains a specific domain.
```javascript
let str4 = "@company.com";
str4 = str4.includes("com");
// Output: true
```
**Methods Used:** `includes()`

### 4. Password Strength Checker
Validate password meets minimum requirements (length, special character, number).
```javascript
let pswd = "2Sad@1234";
console.log(pswd.length >= 8 && pswd.includes('@') && /[0-9]/.test(pswd));
// Output: true
```
**Methods Used:** `length`, `includes()`, regex

### 5. Credit Card Masking
Mask credit card number, showing only last digits.
```javascript
let card_number = "1234567812345678";
let last_digits = 6;
hide_num = "*".repeat(card_number.length - last_digits);
// Output: "************345678"
```
**Methods Used:** `repeat()`, `slice()`

### 6. Extract First Name
Extract the first name from a full name string.
```javascript
let str3 = "praveen  mac joe";
str3 = str3.slice(0, 5);
// Output: "praveen "
```
**Methods Used:** `slice()`

### 7. Generate User Initials
Create initials from a full name.
```javascript
username = "praveen lav";
username_split = username.split(" ");
final = (username_split[0][0] + username_split[1][0]).toUpperCase();
// Output: "PL"
```
**Methods Used:** `split()`, `toUpperCase()`

### 8. Capitalize First Letter
Capitalize the first letter of a word while preserving the rest.
```javascript
let generate = "javaScript";
let result = generate[0].toUpperCase() + generate.slice(1);
// Output: "JavaScript"
```
**Methods Used:** `toUpperCase()`, `slice()`

### 9. Count Words
Count the number of words in a sentence.
```javascript
let word = "I love building full stack applications";
console.log(word.split(" ").length);
// Output: 6
```
**Methods Used:** `split()`, `length`

### 10. Clean Extra Spaces
Remove all spaces from a string.
```javascript
let worduh = " hi  Hello World Welcome";
worduh = worduh.replace(" ", "");
// Output: "hiHelloWorldWelcome"
```
**Methods Used:** `replace()`

---

## 🔌 Backend API and Data Formatting

### 1. Slug Generation
Convert a title to a URL-friendly slug.
```javascript
let title = "Learn MERN Stack ";
let slug = title.toLowerCase().replace(" ", "-");
// Output: "learn-mern-stack"
```
**Methods Used:** `toLowerCase()`, `replace()`

### 2. Email Domain Extraction
Extract the domain from an email address.
```javascript
let email = "user123@gmail.com";
let domain = email.split("@")[1];
// Output: "gmail.com"
```
**Methods Used:** `split()`

### 3. Extract File Extension
Get the file extension from a filename.
```javascript
let filename = "profile.picture.png";
let file_ext = filename.split(".")[2];
// Output: "png"
```
**Methods Used:** `split()`

### 4. Format Phone Number
Format a phone number with dashes.
```javascript
let number = "9876543210";
console.log(number.slice(0, 3) + "-" + number.slice(3, 6) + "-" + number.slice(6));
// Output: "987-654-3210"
```
**Methods Used:** `slice()`

### 5. Truncate Description
Shorten a long description with ellipsis.
```javascript
let description = "This is a very long product description";
console.log(description.slice(0, 7) + "...");
// Output: "This is..."
```
**Methods Used:** `slice()`

---

## 📊 Data Processing (Backend Simulation)

### 1. Convert CSV String to Array
Parse CSV data into an array.
```javascript
let fruits = "apple,banana,mango,graps";
let fruits_arr = fruits.split(",");
// Output: ["apple", "banana", "mango", "graps"]
```
**Methods Used:** `split()`

### 2. Remove Country Code
Extract the local phone number from an international number.
```javascript
let phone = "+919876543210";
let phone_no = phone.slice(3, 14);
// Output: "9876543210"
```
**Methods Used:** `slice()`

### 3. Palindrome Checker
Check if a string is a palindrome.
```javascript
let palindrome = "madam";
console.log(palindrome.split("").reverse().join("") == palindrome);
// Output: true
```
**Methods Used:** `split()`, `reverse()`, `join()`

### 4. Count Character Occurrence
Count how many times a character appears in a string.
```javascript
let str6 = "hi hello welcome ";
console.log(str6.split("l").length - 1);
// Output: 3
```
**Methods Used:** `split()`, `length`

### 5. Reverse a String
Reverse a string character by character.
```javascript
let rev_word = "backend";
console.log(rev_word.split("").reverse().join(""));
// Output: "dnekcab"
```
**Methods Used:** `split()`, `reverse()`, `join()`

---

## 📚 Key String Methods Used

| Method | Purpose | Example |
|--------|---------|---------|
| `toLowerCase()` | Convert to lowercase | `"HELLO".toLowerCase()` → `"hello"` |
| `toUpperCase()` | Convert to uppercase | `"hello".toUpperCase()` → `"HELLO"` |
| `trim()` | Remove leading/trailing spaces | `"  hello  ".trim()` → `"hello"` |
| `slice(start, end)` | Extract substring | `"hello".slice(0, 3)` → `"hel"` |
| `split(separator)` | Split into array | `"a,b,c".split(",")` → `["a","b","c"]` |
| `join(separator)` | Join array to string | `["a","b","c"].join("-")` → `"a-b-c"` |
| `replace(old, new)` | Replace substring | `"hello".replace("l", "x")` → `"hexlo"` |
| `includes(string)` | Check if contains | `"hello".includes("ell")` → `true` |
| `reverse()` | Reverse array/string | `"abc".split("").reverse()` → `["c","b","a"]` |
| `repeat(count)` | Repeat string | `"*".repeat(3)` → `"***"` |

---

## 🚀 How to Use

1. Open `task.js` in your JavaScript editor or browser console
2. Run individual code blocks to see the output
3. Modify input values to experiment with different scenarios
4. Use these patterns as reference for your own projects

### Run in Browser Console
```javascript
// Copy and paste any code block into your browser developer tools console
// Press Enter to execute and see the results
```

### Run in Node.js
```bash
node task.js
```

---

## 💡 Learning Outcomes

After working through these tasks, you'll understand:
- ✅ String manipulation and transformation techniques
- ✅ Real-world use cases for common string methods
- ✅ Data validation and formatting patterns
- ✅ Backend data processing scenarios
- ✅ Authentication and security-related string operations

---

## 📝 Notes

- These exercises use `replace()` which only replaces the first occurrence. For replacing all occurrences, use `/g` flag: `replace(/pattern/g, replacement)`
- Some exercises could be optimized using regex patterns for production code
- String methods are immutable in JavaScript – they return new strings rather than modifying the original

---

## 📂 Files

- `task.js` - Main file containing all string manipulation tasks
- `README.md` - This documentation file

---

**Created:** 2026 | **Language:** JavaScript
