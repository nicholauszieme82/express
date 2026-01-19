Here’s the Table of Contents (TOC) for the Express.js Blockchain Explorer Tutorial:

---

### **Table of Contents**

---

### **Chapter 1: Introduction to Express.js**

* Overview of Express.js

  * What is Express.js?
  * Setting up a basic Express.js server
  * Installing Express.js and creating your first app
  * Understanding Express.js structure and routing

---

### **Chapter 2: Setting Up PostgreSQL for the Project**

* PostgreSQL Basics

  * Introduction to PostgreSQL
  * Installing PostgreSQL locally
  * Connecting PostgreSQL with Node.js using `pg` library
* Setting Up the Database

  * Creating a database for the blockchain explorer
  * Creating tables for storing block and transaction data
  * Writing SQL queries to insert, update, and fetch blockchain data

---

### **Chapter 3: Project Setup**

* Creating the Express.js Project

  * Initializing a new Node.js project
  * Installing necessary dependencies (Express, pg, body-parser, etc.)
  * Setting up the basic project folder structure
  * Configuring the server to listen on `127.0.0.1:8545` for local testnet interaction
  * Creating a simple "Hello World" route to test the project setup

---

### **Chapter 4: Setting Up User Authentication with Sessions/Cookies**

* User Authentication Basics

  * Introduction to session and cookie-based authentication
  * Setting up `express-session` to handle user sessions
  * Storing user information in PostgreSQL
  * Simple authentication: Email and password authentication without email verification
* Implementing Login and Registration Pages

  * Creating HTML forms for login and registration
  * Handling POST requests for user authentication in Express.js
  * Implementing user login, logout, and session management

---

### **Chapter 5: Setting Up Templating in Express.js (HTML, CSS, and JS)**

* Templating in Express

  * Introduction to templating engines (EJS)
  * Setting up EJS in Express.js
  * Passing dynamic data from Express routes to EJS templates
* Creating Simple HTML Templates

  * Structuring basic HTML pages with EJS
  * Writing simple CSS and JS for styling and functionality
  * Creating a layout template to reuse across pages

---

### **Chapter 6: Interacting with the Ethereum Blockchain (Using Web3.js)**

* Introduction to Web3.js

  * What is Web3.js?
  * Installing and setting up Web3.js to connect to the Ethereum testnet
  * Fetching new blocks every 3 seconds from the Ethereum local testnet
* Interacting with Blockchain Data

  * Fetching block data and transaction hashes
  * Parsing and processing data from the blockchain
  * Understanding and handling the structure of Ethereum blocks and transactions

---

### **Chapter 7: Storing Blockchain Data in PostgreSQL**

* Creating Database Tables for Blockchain Data

  * Creating tables for storing blocks and transactions in PostgreSQL
  * Writing SQL queries to insert block and transaction data
* Inserting Data into the Database

  * Inserting new block data into the database every 3 seconds
  * Handling new transactions found in blocks and storing them in a separate table
  * Writing functions to check if new blocks or transactions exist and update the database

---

### **Chapter 8: Displaying Blockchain Data on the Frontend (HTML Pages)**

* Displaying Block and Transaction Data

  * Rendering dynamic block data on the HTML page
  * Rendering transaction data and making block number and transaction hash clickable
  * Linking to separate pages for block details and transaction details
* Creating Pages for Block and Transaction Details

  * Setting up routes for displaying block and transaction details
  * Rendering detailed block and transaction information on separate pages

---

### **Chapter 9: Building the Frontend UI (HTML, CSS, and JS)**

* Creating Simple, Responsive UI

  * Writing HTML and CSS to build a basic, clean UI
  * Using basic JavaScript for functionality (clicking links, handling events)
  * Implementing navigation between pages (Home, Block Details, Transaction Details)
* Designing Pages for User Login, Blockchain Explorer, and Details

  * Designing the user authentication pages (Login/Register)
  * Creating a simple dashboard to view the blockchain and transactions

---

### **Chapter 10: Testing and Debugging the Project**

* Testing the Ethereum Blockchain Fetching Functionality

  * Testing if the application successfully fetches new blocks and transactions
  * Verifying that the blocks and transactions are correctly inserted into the PostgreSQL database
* Testing User Authentication

  * Ensuring the login, registration, and session management are working as expected
  * Handling edge cases like invalid login credentials or session expiration
* Debugging the Application

  * Using `console.log` and other debugging tools to troubleshoot common errors

---

### **Chapter 11: PostgreSQL User Management and Permissions**

* Creating a New User in PostgreSQL

  * SQL commands to create a new user in PostgreSQL
  * Granting permissions to the new user
  * Assigning roles for secure database access
* Database Table Creation and Deletion Scripts

  * SQL scripts to create necessary tables (blocks, transactions)
  * Writing a script to delete data when needed for testing purposes

---

### **Chapter 12: Final Project Walkthrough**

* Putting Everything Together

  * Integrating all the individual parts (Express.js routes, blockchain fetching, database interaction, templating) into the final project
  * Reviewing the complete project structure and code
  * Ensuring everything works smoothly: frontend, backend, blockchain interaction, and database

---

### **Bonus Chapter: Deploying the Project (Optional)**

* Deploying the Express.js Application

  * Introduction to deployment platforms (Heroku, DigitalOcean, etc.)
  * Setting up the project for deployment
  * Configuring environment variables and database connections
  * Deploying the project to the cloud for public access

---

### **PostgreSQL Commands for User Management**

1. **Creating a New User**:

   ```sql
   CREATE USER username WITH PASSWORD 'password';
   ```

2. **Granting Permissions**:

   ```sql
   GRANT ALL PRIVILEGES ON DATABASE dbname TO username;
   ```

3. **Creating Tables (Blockchain and Transaction tables)**:

   ```sql
   CREATE TABLE blocks (
       block_number INT PRIMARY KEY,
       block_hash TEXT NOT NULL,
       timestamp TIMESTAMP
   );

   CREATE TABLE transactions (
       tx_hash TEXT PRIMARY KEY,
       block_number INT REFERENCES blocks(block_number),
       sender_address TEXT,
       receiver_address TEXT,
       amount DECIMAL
   );
   ```

4. **Deleting Data (For testing purposes)**:

   ```sql
   DELETE FROM transactions;
   DELETE FROM blocks;
   ```

---

### **Conclusion**

This tutorial will guide you from the basics of Express.js to creating a fully functional blockchain explorer, with user authentication, PostgreSQL data storage, Ethereum blockchain interaction, and frontend templating. Each chapter builds upon the last to gradually help you create a real-world project. By the end, you'll have the skills to develop your own blockchain applications.

---

This is the **Table of Contents (TOC)**. Would you like me to continue with the next steps or make any changes?

Let’s go through **Chapter 1: Introduction to Express.js** with detailed explanations and code examples. I’ll provide the content below:

---

### **Chapter 1: Introduction to Express.js**

---

#### **Overview of Express.js**

**What is Express.js?**

Express.js is a minimal and flexible Node.js web application framework. It provides a robust set of features for building web and mobile applications, APIs, and servers. Built on top of Node.js, Express helps manage routing, handle HTTP requests and responses, and support middleware.

Express.js makes it easy to create server-side logic and interact with databases, which is why it's a go-to tool for building backend services. It simplifies the process of setting up routes, managing HTTP requests, and handling responses.

**Why use Express.js?**

* Lightweight and fast
* Simple routing and middleware handling
* Seamless integration with various databases like PostgreSQL, MongoDB, etc.
* Extensible with a wide range of plugins
* Easy to use with minimal configuration

---

#### **Setting up a Basic Express.js Server**

**Step-by-Step Guide to Setting Up an Express.js Server**

