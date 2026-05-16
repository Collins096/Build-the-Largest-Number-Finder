# 🧮 Largest Number Finder

A simple JavaScript function that finds the **largest number from each sub-array** inside a 2D array and returns them in a new array.

---

# 📌 Project Objective

Create a function that:

* Takes an array of arrays as input
* Finds the largest number in each sub-array
* Returns a new array containing those largest numbers

---

# 🧠 Example

### Input:

```javascript
largestOfAll([
  [4, 5, 1, 3],
  [13, 27, 18, 26],
  [32, 35, 37, 39],
  [1000, 1001, 857, 1]
]);
```

### Output:

```javascript
[5, 27, 39, 1001]
```

---

# 💻 How It Works

The function uses two loops:

## 1. Outer Loop

Goes through each sub-array.

## 2. Inner Loop

Checks every number inside that sub-array to find the largest value.

---

# 🧾 Code Implementation

```javascript
function largestOfAll(arr) {
  let results = [];

  for (let i = 0; i < arr.length; i++) {
    let largest = arr[i][0];

    for (let j = 0; j < arr[i].length; j++) {
      if (arr[i][j] > largest) {
        largest = arr[i][j];
      }
    }

    results.push(largest);
  }

  return results;
}
```

---

# 🧪 Test Cases

```javascript
largestOfAll([
  [4, 5, 1, 3],
  [13, 27, 18, 26],
  [32, 35, 37, 39],
  [1000, 1001, 857, 1]
]);
// [5, 27, 39, 1001]

largestOfAll([
  [13, 27, 18, 26],
  [4, 5, 1, 3],
  [32, 35, 97, 39],
  [1000000, 1001, 857, 1]
]);
// [27, 5, 97, 1000000]

largestOfAll([
  [17, 23, 25, 12],
  [25, 7, 34, 48],
  [4, -10, 18, 21],
  [-72, -3, -17, -10]
]);
// [25, 48, 21, -3]
```

---

# 🚀 Features

* Works with positive and negative numbers
* Handles multiple sub-arrays
* Beginner-friendly logic
* No external libraries required

---

# 📚 Concepts Learned

* Nested arrays (2D arrays)
* For loops
* Conditional statements
* Array manipulation
* Finding maximum values

---

# 🎯 Key Idea

We assume the first number in each sub-array is the largest, then compare it with the rest of the numbers to find the true maximum.

---

# 🔥 Possible Improvements

* Use `Math.max()` for a shorter solution
* Convert to arrow function
* Optimize using spread operator

Example improvement:

```javascript
Math.max(...arr[i])
```

---

# 📜 License

Free to use for learning and practice purposes.
