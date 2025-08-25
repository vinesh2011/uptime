# Uptime Migration Plan

This document outlines a step-by-step plan for migrating the Uptime application to the latest versions of Node.js, MongoDB, and other dependent libraries. It also highlights deprecated libraries, suggests alternatives, and lists issues that need to be tracked and fixed during the migration process.

## Migration Plan

### 1. Environment Setup

- **Node.js:** Set up a modern Node.js development environment. The current LTS version (e.g., v20.x or later) is recommended.
- **MongoDB:** Set up a modern MongoDB instance. You can use a free tier from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) or run a local instance using [Docker](https://www.docker.com/).

### 2. Update `package.json`

- **Remove Engine Constraints:** Delete the `engines` section from `package.json` to prevent installation errors with modern Node.js and npm versions.
- **Update Dependencies:** Upgrade all dependencies to their latest stable versions. You can use a tool like `npm-check-updates` to automate this process:
  ```bash
  npx npm-check-updates -u
  ```

### 3. Install Dependencies

- **Install Packages:** After updating `package.json`, run `npm install` to download and install the new versions of all dependencies.

### 4. Iterative Testing and Fixing

- **Run Tests:** Execute the test suite using `npm test`. Expect numerous failures due to breaking changes in the upgraded libraries.
- **Fix Errors Incrementally:** Address the test failures one by one. This will involve refactoring the code to be compatible with the new APIs of the upgraded libraries. Refer to the "Issues to Track and Fix" section below for a list of known issues.

## Deprecated Libraries and Alternatives

- **`express-partials`**: This library is deprecated.
  - **Alternative:** Modern template engines like EJS have built-in support for partials using the `include` directive. For more complex layouts, consider using a library like `ejs-mate`.
- **`connect-flash`**: While it might still work, this library is quite old.
  - **Alternative:** You can manage flash messages manually using `express-session` or switch to a more modern alternative like `connect-flash-plus`.
- **`nodemailer@0.3.35`**: This version is ancient and has a completely different API.
  - **Alternative:** The latest version of `nodemailer` is promise-based and much more powerful. The email sending logic in the application will need to be rewritten to use the new API.
- **`express@3.2.0`**: Express has undergone significant changes since version 3.
  - **Alternative:** The migration to Express 5.x will require significant code changes, especially in middleware handling (e.g., replacing `express.bodyParser()` with `express.json()` and `express.urlencoded()`).
- **`socket.io@0.9.14`**: The API for Socket.IO has changed considerably.
  - **Alternative:** The client and server-side code for `socket.io` will need to be updated to be compatible with the latest version's API.

## Issues to Track and Fix

### Mongoose API Changes
- `Model.collection.remove()` is no longer available.
  - **Fix:** Replace with `Model.deleteMany({})`.
- `Model.deleteMany()` and other query methods now return promises instead of accepting callbacks.
  - **Fix:** Refactor asynchronous database operations to use `async/await` or `.then()` syntax.
- Connection options like `useNewUrlParser` and `useUnifiedTopology` are deprecated.
  - **Fix:** Remove these options from the `mongoose.connect` call.

### Express API Changes
- The `body-parser` middleware is no longer bundled with Express.
  - **Fix:** Replace `app.use(express.bodyParser())` with `app.use(express.json())` and `app.use(express.urlencoded({ extended: true }))`.
- Review and update the application's routing and middleware usage to align with modern Express practices.

### Asynchronous Code
- The project heavily relies on the `async` library with callbacks.
  - **Fix:** As you update promise-based libraries like Mongoose, refactor the surrounding code to use `async/await` and `Promise.all`. This will lead to more readable and maintainable code.

### Template Rendering
- With `express-partials` being deprecated, the view rendering logic needs to be updated.
  - **Fix:** Modify the EJS templates to use the `<%- include('path/to/partial') %>` syntax for including partials and layouts.

### Socket.IO API
- The `socket.io` client and server code will break after the upgrade.
  - **Fix:** Update the code to match the latest `socket.io` API. Refer to the official `socket.io` migration guides for details.