1. **Install Node.js**
   First, make sure you have Node.js installed. If not, download and install it from [Node.js official website](https://nodejs.org/).

2. **Initialize a New Node.js Project**
   To begin, open your terminal/command prompt and create a new folder for your project. Run the following command to initialize a new Node.js project:

   ```bash
   mkdir express-blockchain
   cd express-blockchain
   npm init -y
   ```

3. **Install Express.js**
   Now, install Express.js as a dependency for your project:

   ```bash
   npm install express
   ```

4. **Create `app.js`**
   Create a new file named `app.js` in your project folder. This will serve as the entry point for your application.

5. **Write Basic Express Server Code**

   Inside `app.js`, write the following code to create a simple Express server:

   ```javascript
   // Import express
   const express = require('express');

   // Create an instance of express
   const app = express();

   // Define a route that listens for GET requests on the root URL
   app.get('/', (req, res) => {
     res.send('Hello, Express.js!');
   });

   // Start the server on port 3000
   app.listen(3000, () => {
     console.log('Server is running on http://localhost:3000');
   });
   ```

6. **Run the Server**

   Save the `app.js` file and run your server by executing the following command in the terminal:

   ```bash
   node app.js
   ```

   This will start the server on `http://localhost:3000`. When you navigate to that URL in your browser, you should see the message `Hello, Express.js!`.

---

#### **Understanding Express.js Structure and Routing**

**1. Express Structure**

The basic structure of an Express.js app typically involves the following components:

* **Routes**: Define endpoints for your application to handle HTTP requests.
* **Middleware**: Functions that run during the lifecycle of a request. Middleware can perform actions like logging, authentication, and modifying the request/response objects.
* **Controllers**: Define the logic for each route (usually placed in separate files for organization).
* **Views/Templating**: Define the HTML structure for rendering dynamic content (using engines like EJS, Pug, etc.).

For example:

```bash
express-blockchain/
├── app.js              # Main app file
├── controllers/        # Folder for route controllers
│   ├── blockchain.js   # Blockchain-related routes and logic
├── models/             # Folder for models (e.g., database queries)
├── views/              # Folder for HTML views (if using EJS or other templating engines)
└── public/             # Static files (CSS, JS, images)
```

**2. Express Routing**

Routing in Express defines how the server responds to HTTP requests made to specific endpoints. Here's how you can define different routes:

```javascript
// Root route
app.get('/', (req, res) => {
  res.send('Welcome to the Blockchain Explorer!');
});

// Block route to view block details
app.get('/block/:blockNumber', (req, res) => {
  const blockNumber = req.params.blockNumber;
  res.send(`Details for block number ${blockNumber}`);
});

// Transaction route to view transaction details
app.get('/transaction/:txHash', (req, res) => {
  const txHash = req.params.txHash;
  res.send(`Details for transaction hash ${txHash}`);
});
```

In this example, Express.js defines three routes:

* `/`: Root route
* `/block/:blockNumber`: A route to view details for a specific block.
* `/transaction/:txHash`: A route to view details for a transaction.

You can see that parameters like `:blockNumber` and `:txHash` are dynamically passed to the route handler. These parameters are accessed via `req.params`.

---

#### **Conclusion of Chapter 1**

In this chapter, you've learned how to:

* Install and set up Express.js.
* Create a basic server and handle HTTP requests.
* Understand routing and how to define dynamic routes in Express.

This chapter sets the foundation for building more complex applications with Express.js. As we continue with the tutorial, we will explore more advanced features like interacting with databases, handling user authentication, and integrating external APIs.

---

Let me know if you would like to move on to **Chapter 2**, or if you need any adjustments or additional details for Chapter 1!

Great! Let’s move on to **Chapter 2: Setting Up PostgreSQL for the Project**. Here’s a detailed breakdown:

---

### **Chapter 2: Setting Up PostgreSQL for the Project**

---

#### **PostgreSQL Basics**

**What is PostgreSQL?**

PostgreSQL is an open-source relational database management system (RDBMS). It is known for its robustness, scalability, and support for advanced data types. In the context of our blockchain explorer project, PostgreSQL will store data such as blocks and transactions fetched from the Ethereum blockchain.

Why use PostgreSQL for this project?

* **Reliability**: PostgreSQL ensures data consistency and durability.
* **Scalability**: It can handle large datasets, which is essential for blockchain data.
* **SQL Compliance**: It supports advanced queries, making it suitable for complex blockchain operations.

---

#### **Installing PostgreSQL Locally**

To interact with PostgreSQL from Node.js, you need to install the database and the `pg` package, which is a PostgreSQL client for Node.js.

**Step 1: Install PostgreSQL**

* Download and install PostgreSQL from the official website: [PostgreSQL Download](https://www.postgresql.org/download/).
* During installation, choose to install pgAdmin (a GUI to interact with PostgreSQL).

**Step 2: Verify Installation**

* Open a terminal and run the following command to verify PostgreSQL is installed:

  ```bash
  psql --version
  ```

  You should see the version of PostgreSQL that was installed.

---

#### **Connecting PostgreSQL with Node.js Using the `pg` Library**

1. **Install the `pg` Library**
   In your project directory, install the `pg` package using npm:

   ```bash
   npm install pg
   ```

2. **Create a Database Connection**
   In your `app.js`, create a `db.js` file to configure the PostgreSQL connection.

   Here’s how to set up the database connection:

   ```javascript
   const { Client } = require('pg');

   const client = new Client({
     user: 'your_username',     // Replace with your PostgreSQL username
     host: 'localhost',
     database: 'blockchain_explorer',  // Replace with your database name
     password: 'your_password',  // Replace with your password
     port: 5432,                // Default port for PostgreSQL
   });

   client.connect()
     .then(() => console.log('Connected to PostgreSQL'))
     .catch((err) => console.error('Connection error', err.stack));
   ```

3. **Test the Database Connection**
   To test the connection, run your `app.js`:

   ```bash
   node app.js
   ```

   If the connection is successful, you should see the message `Connected to PostgreSQL`.

---

#### **Setting Up the Database**

Now, let’s create the necessary tables to store blockchain data (blocks and transactions).

1. **Create the Blockchain Database**

   Open PostgreSQL and create a new database called `blockchain_explorer`:

   ```sql
   CREATE DATABASE blockchain_explorer;
   ```

2. **Create Tables for Blockchain Data**

   To store the block and transaction data, we need two tables:

   * `blocks`: To store information about the blocks.
   * `transactions`: To store transaction details related to each block.

   Here's the SQL code to create these tables:

   ```sql
   CREATE TABLE blocks (
       block_number INT PRIMARY KEY,
       block_hash TEXT NOT NULL,
       timestamp TIMESTAMP,
       difficulty DECIMAL,  -- Example additional field for block difficulty
       miner TEXT           -- Example field to store the miner's address
   );

   CREATE TABLE transactions (
       tx_hash TEXT PRIMARY KEY,
       block_number INT REFERENCES blocks(block_number),
       sender_address TEXT,
       receiver_address TEXT,
       amount DECIMAL,
       timestamp TIMESTAMP  -- Add timestamp for each transaction
   );
   ```

3. **Verify the Tables Creation**

   After running the above SQL commands in the PostgreSQL command line (`psql`) or using pgAdmin, verify that the tables were created:

   ```sql
   \d blocks;
   \d transactions;
   ```

   This will display the structure of the `blocks` and `transactions` tables.

---

#### **Writing SQL Queries to Insert, Update, and Fetch Blockchain Data**

**1. Inserting Data into the Database**

To insert new blockchain data into the tables, you’ll use the following SQL query format.

Example of inserting a new block:

```sql
INSERT INTO blocks (block_number, block_hash, timestamp, difficulty, miner)
VALUES (12345, '0xabc123', NOW(), 1000, '0x1234567890abcdef');
```

Example of inserting a new transaction:

```sql
INSERT INTO transactions (tx_hash, block_number, sender_address, receiver_address, amount, timestamp)
VALUES ('0x123abc', 12345, '0xabcdef123', '0x987654321', 10.5, NOW());
```

**2. Fetching Data from the Database**

To fetch the details of a block:

```sql
SELECT * FROM blocks WHERE block_number = 12345;
```

To fetch all transactions in a block:

```sql
SELECT * FROM transactions WHERE block_number = 12345;
```

---

#### **Conclusion of Chapter 2**

In this chapter, we covered:

* **PostgreSQL Basics**: An introduction to PostgreSQL and why it’s ideal for this project.
* **Installing PostgreSQL**: A step-by-step guide to install PostgreSQL locally.
* **Setting Up the Database**: Creating a PostgreSQL database and tables for storing blockchain data.
* **Connecting PostgreSQL with Node.js**: Setting up the connection to PostgreSQL using the `pg` library.
* **Inserting and Fetching Data**: Writing SQL queries to insert and fetch blockchain data.

This sets the stage for integrating the blockchain data into your Express.js app in the next chapters.

---

Would you like to proceed to **Chapter 3**, or do you need any further explanations or adjustments here?

Great! Let's move on to **Chapter 3: Project Setup**.

---

### **Chapter 3: Project Setup**

---

#### **Creating the Express.js Project**

In this chapter, we will set up the Express.js project and ensure everything is ready for development. The steps include initializing a Node.js project, installing necessary dependencies, and configuring your server to interact with the Ethereum testnet.

---

#### **Step 1: Initializing a New Node.js Project**

To begin, let’s initialize a new Node.js project.

1. **Create a new directory for your project**:

   In your terminal, navigate to the location where you want to create the project. For example:

   ```bash
   mkdir express-blockchain-explorer
   cd express-blockchain-explorer
   ```

2. **Initialize a new Node.js project**:

   Run the following command to initialize a new Node.js project. This will create a `package.json` file in your project directory.

   ```bash
   npm init -y
   ```

   The `-y` flag will automatically fill out the package details with default values.

---

#### **Step 2: Installing Necessary Dependencies**

Now, let’s install the required dependencies for your project:

1. **Install Express.js**:

   Express.js will be the core framework for your project, and you can install it by running:

   ```bash
   npm install express
   ```

2. **Install PostgreSQL Client (`pg`)**:

   To interact with PostgreSQL, we need the `pg` library, which is the PostgreSQL client for Node.js:

   ```bash
   npm install pg
   ```

3. **Install Body-Parser**:

   Body-parser is a middleware for parsing incoming request bodies in a middleware before your handlers, available under the `req.body` property. This will help us handle POST requests.

   ```bash
   npm install body-parser
   ```

4. **Install EJS (for Templating)**:

   We will be using EJS as the templating engine to render dynamic content in the frontend. Install it by running:

   ```bash
   npm install ejs
   ```

---

#### **Step 3: Setting Up the Basic Project Folder Structure**

Once the dependencies are installed, set up the basic folder structure for your project. The folder structure will look like this:

```
express-blockchain-explorer/
│
├── app.js              # Main Express server file
├── controllers/        # Controllers for handling routes
│   └── blockchain.js   # Handle blockchain-related routes
├── models/             # Models for database interaction
│   └── db.js           # PostgreSQL database configuration
├── public/             # Static files (CSS, JS, images)
│   ├── styles/         # CSS files
│   └── scripts/        # JavaScript files
├── views/              # EJS views for HTML templates
│   └── index.ejs       # Home page template
└── package.json        # Project metadata
```

---

#### **Step 4: Configuring the Server to Listen on `127.0.0.1:8545`**

Now, let’s set up the server in `app.js` to listen on `127.0.0.1:8545`, the address for your local Ethereum testnet (such as Hardhat or Ganache).

1. **Create the `app.js` file**:

   In the root folder of your project, create a file named `app.js`. This will be the entry point for the Express application.

2. **Write the following code to set up the server**:

```javascript
// Import the express module
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
const port = 3000; // Use port 3000 for Express.js server

// Middleware to parse incoming JSON bodies
app.use(bodyParser.json());

// Set up EJS templating engine
app.set('view engine', 'ejs');

// Define a simple route
app.get('/', (req, res) => {
  res.send('Welcome to the Blockchain Explorer!');
});

// Start the Express server
app.listen(port, () => {
  console.log(`Server is running on http://localhost:${port}`);
});
```

This code will create a basic server that listens on `http://localhost:3000` and responds with a "Welcome" message.

---

#### **Step 5: Create a Simple "Hello World" Route to Test the Project Setup**

Now, let’s create a simple test route to verify that everything is working.

1. **Create the Home Route**:

   In `app.js`, add a route that renders an EJS view. We’ll start with a simple home route:

```javascript
app.get('/', (req, res) => {
  res.render('index'); // Render the 'index.ejs' view
});
```

