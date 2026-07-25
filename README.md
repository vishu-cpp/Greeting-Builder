# 💬 Dynamic Greeting Generator

A lightweight, modular JavaScript utility designed to generate personalized greetings based on full names and the time of day. Built with clean code practices and ES6+ standards.

---

## 🚀 Features

* **Modular Architecture:** Functional decomposition following the *Single Responsibility Principle*.
* **Modern ES6+ Syntax:** Utilizes clean template literals for string interpolation.
* **Early Return Pattern:** Clean control flow without bloated `if...else` chains.
* **Extensible Design:** Easily adaptable to add new time slots, localized languages, or name formats.

---

## 🛠️ Code Overview

The script consists of three core functions working together seamlessly:

1. **`formatName(firstName, lastName)`**: Combines individual name strings into a unified full-name format.
2. **`getGreeting(timeOfDay)`**: Resolves the appropriate salutation based on the specified time (`morning`, `afternoon`, or default `evening`).
3. **`createGreeting(firstName, lastName, timeOfDay)`**: Orchestrates the formatting and salutation helpers to construct the final output.

---

https://roadmap.sh/projects/js-greeting-builder
