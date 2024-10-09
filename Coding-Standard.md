# JavaScript Coding Standard

## 1. Introduction
Coding standards are essential guidelines that dictate the style and practices to be followed while writing JavaScript code. This document outlines the coding standards to be adhered to by developers working on JavaScript projects.

## 2. Naming Conventions
   ### 2.1 Variable Names
   - Variables should be named using camelCase.
   - Descriptive and meaningful names should be used.
   - Avoid single-letter variable names unless used in a clear context.

**Example:**
```javascript
let firstName;
let numberOfWeeks;
let isStudent = true; 
```

   ### 2.2 Constants
   - Constants should be written in camelCase letters.

**Example:**
```
const maxNumber = 100;
const apiUrl = 'https://google.com/';
```

   ### 2.3 Function Names
   - Function names should follow camelCase convention.
   - Use descriptive names to indicate the purpose of the function.

**Example:**
```
function getUserData(userId) {
  // function body
}
```

   ### 2.4 Class Names
   - Class names should be written in PascalCase.
   - Use descriptive names that indicate the purpose of the class.

**Example:**
```
class UserProfile {
  // class body
}
```

## 3. Indentation
- Use 2 spaces for indentation.
- Genuine tabs should be used for indentation.

**Example:**
```
if (condition) {
  // code block
} else {
  // code block
}
```

## 4. Spacing
- Place a space between operators, assignments, and their operands.
- Consistent spacing should be used for clarity and readability.

**Example:**
```
let result = a + b;
let isValid = true;
```

## 5. Control Structures
- Use braces for all control structures, even for single-line blocks.
- Braces should be on the same line as the control structure.
- Always use braces for multi-line blocks to avoid errors.

**Example:**
```
if (condition) {
  // code block
} else {
  // code block
}
```

## 6. Modules
- Use ES6 module syntax for importing and exporting modules.

**Example:**
```
// Import statement
import { function1, function2 } from './module.js';

// Export statement
export function myFunction() {
    // function body
}
```

## 7. Arrow Function
- Use the arrow (=>) syntax for defining functions.
- If the function body is a single expression, you can omit the braces {} and the return keyword.
- If the function body spans multiple lines, use braces {} and include a return statement if needed.

**Example:**
```
// Single-line arrow function with implicit return
const add = (a, b) => a + b;

// Single-line arrow function with explicit return
const square = (x) => {
    return x * x;
};

// Multi-line arrow function
const greet = (name) => {
    if (name) {
        return `Hello, ${name}!`;
    } else {
        return 'Hello!';
    }
};
```

## 8. Using Ternary Operator
- The ternary operator (condition ? true : false) format should be followed.

**Example:**
```
render() {
  return (
    condition ? <Component1 /> : <Component2 />
  );
}
```