2. **Create the `views` Folder**:

   Create a `views` folder in your project root directory. Inside the `views` folder, create an `index.ejs` file with the following content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blockchain Explorer</title>
</head>
<body>
  <h1>Welcome to the Blockchain Explorer!</h1>
  <p>This is the home page of your Express.js app.</p>
</body>
</html>
```

3. **Run the Project**:

   Save your files and run the project with the following command:

```bash
node app.js
```

Now, open your browser and go to `http://localhost:3000`. You should see the message "Welcome to the Blockchain Explorer!" rendered by the `index.ejs` view.

---

#### **Conclusion of Chapter 3**

In this chapter, you’ve:

* Initialized the Express.js project and installed necessary dependencies.
* Set up the folder structure for the project.
* Configured the server to listen on `127.0.0.1:8545` (for local testnet interaction).
* Created a basic Express route to render a dynamic view with EJS.

This sets the foundation for adding more functionality to your project in the following chapters, such as interacting with the Ethereum blockchain and setting up the PostgreSQL database.

---

Would you like to proceed to **Chapter 4**, or do you need more details or adjustments for this chapter?

Let's move on to **Chapter 4: Setting Up User Authentication with Sessions/Cookies**.

---

### **Chapter 4: Setting Up User Authentication with Sessions/Cookies**

---

#### **User Authentication Basics**

In this chapter, we will implement a simple authentication system for the Blockchain Explorer application. Users will be able to register, log in, and access their session-based data.

We will be using **express-session** for session management and **bcryptjs** for hashing user passwords securely. Sessions will allow us to persist user data (such as login status) between page requests.

---

#### **Step 1: Install Dependencies**

1. **Install the required libraries**:

   Run the following command to install the `express-session` and `bcryptjs` libraries:

   ```bash
   npm install express-session bcryptjs
   ```

2. **Setting Up `express-session`**:
   Express sessions help store user data on the server-side between HTTP requests. We will use this to store the user's login session after they authenticate.

---

#### **Step 2: Setting Up the Session Middleware**

We will configure `express-session` to handle user sessions in `app.js`.

1. **Modify `app.js`**:

   Add the following code to enable session handling:

```javascript
const express = require('express');
const session = require('express-session');
const bodyParser = require('body-parser');
const bcrypt = require('bcryptjs');  // For password hashing
const app = express();
const port = 3000; // Port for the server

// Middleware to parse incoming JSON bodies
app.use(bodyParser.json());

// Configure express-session
app.use(session({
  secret: 'your-secret-key',    // Change this secret for added security
  resave: false,
  saveUninitialized: true
}));

// Set up EJS templating engine
app.set('view engine', 'ejs');

// Mock user data for demonstration (to be replaced with database data later)
const users = [
  { email: 'test@example.com', password: '$2a$10$UJ7M9k99vH.BoC5zFJBDm.oy3KHAluU2iF9mZEmNdy7lU1wa2uKSi' }  // bcrypt hashed password for "password123"
];

// Render the login page
app.get('/login', (req, res) => {
  res.render('login');
});

// Handle login form submission
app.post('/login', (req, res) => {
  const { email, password } = req.body;

  // Find the user by email
  const user = users.find(u => u.email === email);
  if (!user) {
    return res.status(401).send('Invalid credentials');
  }

  // Compare the provided password with the stored hash
  bcrypt.compare(password, user.password, (err, result) => {
    if (err || !result) {
      return res.status(401).send('Invalid credentials');
    }

    // If valid, store the user in the session
    req.session.user = { email: user.email };
    res.redirect('/dashboard'); // Redirect to the dashboard after successful login
  });
});

// Dashboard route (only accessible to logged-in users)
app.get('/dashboard', (req, res) => {
  if (!req.session.user) {
    return res.redirect('/login');  // Redirect to login if not authenticated
  }

  res.render('dashboard', { user: req.session.user });
});

// Handle logout
app.get('/logout', (req, res) => {
  req.session.destroy((err) => {
    if (err) {
      return res.status(500).send('Error logging out');
    }
    res.redirect('/login');
  });
});

// Start the server
app.listen(port, () => {
  console.log(`Server is running on http://localhost:${port}`);
});
```

---

#### **Step 3: Creating the Login and Dashboard Pages**

1. **Create the `login.ejs` file**:

   In the `views` folder, create a file called `login.ejs` with the following content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Login</title>
</head>
<body>
  <h1>Login</h1>
  <form action="/login" method="POST">
    <label for="email">Email:</label>
    <input type="email" name="email" required /><br>
    <label for="password">Password:</label>
    <input type="password" name="password" required /><br>
    <button type="submit">Login</button>
  </form>
  <p>Don't have an account? <a href="/register">Register here</a></p>
</body>
</html>
```

2. **Create the `dashboard.ejs` file**:

   In the `views` folder, create a file called `dashboard.ejs` with the following content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dashboard</title>
</head>
<body>
  <h1>Welcome, <%= user.email %>!</h1>
  <p>This is your dashboard.</p>
  <a href="/logout">Logout</a>
</body>
</html>
```

---

#### **Step 4: Implementing Registration (Optional)**

You can implement a registration route as well, where users can create their accounts. This is done by hashing the password and storing the user in a database (PostgreSQL).

1. **Create a Register Route**:

   Add the following route to handle user registration:

```javascript
app.get('/register', (req, res) => {
  res.render('register');
});

app.post('/register', (req, res) => {
  const { email, password } = req.body;
  
  // Check if the email is already taken
  const existingUser = users.find(u => u.email === email);
  if (existingUser) {
    return res.status(400).send('Email is already registered');
  }

  // Hash the password before saving it
  bcrypt.hash(password, 10, (err, hashedPassword) => {
    if (err) return res.status(500).send('Error hashing password');

    // Save the user (for demonstration purposes, we're just using a mock array)
    users.push({ email, password: hashedPassword });

    res.redirect('/login'); // Redirect to login after successful registration
  });
});
```

2. **Create the `register.ejs` file**:

   In the `views` folder, create a file called `register.ejs`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Register</title>
</head>
<body>
  <h1>Register</h1>
  <form action="/register" method="POST">
    <label for="email">Email:</label>
    <input type="email" name="email" required /><br>
    <label for="password">Password:</label>
    <input type="password" name="password" required /><br>
    <button type="submit">Register</button>
  </form>
  <p>Already have an account? <a href="/login">Login here</a></p>
</body>
</html>
```

---

#### **Conclusion of Chapter 4**

In this chapter, we have:

* Set up **session-based user authentication** using **express-session**.
* Used **bcryptjs** to hash passwords for secure storage.
* Created routes for **login**, **logout**, and **dashboard**.
* Implemented a simple user registration flow (optional but useful for a complete app).

This sets the foundation for securing your blockchain explorer app and ensuring that only authenticated users can access certain features.

---

Would you like to proceed to **Chapter 5** or need any clarifications or adjustments for this chapter?

Let’s move on to **Chapter 5: Setting Up Templating in Express.js (HTML, CSS, and JS)**.

---

### **Chapter 5: Setting Up Templating in Express.js (HTML, CSS, and JS)**

---

#### **Templating in Express**

Express.js allows us to render dynamic HTML pages by using a templating engine. In this tutorial, we will use **EJS (Embedded JavaScript)** as the templating engine. EJS lets you embed JavaScript code inside HTML to display dynamic content, such as blockchain data, based on user interaction or database results.

EJS is simple to set up, and it's widely used in Express.js projects for rendering HTML views dynamically.

---

#### **Step 1: Setting Up EJS in Express.js**

1. **Install EJS**:

   First, make sure you have installed EJS by running the following command:

   ```bash
   npm install ejs
   ```

2. **Configure EJS in `app.js`**:

   In your `app.js` file, set up the EJS templating engine as follows:

   ```javascript
   const express = require('express');
   const bodyParser = require('body-parser');
   const session = require('express-session');
   const bcrypt = require('bcryptjs');
   const app = express();
   const port = 3000;

   // Set up EJS templating engine
   app.set('view engine', 'ejs');

   // Middleware for parsing JSON bodies
   app.use(bodyParser.json());

   // Middleware to manage sessions
   app.use(session({
     secret: 'your-secret-key',
     resave: false,
     saveUninitialized: true
   }));

   // Serve static files (CSS, JS)
   app.use(express.static('public'));
   ```

   By setting `app.set('view engine', 'ejs')`, Express knows that the views will be rendered with EJS.

---

#### **Step 2: Creating Simple HTML Templates with EJS**

1. **Create the `views` Folder**:

   In your project directory, create a folder called `views`. This is where all your EJS templates will go.

2. **Create the `index.ejs` File**:

   In the `views` folder, create a file named `index.ejs`. This will serve as the homepage template for your application.

   ```html
   <!DOCTYPE html>
   <html lang="en">
   <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Blockchain Explorer</title>
   </head>
   <body>
     <h1>Welcome to the Blockchain Explorer</h1>
     <p>View blockchain data, transactions, and blocks.</p>

     <% if (user) { %>
       <p>Logged in as: <%= user.email %></p>
       <a href="/logout">Logout</a>
     <% } else { %>
       <a href="/login">Login</a> | <a href="/register">Register</a>
     <% } %>

     <h2>Latest Blocks</h2>
     <!-- Add a section to display dynamic blockchain data here -->
   </body>
   </html>
   ```

   **Explanation**:

   * `<% if (user) { %> ... <% } %>` is an EJS template syntax for conditional rendering. If the user is logged in, their email is displayed. Otherwise, the login and register links are shown.
   * `<%= user.email %>` is used to output the user's email in the HTML.

3. **Create the `login.ejs` File**:

   Similarly, create the `login.ejs` file in the `views` folder to handle the login page template:

   ```html
   <!DOCTYPE html>
   <html lang="en">
   <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1.0">
     <title>Login</title>
   </head>
   <body>
     <h1>Login</h1>
     <form action="/login" method="POST">
       <label for="email">Email:</label>
       <input type="email" name="email" required><br>
       <label for="password">Password:</label>
       <input type="password" name="password" required><br>
       <button type="submit">Login</button>
     </form>
     <p>Don't have an account? <a href="/register">Register here</a></p>
   </body>
   </html>
   ```

   This form allows users to log in by submitting their email and password.

