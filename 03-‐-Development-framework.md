# Development framework using S E N N 
## SQL Server

MySQL Server is an open-source relational database management system (RDBMS) that is one of the most popular and widely used database platforms in the world. It is known for its reliability, performance, and ease of use, making it a preferred choice for many applications and websites. Here's a brief introduction to MySQL Server

### Getting Started
Starting a SQL Server in Microsoft Azure typically involves deploying a SQL Server instance in a virtual machine (VM) or using a managed database service like Azure SQL Database. Here are the basic steps to get started with SQL Server in Azure:

Sign in to Azure:

If you don't have an Azure account, you need to create one. Visit the Microsoft Azure portal (https://portal.azure.com/) and sign in.
Create a Virtual Machine (VM) for SQL Server (for self-managed SQL Server):

In the Azure portal, click "Create a resource" and search for "SQL Server."
Select the "SQL Server on Virtual Machines" option and follow the steps to create a VM.
During the VM creation process, choose the SQL Server edition you want to install (e.g., SQL Server 2019), specify authentication settings, and configure network settings.
***

## E Express.js <img src="https://github.com/I2eNamE/PinTheBin/assets/66838025/95e622a3-4050-4ee3-8952-b6e1c2f9e69b" height="30">

Express.js, commonly referred to as Express, is a popular and minimalist web application framework for Node.js. It simplifies the process of building robust and scalable web applications by providing a set of features and tools that streamline the creation of routes, handling of requests and responses, and management of middleware.

### Getting Started
1. Create a new directory for your project and navigate to it in your terminal.
2. Initialize a new Node.js project: `npm init -y`
3. Install Express.js `npm install express`
4. Create an index.js file in your project directory and add the following code:
```js
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.get('/', (req, res) => {
  res.send('Hello, Express!');
});

app.listen(port, () => {
  console.log(`Server is running on port ${port}`);
});
```

5. Now it completes and run with command `node index.js`

***

## N Next.js <img src="https://github.com/I2eNamE/PinTheBin/assets/66838025/f13a0edb-9522-4609-8c50-14347b9a2522" height="30">
Next.js is a popular React framework that is designed to make it easier to build server-rendered React applications. It provides a set of tools and conventions that simplify the development of complex, performance-optimized web applications by combining the best of server-side rendering (SSR) and client-side rendering (CSR) approaches.
### Getting Started
1. Create a new directory for your project and navigate to it in your terminal.
2. Initialize a new Node.js project: `npm init -y`
3. Create a next.js project: `npm install next react react-dom`
4. Run command `npm run dev` to see the first page in [http://localhost:3000](http://localhost:3000)

***

## N Node.js <img src="https://github.com/I2eNamE/PinTheBin/assets/66838025/4bb8a1d0-fbc4-48a4-8b11-7ebdf1358c97" height="30">

Node.js is an open-source, cross-platform runtime environment that allows you to execute JavaScript code on the server side. It is built on the V8 JavaScript engine developed by Google, and it enables developers to build scalable and efficient network applications. Node.js has gained widespread popularity for its asynchronous, event-driven architecture, making it particularly well-suited for building real-time and data-intensive applications.

### How to install 
Click [Here](https://nodejs.org/en/download) and choose an option corresponding to your platform