---

#### **Step 3: Adding CSS and JavaScript for Styling and Functionality**

1. **Create the `public` Folder**:

   In the root directory of your project, create a folder called `public` to store static assets like CSS, JavaScript, and images.

2. **Create the `styles` Folder**:

   Inside the `public` folder, create a folder called `styles` and add a file named `style.css`:

   ```css
   body {
     font-family: Arial, sans-serif;
     background-color: #f4f4f4;
     margin: 0;
     padding: 20px;
   }

   h1 {
     color: #333;
   }

   a {
     color: #007BFF;
     text-decoration: none;
   }

   a:hover {
     text-decoration: underline;
   }

   .container {
     width: 80%;
     margin: auto;
   }

   form {
     background-color: #fff;
     padding: 20px;
     border-radius: 8px;
     box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
   }

   label, input, button {
     display: block;
     width: 100%;
     margin-bottom: 10px;
   }

   button {
     background-color: #007BFF;
     color: white;
     padding: 10px;
     border: none;
     cursor: pointer;
   }

   button:hover {
     background-color: #0056b3;
   }
   ```

   This basic CSS file will style your pages and make them look cleaner.

3. **Add JavaScript for Basic Interactivity (Optional)**:

   In the `public/scripts` folder, create a `script.js` file to add basic interactivity (e.g., handling form validation, dynamic content updates).

   ```javascript
   // Example: Basic form validation
   document.querySelector("form").addEventListener("submit", function(event) {
     const email = document.querySelector("input[name='email']").value;
     const password = document.querySelector("input[name='password']").value;

     if (!email || !password) {
       alert("Please fill in both fields.");
       event.preventDefault();  // Prevent form submission
     }
   });
   ```

---

#### **Step 4: Using Dynamic Data in Templates**

To pass dynamic data to your EJS templates, you need to pass it from your Express routes. Here’s how to send the data to the `index.ejs` view:

1. **Modify the Route to Send Dynamic Data**:

   In `app.js`, update the route to send a `user` object to the template:

```javascript
app.get('/', (req, res) => {
  const user = req.session.user;  // Get user data from session
  res.render('index', { user });
});
```

This ensures that the user data (such as email) is passed to the `index.ejs` template, where it can be dynamically displayed.

---

#### **Conclusion of Chapter 5**

In this chapter, we have:

* Set up **EJS** as the templating engine in Express.js.
* Created dynamic views with **HTML**, **CSS**, and **JavaScript**.
* Rendered dynamic data (such as user information) using EJS syntax.
* Styled the application with basic CSS and added JavaScript for interactivity.

The ability to render dynamic data and use templates will be crucial as we move forward with displaying blockchain data and integrating the frontend with the backend.

---

Would you like to proceed to **Chapter 6** or make any changes or additions to **Chapter 5**?

Let's move on to **Chapter 6: Interacting with the Ethereum Blockchain (Using Web3.js)**.

---

### **Chapter 6: Interacting with the Ethereum Blockchain (Using Web3.js)**

---

#### **Introduction to Web3.js**

**What is Web3.js?**

Web3.js is a JavaScript library that allows you to interact with the Ethereum blockchain. It enables communication between your web applications and the Ethereum network, whether it's a local testnet (like Hardhat or Ganache) or the main Ethereum network.

Using Web3.js, you can fetch blockchain data, send transactions, and interact with smart contracts. In this chapter, we will use Web3.js to fetch new blocks from an Ethereum testnet every 3 seconds and store the data in our PostgreSQL database.

---

#### **Step 1: Installing and Setting Up Web3.js**

To begin, install the **Web3.js** library using npm:

```bash
npm install web3
```

Once the installation is complete, we can set up Web3.js to connect to a local Ethereum testnet.

---

#### **Step 2: Setting Up Web3.js to Connect to the Ethereum Local Testnet**

For this tutorial, we'll use **Hardhat** or **Ganache** as the Ethereum local testnet. Both of these tools allow you to spin up a local Ethereum network for testing purposes.

1. **Install Hardhat (if not already installed)**

   You can install Hardhat globally by running:

   ```bash
   npm install --save-dev hardhat
   ```

   Or use Ganache GUI/CLI if you prefer.

2. **Connect Web3.js to Hardhat/Local Ethereum Node**

   In `app.js`, set up the Web3 instance to connect to the local Ethereum testnet (assuming it's running on `127.0.0.1:8545`):

```javascript
const Web3 = require('web3');
const web3 = new Web3('http://127.0.0.1:8545');  // Connect to local Ethereum testnet (Hardhat or Ganache)

web3.eth.getBlockNumber()
  .then((blockNumber) => {
    console.log('Latest Block Number:', blockNumber);
  })
  .catch((err) => {
    console.log('Error fetching block number:', err);
  });
```

This code connects to the local Ethereum testnet and fetches the latest block number. This is just the beginning of what we can do with Web3.js.

---

#### **Step 3: Fetching New Blocks Every 3 Seconds**

We will now fetch new blocks from the local Ethereum testnet every 3 seconds and store the block data in PostgreSQL.

1. **Create a Function to Fetch New Blocks**:

   Add the following code to `app.js` to fetch the latest block and insert it into the database:

```javascript
const { Client } = require('pg');

// Database connection (you should configure this as per your database setup)
const client = new Client({
  user: 'your_username',
  host: 'localhost',
  database: 'blockchain_explorer',
  password: 'your_password',
  port: 5432,
});

client.connect()
  .then(() => console.log('Connected to PostgreSQL'))
  .catch((err) => console.error('Connection error', err.stack));

async function fetchAndStoreBlock() {
  try {
    // Fetch the latest block number
    const latestBlockNumber = await web3.eth.getBlockNumber();
    const latestBlock = await web3.eth.getBlock(latestBlockNumber);

    // Prepare the block data for insertion
    const { number, hash, timestamp } = latestBlock;
    const difficulty = latestBlock.difficulty;
    const miner = latestBlock.miner;

    // Insert the block into the database
    await client.query(
      'INSERT INTO blocks (block_number, block_hash, timestamp, difficulty, miner) VALUES ($1, $2, TO_TIMESTAMP($3), $4, $5)',
      [number, hash, timestamp, difficulty, miner]
    );

    console.log(`Block ${number} inserted into the database.`);

    // Optionally, fetch and store transactions for this block
    for (let txHash of latestBlock.transactions) {
      const transaction = await web3.eth.getTransaction(txHash);
      await client.query(
        'INSERT INTO transactions (tx_hash, block_number, sender_address, receiver_address, amount, timestamp) VALUES ($1, $2, $3, $4, $5, TO_TIMESTAMP($6))',
        [transaction.hash, number, transaction.from, transaction.to, web3.utils.fromWei(transaction.value, 'ether'), timestamp]
      );
      console.log(`Transaction ${transaction.hash} inserted into the database.`);
    }
  } catch (err) {
    console.error('Error fetching and storing block:', err);
  }
}

// Fetch new blocks every 3 seconds
setInterval(fetchAndStoreBlock, 3000);
```

**Explanation**:

* This function fetches the latest block using `web3.eth.getBlock()`.
* It inserts the block data into the `blocks` table in PostgreSQL.
* It also fetches all transactions in the block and stores them in the `transactions` table.

2. **Test the Function**:

   Run the application by executing:

   ```bash
   node app.js
   ```

   This will start fetching blocks from the Ethereum local testnet every 3 seconds and store the data in PostgreSQL.

---

#### **Step 4: Handling Blockchain Data**

Once the block and transaction data is inserted into PostgreSQL, you can query the database to display this data on the frontend. For example, you can fetch the latest block and show it on your website.

**Fetching the Latest Block in a Route**:

Add this route to `app.js` to serve the latest block to the frontend:

```javascript
app.get('/latest-block', async (req, res) => {
  try {
    const result = await client.query('SELECT * FROM blocks ORDER BY block_number DESC LIMIT 1');
    const latestBlock = result.rows[0];
    res.render('latest-block', { block: latestBlock });
  } catch (err) {
    res.status(500).send('Error fetching latest block');
  }
});
```

This will render the latest block using EJS. You can add this data to a `latest-block.ejs` file to display on the frontend.

---

#### **Conclusion of Chapter 6**

In this chapter, we have:

* Installed and configured **Web3.js** to connect to a local Ethereum testnet.
* Set up a function to fetch new blocks from the blockchain every 3 seconds.
* Stored block and transaction data in **PostgreSQL**.
* Created a simple route to serve the latest block data to the frontend.

With this functionality, we now have a dynamic blockchain explorer that updates with the latest block data every 3 seconds.

---

Would you like to proceed to **Chapter 7** or make any modifications to this chapter?

Let’s move on to **Chapter 7: Storing Blockchain Data in PostgreSQL**.

---

### **Chapter 7: Storing Blockchain Data in PostgreSQL**

---

#### **Creating Database Tables for Blockchain Data**

In this chapter, we will focus on creating and managing PostgreSQL tables to store the blockchain data fetched from Ethereum. We already created a `blocks` table and a `transactions` table in Chapter 2, but here we will look into how to enhance them and how to handle inserting, updating, and querying the data efficiently.

---

#### **Step 1: Reviewing and Enhancing the Database Tables**

To store all relevant blockchain data, we will ensure that our `blocks` and `transactions` tables contain enough fields to handle all the data coming from the Ethereum blockchain.

1. **`blocks` Table**

   The `blocks` table stores details about each block. We will ensure that it includes fields such as:

   * `block_number`: The block number (primary key).
   * `block_hash`: The hash of the block.
   * `timestamp`: The timestamp when the block was created.
   * `difficulty`: The difficulty level for mining the block.
   * `miner`: The address of the miner who mined the block.

   The SQL code to create the `blocks` table:

   ```sql
   CREATE TABLE blocks (
       block_number INT PRIMARY KEY,
       block_hash TEXT NOT NULL,
       timestamp TIMESTAMP,
       difficulty DECIMAL,
       miner TEXT
   );
   ```

2. **`transactions` Table**

   The `transactions` table stores information about transactions within a block. We will ensure it includes:

   * `tx_hash`: The hash of the transaction (primary key).
   * `block_number`: The block number this transaction belongs to (foreign key referencing `blocks`).
   * `sender_address`: The address of the sender.
   * `receiver_address`: The address of the receiver.
   * `amount`: The amount of Ether transferred in the transaction.
   * `timestamp`: The timestamp when the transaction was confirmed.

   The SQL code to create the `transactions` table:

   ```sql
   CREATE TABLE transactions (
       tx_hash TEXT PRIMARY KEY,
       block_number INT REFERENCES blocks(block_number),
       sender_address TEXT,
       receiver_address TEXT,
       amount DECIMAL,
       timestamp TIMESTAMP
   );
   ```

3. **Additional Fields for More Information** (Optional)

   Depending on the requirements, you might want to store more data. For example, you could store gas used, input data, or even the status of the transaction.

---

#### **Step 2: Inserting Data into PostgreSQL**

Once the tables are set up, we need to insert new blockchain data (blocks and transactions) into these tables. In the previous chapter, we already set up a process to fetch blocks from the Ethereum testnet. Now, let's focus on inserting the fetched blockchain data into PostgreSQL.

1. **Inserting Block Data**

   Here’s an example of how to insert a new block into the `blocks` table:

```javascript
const { number, hash, timestamp, difficulty, miner } = latestBlock;

await client.query(
  'INSERT INTO blocks (block_number, block_hash, timestamp, difficulty, miner) VALUES ($1, $2, TO_TIMESTAMP($3), $4, $5)',
  [number, hash, timestamp, difficulty, miner]
);
```

This query inserts a new block’s details into the `blocks` table.

2. **Inserting Transaction Data**

   Once we have the transactions from a block, we can insert them into the `transactions` table. Here’s how we do that:

```javascript
for (let txHash of latestBlock.transactions) {
  const transaction = await web3.eth.getTransaction(txHash);

  await client.query(
    'INSERT INTO transactions (tx_hash, block_number, sender_address, receiver_address, amount, timestamp) VALUES ($1, $2, $3, $4, $5, TO_TIMESTAMP($6))',
    [transaction.hash, number, transaction.from, transaction.to, web3.utils.fromWei(transaction.value, 'ether'), timestamp]
  );
  console.log(`Transaction ${transaction.hash} inserted into the database.`);
}
```

In this code:

* We iterate over each transaction in the block.
* We fetch detailed information about the transaction using `web3.eth.getTransaction()`.
* We insert the transaction data into the `transactions` table.

**Note**: We use `web3.utils.fromWei(transaction.value, 'ether')` to convert the transaction value from Wei (smallest unit of Ether) to Ether.

---

#### **Step 3: Fetching Data from PostgreSQL**

After storing the blockchain data, you may want to fetch it for displaying on the frontend. Here's an example of how to fetch the latest block and its associated transactions:

1. **Fetch the Latest Block**

   This SQL query fetches the latest block (based on block number):

```javascript
app.get('/latest-block', async (req, res) => {
  try {
    const result = await client.query('SELECT * FROM blocks ORDER BY block_number DESC LIMIT 1');
    const latestBlock = result.rows[0];
    res.render('latest-block', { block: latestBlock });
  } catch (err) {
    res.status(500).send('Error fetching latest block');
  }
});
```

2. **Fetch All Transactions in a Block**

   This SQL query fetches all transactions in a specific block:

```javascript
app.get('/block/:blockNumber', async (req, res) => {
  const blockNumber = req.params.blockNumber;
  try {
    const blockResult = await client.query('SELECT * FROM blocks WHERE block_number = $1', [blockNumber]);
    const transactionsResult = await client.query('SELECT * FROM transactions WHERE block_number = $1', [blockNumber]);

    if (blockResult.rows.length === 0) {
      return res.status(404).send('Block not found');
    }

    const block = blockResult.rows[0];
    const transactions = transactionsResult.rows;
    res.render('block-details', { block, transactions });
  } catch (err) {
    res.status(500).send('Error fetching block and transactions');
  }
});
```

In this route:

* We fetch the block details based on the block number.
* We fetch all transactions that belong to the block.
* We render the `block-details.ejs` view to display the block and its transactions.

---

#### **Step 4: Enhancing the Database Interaction**

As your blockchain explorer app grows, you may want to optimize your database queries. Here are a few things to consider:

1. **Indexing**: Create indexes on fields like `block_number` and `tx_hash` to speed up queries, especially when dealing with large amounts of data.

   Example:

   ```sql
   CREATE INDEX idx_block_number ON blocks(block_number);
   CREATE INDEX idx_tx_hash ON transactions(tx_hash);
   ```

2. **Pagination**: For routes that return large datasets (like displaying blocks or transactions), consider implementing pagination to avoid overwhelming the frontend and backend with too much data at once.

---

#### **Conclusion of Chapter 7**

In this chapter, we have:

* Reviewed and enhanced the database schema for storing blockchain data (blocks and transactions).
* Set up the process to **insert block and transaction data** into PostgreSQL.
* Added functionality to **fetch blockchain data** from PostgreSQL for displaying on the frontend.
* Explored **best practices** for optimizing database queries.

With this setup, you are now able to store and retrieve blockchain data dynamically, making it available for your frontend application.

---

Would you like to proceed to **Chapter 8** or need any adjustments to this chapter?

Let’s move on to **Chapter 8: Displaying Blockchain Data on the Frontend (HTML Pages)**.

---

### **Chapter 8: Displaying Blockchain Data on the Frontend (HTML Pages)**

---

#### **Displaying Block and Transaction Data**

In this chapter, we will display the blockchain data (such as blocks and transactions) fetched from the Ethereum testnet and stored in PostgreSQL. The data will be rendered dynamically in the frontend using EJS templates.

We will focus on:

* Displaying dynamic block data on HTML pages.
* Making block numbers and transaction hashes clickable.
* Setting up separate pages for detailed block and transaction views.

---

#### **Step 1: Setting Up Routes to Display Blockchain Data**

1. **Create a Route to Display the Latest Block**

   First, let’s set up a route that displays the latest block on the homepage (`/`).

   Update `app.js` to fetch the latest block data from PostgreSQL and render it using EJS:

```javascript
app.get('/', async (req, res) => {
  try {
    const result = await client.query('SELECT * FROM blocks ORDER BY block_number DESC LIMIT 1');
    const latestBlock = result.rows[0];
    res.render('index', { block: latestBlock });
  } catch (err) {
    res.status(500).send('Error fetching latest block');
  }
});
```

2. **Create a Route to Display a Specific Block and Its Transactions**

   When a user clicks on a block number, we will display the block details and its associated transactions on a separate page.

   Create a route that handles block-specific requests:

```javascript
app.get('/block/:blockNumber', async (req, res) => {
  const blockNumber = req.params.blockNumber;
  try {
    // Fetch the block details
    const blockResult = await client.query('SELECT * FROM blocks WHERE block_number = $1', [blockNumber]);

    // Fetch transactions related to the block
    const transactionsResult = await client.query('SELECT * FROM transactions WHERE block_number = $1', [blockNumber]);

    if (blockResult.rows.length === 0) {
      return res.status(404).send('Block not found');
    }

    const block = blockResult.rows[0];
    const transactions = transactionsResult.rows;

    res.render('block-details', { block, transactions });
  } catch (err) {
    res.status(500).send('Error fetching block and transactions');
  }
});
```

---

#### **Step 2: Creating the EJS Templates**

Now let’s create the corresponding EJS views to display the block data.

1. **Create `index.ejs` to Display the Latest Block**

   In the `views` folder, update `index.ejs` to display the latest block data.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Blockchain Explorer</title>
</head>
<body>
  <h1>Welcome to the Blockchain Explorer</h1>

  <% if (block) { %>
    <h2>Latest Block</h2>
    <p><strong>Block Number:</strong> <a href="/block/<%= block.block_number %>"><%= block.block_number %></a></p>
    <p><strong>Block Hash:</strong> <%= block.block_hash %></p>
    <p><strong>Miner:</strong> <%= block.miner %></p>
    <p><strong>Timestamp:</strong> <%= block.timestamp %></p>
  <% } else { %>
    <p>No block data available.</p>
  <% } %>

  <p>Don't have an account? <a href="/login">Login here</a></p>
</body>
</html>
```

**Explanation**:

* If the `block` data is available, it will display the latest block details.
* The block number is clickable, linking to a detailed view of that specific block.

2. **Create `block-details.ejs` to Display Block Details and Transactions**

   Now, create `block-details.ejs` in the `views` folder to show the block details and its associated transactions.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Block <%= block.block_number %> Details</title>
</head>
<body>
  <h1>Block <%= block.block_number %> Details</h1>
  
  <p><strong>Block Hash:</strong> <%= block.block_hash %></p>
  <p><strong>Miner:</strong> <%= block.miner %></p>
  <p><strong>Difficulty:</strong> <%= block.difficulty %></p>
  <p><strong>Timestamp:</strong> <%= block.timestamp %></p>

  <h2>Transactions</h2>
  <% if (transactions.length > 0) { %>
    <ul>
      <% transactions.forEach(function(transaction) { %>
        <li>
          <strong>Transaction Hash:</strong> 
          <a href="/transaction/<%= transaction.tx_hash %>"><%= transaction.tx_hash %></a><br>
          <strong>Sender:</strong> <%= transaction.sender_address %><br>
          <strong>Receiver:</strong> <%= transaction.receiver_address %><br>
          <strong>Amount:</strong> <%= transaction.amount %> ETH
        </li>
      <% }); %>
    </ul>
  <% } else { %>
    <p>No transactions found for this block.</p>
  <% } %>

  <p><a href="/">Back to Latest Block</a></p>
</body>
</html>
```

**Explanation**:

* This page displays detailed information about a specific block, such as the block hash, miner, difficulty, and timestamp.
* It also displays a list of transactions associated with the block. Each transaction is clickable and links to a separate transaction detail page.

3. **Create `transaction-details.ejs` for Transaction Details (Optional)**

   You can also create a page that displays the details of a specific transaction. Here’s an example template:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Transaction <%= transaction.tx_hash %> Details</title>
</head>
<body>
  <h1>Transaction Details</h1>
  
  <p><strong>Transaction Hash:</strong> <%= transaction.tx_hash %></p>
  <p><strong>Block Number:</strong> <%= transaction.block_number %></p>
  <p><strong>Sender Address:</strong> <%= transaction.sender_address %></p>
  <p><strong>Receiver Address:</strong> <%= transaction.receiver_address %></p>
  <p><strong>Amount:</strong> <%= transaction.amount %> ETH</p>
  <p><strong>Timestamp:</strong> <%= transaction.timestamp %></p>

  <p><a href="/block/<%= transaction.block_number %>">Back to Block</a></p>
</body>
</html>
```

This template will display the details of a specific transaction.

---

#### **Step 3: Creating Navigation Between Pages**

Now that you have templates for the block and transaction details, users can navigate between them easily. The `block-details.ejs` template has a link to return to the latest block page, and the `transaction-details.ejs` template has a link to return to the block page.

To create a more dynamic navigation experience, you can:

* Add pagination for blocks and transactions if you’re dealing with large datasets.
* Use AJAX or JavaScript for smoother navigation without full-page reloads (optional, depending on your project needs).

---

#### **Conclusion of Chapter 8**

In this chapter, we have:

* Created routes and templates to display blockchain data dynamically on the frontend.
* Rendered **block data** and **transaction data** using **EJS**.
* Set up clickable links to view detailed block and transaction information on separate pages.

With this setup, your blockchain explorer is now capable of showing real-time blockchain data to users and allowing them to explore detailed information about blocks and transactions.

---

Would you like to proceed to **Chapter 9**, or do you need further explanations or adjustments for this chapter?

Let's move on to **Chapter 9: Building the Frontend UI (HTML, CSS, and JS)**.

---

### **Chapter 9: Building the Frontend UI (HTML, CSS, and JS)**

---

#### **Creating a Simple, Responsive UI**

In this chapter, we will focus on creating a user-friendly and responsive interface for the blockchain explorer. This UI will allow users to navigate through different blockchain data, such as blocks and transactions. We will use **HTML** for structure, **CSS** for styling, and **JavaScript** for interactivity.

---

#### **Step 1: Structuring the Basic HTML Layout**

We will start by creating the main structure for the website. The goal is to have a clean, easy-to-navigate interface that displays the latest blockchain data, block details, and transaction details.

1. **Create the Base Layout** (`layout.ejs`)

   First, create a base layout file `layout.ejs` in the `views` folder. This will include the common header and footer, which can be reused across different pages:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title><%= title %></title>
  <link rel="stylesheet" href="/styles/style.css">
</head>
<body>
  <header>
    <h1>Blockchain Explorer</h1>
    <nav>
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/login">Login</a></li>
        <li><a href="/register">Register</a></li>
      </ul>
    </nav>
  </header>

  <div class="content">
    <%- body %> <!-- This will insert the dynamic content from other pages -->
  </div>

  <footer>
    <p>&copy; 2026 Blockchain Explorer</p>
  </footer>

  <script src="/scripts/script.js"></script>
</body>
</html>
```

In the above code:

* The `<%- body %>` tag will insert the content of specific pages (like `index.ejs`, `block-details.ejs`) into the layout.
* The navigation menu has links for the home page, login, and register pages.
* The header and footer are common elements across all pages.

---

#### **Step 2: Styling the Application with CSS**

We will add simple, clean styles using CSS. You can create a `style.css` file in the `public/styles` folder to define the appearance of the site.

1. **Create `style.css`** in the `public/styles` folder:

```css
/* Reset some default styles */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Set up basic layout */
body {
  font-family: Arial, sans-serif;
  background-color: #f4f4f9;
  color: #333;
  margin: 0;
  padding: 20px;
}

header {
  background-color: #007bff;
  color: white;
  padding: 10px 0;
  text-align: center;
}

header h1 {
  font-size: 24px;
}

nav ul {
  list-style: none;
  padding: 0;
  margin-top: 10px;
}

nav ul li {
  display: inline;
  margin: 0 15px;
}

nav ul li a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

nav ul li a:hover {
  text-decoration: underline;
}

.content {
  margin-top: 20px;
}

footer {
  text-align: center;
  padding: 10px;
  background-color: #007bff;
  color: white;
  margin-top: 20px;
}

/* Add responsive styles */
@media screen and (max-width: 600px) {
  header h1 {
    font-size: 20px;
  }

  nav ul {
    display: block;
    margin-top: 15px;
  }

  nav ul li {
    display: block;
    margin: 5px 0;
  }
}
```

**Explanation**:

* This CSS file includes a basic layout with a **header**, **navigation bar**, and **footer**.
* The **media query** at the end ensures the UI is responsive, adjusting the layout for smaller screen sizes (like mobile devices).

---

#### **Step 3: Adding Interactivity with JavaScript**

Next, we'll add basic interactivity using JavaScript. This could include features like handling form submissions, showing loading indicators, or updating content dynamically.

1. **Create `script.js`** in the `public/scripts` folder:

```javascript
// Example: Handling login form submission (Optional)
document.querySelector('form').addEventListener('submit', function(event) {
  const email = document.querySelector('input[name="email"]').value;
  const password = document.querySelector('input[name="password"]').value;

  // Simple form validation
  if (!email || !password) {
    alert('Please enter both email and password');
    event.preventDefault(); // Prevent form submission
  }
});

// Example: Add a dynamic loading indicator when fetching blockchain data
function showLoadingIndicator() {
  const loadingElement = document.createElement('div');
  loadingElement.innerHTML = 'Loading blockchain data...';
  document.body.appendChild(loadingElement);
}

// Call this function before fetching data
// Example: showLoadingIndicator();
```

**Explanation**:

* The JavaScript file provides basic interactivity such as form validation on the login page.
* The `showLoadingIndicator()` function dynamically adds a loading message to the page, which you can use before fetching blockchain data.

---

#### **Step 4: Integrating the UI with the Backend**

To display blockchain data in the frontend, we need to integrate the HTML, CSS, and JavaScript with the backend data (blockchain data from PostgreSQL).

1. **Update the Routes to Render Data**

   In `app.js`, update the routes to use the `layout.ejs` template and pass dynamic data:

```javascript
// Render homepage (latest block data)
app.get('/', async (req, res) => {
  try {
    const result = await client.query('SELECT * FROM blocks ORDER BY block_number DESC LIMIT 1');
    const latestBlock = result.rows[0];
    res.render('index', { title: 'Home - Blockchain Explorer', block: latestBlock });
  } catch (err) {
    res.status(500).send('Error fetching latest block');
  }
});
```

In this route:

* The `render()` method takes the layout and inserts the specific page content (e.g., `index.ejs`).
* We pass `title` and `block` as dynamic data to the view.

---

#### **Conclusion of Chapter 9**

In this chapter, we have:

* Created a responsive UI with **HTML**, **CSS**, and **JavaScript**.
* Set up a clean layout using **EJS** for templating.
* Styled the website with a basic but clean design and made it responsive for mobile users.
* Added basic interactivity using JavaScript for dynamic elements like form validation and loading indicators.

This sets the foundation for a polished and user-friendly interface for the Blockchain Explorer.

---

Would you like to proceed to **Chapter 10** or need further adjustments to this chapter?

Let's proceed to **Chapter 10: Testing and Debugging the Project**.

---

### **Chapter 10: Testing and Debugging the Project**

---

#### **Testing the Ethereum Blockchain Fetching Functionality**

In this chapter, we will focus on testing the blockchain data fetching functionality and debugging common issues. This ensures that the application correctly fetches new blocks and transactions from the Ethereum testnet, stores them in PostgreSQL, and displays them in the frontend.

---

#### **Step 1: Testing if the Application Successfully Fetches New Blocks and Transactions**

To verify that the blockchain data fetching and storage are working correctly, we can test the following:

1. **Check if New Blocks Are Being Fetched Every 3 Seconds**:

   Since we have set up the `setInterval()` function to fetch new blocks every 3 seconds, let's manually verify that new blocks are being fetched. Run the application by executing:

   ```bash
   node app.js
   ```

   Then, check the console for any logs indicating the new block's number, hash, difficulty, and miner.

   Additionally, you can check the PostgreSQL database to verify that new blocks are inserted:

   ```sql
   SELECT * FROM blocks ORDER BY block_number DESC LIMIT 5;
   ```

   This will show the latest 5 blocks inserted into the `blocks` table.

2. **Check if Transactions Are Being Stored Correctly**:

   We can check if transactions are being stored for each block by running the following query:

   ```sql
   SELECT * FROM transactions ORDER BY tx_hash DESC LIMIT 5;
   ```

   This will show the latest 5 transactions stored in the `transactions` table.

3. **Test the Frontend**:

   * Visit the homepage (`http://localhost:3000`) to verify if the latest block data is being rendered correctly.
   * Click on the block number to verify if the detailed block and transaction pages load correctly.

---

#### **Step 2: Debugging the Application**

If the application is not working as expected, use the following strategies to debug the issues.

1. **Use `console.log` Statements**:

   Add `console.log()` statements in key parts of your code to log data and trace issues. For example, log the data fetched from Web3.js:

   ```javascript
   web3.eth.getBlock(latestBlockNumber)
     .then((block) => {
       console.log('Fetched block:', block);
       // Insert into database...
     })
     .catch((err) => {
       console.error('Error fetching block:', err);
     });
   ```

   This will help you identify if Web3.js is correctly fetching block data.

2. **Check Database Connections**:

   Ensure that your PostgreSQL connection is established correctly. Add this code to check for successful connections:

   ```javascript
   client.connect()
     .then(() => console.log('Connected to PostgreSQL'))
     .catch((err) => console.error('Connection error', err.stack));
   ```

   If the connection fails, check if PostgreSQL is running and verify your credentials.

3. **Check for Route Errors**:

   If routes are not rendering properly, ensure that the routes are set up correctly in `app.js`. For example:

   ```javascript
   app.get('/block/:blockNumber', async (req, res) => {
     const blockNumber = req.params.blockNumber;
     // Fetch block and transactions...
   });
   ```

   Check the URL in the browser and verify if the correct route is being matched.

4. **Check for Missing or Incorrect Data**:

   Sometimes, data may be missing or incorrect. Add checks and validations in the code to ensure that the data being passed is valid:

   ```javascript
   if (!blockNumber || !blockHash) {
     console.log('Error: Missing block data');
     return;
   }
   ```

   This ensures that the block data is not empty or invalid before inserting it into the database.

5. **Testing with Postman**:

   You can use tools like **Postman** or **cURL** to test the API routes (if you have any API endpoints). For example, test the `/latest-block` route by sending a GET request:

   ```bash
   curl http://localhost:3000/latest-block
   ```

   This will help you verify if the backend is returning the correct blockchain data.

---

#### **Step 3: Handling Edge Cases**

Ensure that the application gracefully handles edge cases, such as:

* **Database Errors**: If the database connection fails or the query does not run, the application should display an appropriate error message.
* **Missing Data**: If no new blocks or transactions are found, the app should handle it by showing a message like "No new data available."
* **Invalid User Input**: For user authentication, ensure that invalid login attempts are correctly handled by showing error messages like "Invalid credentials."

For example:

```javascript
app.post('/login', (req, res) => {
  const { email, password } = req.body;
  
  // Validate email and password
  if (!email || !password) {
    return res.status(400).send('Please enter both email and password');
  }
  
  // Proceed with authentication...
});
```

---

#### **Step 4: Unit Testing (Optional)**

Unit testing is an optional but valuable step for ensuring that individual components of your app work as expected. You can use testing frameworks like **Jest** or **Mocha** to test the different parts of your application.

Example test using **Jest** to test the database connection:

1. Install Jest:

   ```bash
   npm install --save-dev jest
   ```

2. Add a test file `db.test.js`:

```javascript
const { Client } = require('pg');
const client = new Client({
  user: 'your_username',
  host: 'localhost',
  database: 'blockchain_explorer',
  password: 'your_password',
  port: 5432,
});

test('should connect to PostgreSQL', async () => {
  await client.connect();
  const res = await client.query('SELECT NOW()');
  expect(res.rows[0].now).toBeDefined();
  await client.end();
});
```

3. Run the test:

   ```bash
   npx jest
   ```

---

#### **Conclusion of Chapter 10**

In this chapter, we:

* **Tested** the blockchain data fetching functionality to ensure blocks and transactions are inserted correctly into the PostgreSQL database.
* **Debugged** common issues using `console.log` statements, database checks, and proper error handling.
* **Handled edge cases** for missing data, database errors, and user input validation.
* **Optionally** introduced unit testing to ensure individual components of the app work as expected.

---

Would you like to proceed to **Chapter 11** or need any further clarifications or adjustments to this chapter?

Let's proceed to **Chapter 11: PostgreSQL User Management and Permissions**.

---

### **Chapter 11: PostgreSQL User Management and Permissions**

---

In this chapter, we will cover how to manage PostgreSQL users, grant permissions, and handle database access securely. We will also provide the necessary SQL scripts for creating users, assigning permissions, and managing database access.

---

#### **Step 1: Creating a New User in PostgreSQL**

1. **Creating a New User**

   You can create a new user in PostgreSQL using the `CREATE USER` SQL command. This user will be granted specific privileges to access the blockchain database.

   Example SQL to create a new user:

   ```sql
   CREATE USER blockchain_user WITH PASSWORD 'securepassword';
   ```

   This command will create a new user named `blockchain_user` with the password `securepassword`.

2. **Granting Database Access to the User**

   After creating the user, you need to grant that user access to the `blockchain_explorer` database. Use the `GRANT` command to assign permissions to the user:

   ```sql
   GRANT CONNECT ON DATABASE blockchain_explorer TO blockchain_user;
   ```

   This grants the user permission to connect to the `blockchain_explorer` database.

---

#### **Step 2: Granting Permissions to the New User**

In addition to granting connection access, you will need to grant specific permissions for performing actions such as reading and writing data. These permissions can be granted for individual tables or for the entire database.

1. **Granting Read and Write Access to Tables**

   To allow the `blockchain_user` to read from and insert data into the `blocks` and `transactions` tables, you can run the following SQL commands:

   ```sql
   GRANT SELECT, INSERT ON TABLE blocks TO blockchain_user;
   GRANT SELECT, INSERT ON TABLE transactions TO blockchain_user;
   ```

   This grants the user permission to **select** (read) and **insert** (write) data into the `blocks` and `transactions` tables.

2. **Granting All Permissions (Optional)**

   If you want to grant the user full permissions (including the ability to delete, update, etc.), you can use the following command:

   ```sql
   GRANT ALL PRIVILEGES ON DATABASE blockchain_explorer TO blockchain_user;
   ```

   This will allow the `blockchain_user` to perform any action on the `blockchain_explorer` database. However, for security reasons, it's generally better to assign specific permissions rather than granting all privileges.

---

#### **Step 3: Revoking Permissions**

If you ever need to revoke a user's permissions, you can use the `REVOKE` command. For example, if you want to revoke the `SELECT` permission on the `blocks` table:

```sql
REVOKE SELECT ON TABLE blocks FROM blockchain_user;
```

This will remove the `SELECT` (read) permission from the `blocks` table for the `blockchain_user`.

---

#### **Step 4: Assigning Roles for Secure Database Access**

PostgreSQL allows you to group users into roles. A role is essentially a set of privileges that can be granted to multiple users. You can create roles for different user types, such as `admin`, `reader`, or `writer`, and assign appropriate permissions.

1. **Creating a Role**

   To create a new role, use the `CREATE ROLE` command:

   ```sql
   CREATE ROLE admin_role;
   ```

2. **Assigning Permissions to the Role**

   After creating the role, assign specific permissions to that role. For example, to give the `admin_role` permission to read and write to the `blocks` table:

   ```sql
   GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE blocks TO admin_role;
   ```

3. **Assigning Roles to Users**

   Once the role is created, you can assign it to users. For example, to assign the `admin_role` to the `blockchain_user`:

   ```sql
   GRANT admin_role TO blockchain_user;
   ```

   This grants the `blockchain_user` all the privileges associated with the `admin_role`.

---

#### **Step 5: Database Table Creation and Deletion Scripts**

Now that we have covered user management and permissions, let's review the SQL scripts for creating and deleting the tables required for this project (block and transaction tables).

1. **Table Creation Scripts**

   Here are the SQL scripts for creating the `blocks` and `transactions` tables:

   ```sql
   CREATE TABLE blocks (
       block_number INT PRIMARY KEY,
       block_hash TEXT NOT NULL,
       timestamp TIMESTAMP,
       difficulty DECIMAL,
       miner TEXT
   );

   CREATE TABLE transactions (
       tx_hash TEXT PRIMARY KEY,
       block_number INT REFERENCES blocks(block_number),
       sender_address TEXT,
       receiver_address TEXT,
       amount DECIMAL,
       timestamp TIMESTAMP
   );
   ```

   These tables store data about blockchain blocks and transactions.

2. **Deleting Data for Testing Purposes**

   During testing, you may need to delete data from the tables. Use the following SQL queries to delete all data from the `blocks` and `transactions` tables:

   ```sql
   DELETE FROM transactions;
   DELETE FROM blocks;
   ```

   Alternatively, if you want to drop (delete) the entire tables, you can use the `DROP TABLE` command:

   ```sql
   DROP TABLE transactions;
   DROP TABLE blocks;
   ```

   This will completely remove the tables from the database.

---

#### **Conclusion of Chapter 11**

In this chapter, we have:

* Learned how to **create new PostgreSQL users** and **assign permissions** to those users for secure database access.
* Created **roles** to manage user permissions more efficiently.
* Provided **SQL scripts for creating and deleting tables**, which store blockchain data (blocks and transactions).

User management and permissions are crucial for securing your database and ensuring that users only have access to the data they need. By following the principles in this chapter, you can securely manage access to your PostgreSQL database.

---

Would you like to proceed to **Chapter 12** or need any further clarifications or adjustments for this chapter?

Let's move on to **Chapter 12: Final Project Walkthrough**.

---

### **Chapter 12: Final Project Walkthrough**

---

#### **Putting Everything Together**

In this final chapter, we’ll integrate everything we’ve learned so far to create a fully functioning blockchain explorer. By the end of this chapter, we will have a complete application that can:

* Fetch Ethereum blockchain data.
* Store the data in a PostgreSQL database.
* Display blocks and transactions on the frontend using EJS templating.
* Handle user authentication and session management.
* Provide a responsive UI using HTML, CSS, and JavaScript.

We will also review the overall structure of the project and ensure that all components are working seamlessly together.

---

#### **Step 1: Review the Project Structure**

Here’s a quick overview of how our project should be organized:

```
express-blockchain-explorer/
│
├── app.js              # Main entry point of the Express.js app
├── controllers/        # Controller files to manage logic
│   └── blockchain.js   # Blockchain-related routes and logic
├── models/             # Models for database interactions (e.g., db.js)
│   └── db.js           # PostgreSQL configuration and queries
├── public/             # Static files (CSS, JS, images)
│   ├── styles/         # CSS files for styling
│   └── scripts/        # JavaScript files for functionality
├── views/              # EJS views for rendering HTML pages
│   ├── index.ejs       # Home page template
│   ├── block-details.ejs # Block details page template
│   └── transaction-details.ejs # Transaction details page template
└── package.json        # Project metadata and dependencies
```

---

#### **Step 2: Combine the Frontend and Backend**

We have already set up:

* **Frontend**: HTML, CSS, JavaScript, and EJS templates for rendering dynamic data.
* **Backend**: Express.js to serve data from PostgreSQL and Web3.js to fetch Ethereum blockchain data.
* **Database**: PostgreSQL to store blocks and transactions.

Now, let's integrate everything so that data flows smoothly between the frontend, backend, and the database.

1. **Fetching Blockchain Data (Backend)**:

   Ensure that the application is continuously fetching new blocks every 3 seconds and storing them in PostgreSQL (as set up in Chapter 6).

   Here’s how the backend logic should look in `app.js`:

```javascript
const { Client } = require('pg');
const Web3 = require('web3');
const web3 = new Web3('http://127.0.0.1:8545'); // Ethereum local testnet URL
const client = new Client({
  user: 'your_username',
  host: 'localhost',
  database: 'blockchain_explorer',
  password: 'your_password',
  port: 5432,
});

client.connect();

async function fetchAndStoreBlock() {
  try {
    const latestBlockNumber = await web3.eth.getBlockNumber();
    const latestBlock = await web3.eth.getBlock(latestBlockNumber);

    const { number, hash, timestamp, difficulty, miner } = latestBlock;

    // Insert block data into PostgreSQL
    await client.query(
      'INSERT INTO blocks (block_number, block_hash, timestamp, difficulty, miner) VALUES ($1, $2, TO_TIMESTAMP($3), $4, $5)',
      [number, hash, timestamp, difficulty, miner]
    );

    // Insert transaction data
    for (let txHash of latestBlock.transactions) {
      const transaction = await web3.eth.getTransaction(txHash);
      await client.query(
        'INSERT INTO transactions (tx_hash, block_number, sender_address, receiver_address, amount, timestamp) VALUES ($1, $2, $3, $4, $5, TO_TIMESTAMP($6))',
        [transaction.hash, number, transaction.from, transaction.to, web3.utils.fromWei(transaction.value, 'ether'), timestamp]
      );
    }
    console.log(`Block ${number} and transactions inserted into the database.`);
  } catch (err) {
    console.error('Error fetching and storing block:', err);
  }
}

setInterval(fetchAndStoreBlock, 3000); // Fetch new blocks every 3 seconds
```

This ensures that new blocks and transactions are fetched from the local Ethereum testnet and inserted into the PostgreSQL database.

2. **Displaying Blockchain Data (Frontend)**:

   Use the EJS templates to render the blockchain data dynamically.

   * In the `index.ejs` file, display the latest block fetched from the database.
   * In the `block-details.ejs` file, display detailed block and transaction data when users click on a block number.
   * In the `transaction-details.ejs` file, display the details of individual transactions.

Example route to display the latest block data:

```javascript
app.get('/', async (req, res) => {
  try {
    const result = await client.query('SELECT * FROM blocks ORDER BY block_number DESC LIMIT 1');
    const latestBlock = result.rows[0];
    res.render('index', { title: 'Home - Blockchain Explorer', block: latestBlock });
  } catch (err) {
    res.status(500).send('Error fetching latest block');
  }
});
```

---

#### **Step 3: Handling User Authentication**

Ensure that user authentication is working as expected:

* **Login**: Users can log in with their email and password (using session-based authentication).
* **Dashboard**: Only logged-in users can access the dashboard and view blockchain data.

For example, in the login route (`/login`), ensure that user credentials are verified and sessions are established correctly:

```javascript
app.post('/login', (req, res) => {
  const { email, password } = req.body;
  
  const user = users.find(u => u.email === email);
  if (!user) {
    return res.status(401).send('Invalid credentials');
  }

  bcrypt.compare(password, user.password, (err, result) => {
    if (err || !result) {
      return res.status(401).send('Invalid credentials');
    }

    req.session.user = { email: user.email };
    res.redirect('/dashboard');
  });
});
```

---

#### **Step 4: Testing the Complete Application**

Before deploying the project, it's essential to test the entire application:

1. **Test the Blockchain Fetching**:

   * Ensure that new blocks are fetched every 3 seconds and stored in PostgreSQL.
   * Verify that blocks and transactions appear in the database.

2. **Test User Authentication**:

   * Ensure that users can log in, log out, and access the dashboard.

3. **Test the Frontend**:

   * Ensure that the latest block data is displayed on the homepage.
   * Ensure that transaction and block details are shown on the respective pages.

4. **Test the API Routes**:

   * If you have any API routes (e.g., to fetch blocks or transactions), test them using tools like **Postman**.

---

#### **Step 5: Final Review**

1. **Check the Database**: Ensure that all blocks and transactions are being inserted correctly.
2. **Review Routes**: Ensure that all routes (home, block details, transaction details, login, etc.) are working as expected.
3. **Check Responsiveness**: Test the UI on different devices (e.g., mobile, tablet, desktop) to ensure the design is responsive.

---

#### **Conclusion of Chapter 12**

In this final chapter, we:

* Integrated all components of the blockchain explorer (backend, database, frontend, authentication).
* Tested the application to ensure everything works as expected.
* Built a fully functional blockchain explorer that fetches Ethereum blockchain data, stores it in PostgreSQL, and displays it on a user-friendly frontend.

---

This concludes the tutorial. With this, you have built a full-fledged **Ethereum Blockchain Explorer** using **Express.js**, **PostgreSQL**, and **Web3.js**!

Would you like to proceed to the **Bonus Chapter** on deployment, or do you need further assistance with the project?

Let's move on to the **Bonus Chapter: Deploying the Project**.

---

### **Bonus Chapter: Deploying the Project (Optional)**

In this bonus chapter, we will cover how to deploy your **Express.js Blockchain Explorer** application to the cloud, making it accessible from anywhere. We will use **Heroku** as the deployment platform, but you could also use alternatives like **DigitalOcean** or **AWS**.

---

#### **Step 1: Preparing the Project for Deployment**

Before deploying the project, ensure the following:

1. **Environment Variables**:
   Use environment variables to store sensitive information like database credentials and API keys instead of hardcoding them into your application. This will help keep your application secure.

   1. **Create a `.env` file** in the root of your project to store environment variables:

   ```
   DB_USER=your_username
   DB_HOST=localhost
   DB_NAME=blockchain_explorer
   DB_PASSWORD=your_password
   DB_PORT=5432
   ```

   2. **Install `dotenv`** package to load the environment variables:

   ```bash
   npm install dotenv
   ```

   3. **Update `app.js`** to load environment variables:

   ```javascript
   require('dotenv').config();

   const { Client } = require('pg');
   const client = new Client({
     user: process.env.DB_USER,
     host: process.env.DB_HOST,
     database: process.env.DB_NAME,
     password: process.env.DB_PASSWORD,
     port: process.env.DB_PORT,
   });

   client.connect()
     .then(() => console.log('Connected to PostgreSQL'))
     .catch((err) => console.error('Connection error', err.stack));
   ```

   This way, your sensitive information is not hardcoded into the code.

---

#### **Step 2: Setting Up the PostgreSQL Database on Heroku**

1. **Create a Heroku Account**:
   If you don’t have one already, sign up for a free Heroku account at [heroku.com](https://www.heroku.com/).

2. **Install the Heroku CLI**:
   You need the Heroku CLI to interact with your Heroku account from the command line. You can install it from [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli).

3. **Create a Heroku App**:
   In the project directory, log in to your Heroku account and create a new app:

   ```bash
   heroku login  # Log in to your Heroku account
   heroku create blockchain-explorer  # Replace with a unique app name
   ```

4. **Add PostgreSQL Add-On**:
   Heroku provides a free PostgreSQL add-on, which we can use for our database.

   ```bash
   heroku addons:create heroku-postgresql:hobby-dev
   ```

   This will provision a PostgreSQL database for your app.

5. **Get Database Credentials**:
   After adding the PostgreSQL add-on, you can retrieve the connection URL for your database:

   ```bash
   heroku config:get DATABASE_URL
   ```

   Use this URL to connect your app to the Heroku PostgreSQL database. The connection string will look like this:

   ```
   postgres://username:password@host:port/database
   ```

6. **Update `.env` for Heroku**:
   Use the Heroku-provided database URL to update your `.env` file (if required):

   ```
   DATABASE_URL=postgres://username:password@host:port/database
   ```

---

#### **Step 3: Deploying to Heroku**

1. **Initialize Git**:
   If you haven't already, initialize a Git repository in your project directory:

   ```bash
   git init
   ```

2. **Create a `Procfile`**:
   In the root directory, create a file named `Procfile` (no extension). This file tells Heroku how to run your app. The content should be:

   ```
   web: node app.js
   ```

3. **Commit the Changes**:
   Commit your changes to Git:

   ```bash
   git add .
   git commit -m "Initial commit"
   ```

4. **Deploy the App**:
   Push the code to Heroku:

   ```bash
   heroku git:remote -a blockchain-explorer  # Replace with your app name
   git push heroku master
   ```

   This will push your code to Heroku and deploy your app.

---

#### **Step 4: Verify the Deployment**

Once the deployment is successful, you can open your app in the browser:

```bash
heroku open
```

This will open your deployed Express.js Blockchain Explorer in your default browser.

---

#### **Step 5: Configure the Environment for Production**

When deploying to production, it's important to ensure that your application runs smoothly in a production environment. Here are some tips for configuring your app:

1. **Set the Port Dynamically**:
   Heroku assigns a port dynamically to your app, so you need to update your `app.js` to listen on the port provided by Heroku:

   ```javascript
   const port = process.env.PORT || 3000;
   app.listen(port, () => {
     console.log(`Server running on port ${port}`);
   });
   ```

2. **Log and Monitor the Application**:
   You can monitor logs and errors in Heroku by using the following command:

   ```bash
   heroku logs --tail
   ```

   This will show you live logs of your application, which is useful for debugging.

---

#### **Step 6: Database Migrations (Optional)**

If you make changes to the database schema after deployment (e.g., adding new tables or altering columns), you need to run database migrations.

For PostgreSQL, you can do this by connecting to the Heroku database using the `psql` CLI:

```bash
heroku pg:psql
```

This will open a PostgreSQL prompt where you can run migration scripts or manually alter the database schema.

---

#### **Conclusion of the Bonus Chapter**

In this chapter, we:

* Prepared the project for deployment by using **environment variables**.
* Deployed the application to **Heroku** and set up a **PostgreSQL database**.
* Configured the app for **production** and tested the deployment.
* Learned how to monitor and manage the application on **Heroku**.

Now, your **Blockchain Explorer** is live on the web, accessible from anywhere!

---

This concludes the **Bonus Chapter** and the full tutorial! Would you like help with any specific part of the deployment, or is there anything else you would like to explore?

