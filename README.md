# Inventory Search Project

A simple and responsive inventory search application built using React on the frontend and Node.js with Express on the backend.

The application allows users to search inventory products by name, filter by category, and filter using minimum and maximum price values.

---

# Features

- Search products by product name
- Filter products by category
- Filter products by minimum price
- Filter products by maximum price
- Use multiple filters together
- Show all products when no filters are selected
- Display a "No results found" message if no matching products exist
- Validate invalid price ranges
- Fully responsive for desktop, tablet, and mobile devices

---

# Technologies Used

## Frontend
- HTML
- CSS
- JavaScript

## Backend
- Node.js
- Express.js
- CORS

---

# Folder Structure

```text
inventory-search-project-folder
│
├── backend
│   ├── server.js
│   ├── package.json
    data/
    -- inventory.json
│
├── frontend
│   ├── index.html
│   ├── style.css
│   ├── script.js
│
└── README.md
Backend Setup
Open terminal
Go to the backend folder
cd backend
Install required packages
npm install
Run the backend server
node server.js

The backend server will run at:

http://localhost:5000
Frontend Setup
Open a new terminal
Go to the frontend folder
cd frontend
Open the index.html file in the browser

If you are using React separately, run:

npm start

The frontend will call the backend API at:

http://localhost:5000/search
API Endpoint
GET /search

Returns filtered inventory products.

Example Request
http://localhost:5000/search?search=laptop
Query Parameters
Parameter	Description
search	Product name to search
category	Product category
minPrice	Minimum product price
maxPrice	Maximum product price
Example Using All Filters
http://localhost:5000/search?search=phone&category=Electronics&minPrice=1000&maxPrice=50000
Sample Response
[
  {
    "name": "Laptop",
    "category": "Electronics",
    "price": 50000,
    "supplier": "Dell"
  }
]
Example Inventory Data
[
  {
    "name": "Laptop",
    "category": "Electronics",
    "price": 50000,
    "supplier": "Dell"
  },
  {
    "name": "Phone",
    "category": "Electronics",
    "price": 20000,
    "supplier": "Samsung"
  },
  {
    "name": "Chair",
    "category": "Furniture",
    "price": 3000,
    "supplier": "Ikea"
  }
]
Validation Rules
If minimum price is greater than maximum price, an error message is shown.
Search is case-insensitive.
Empty filters return all products.
Responsive Design

The application is responsive for:

Desktop devices
Tablet devices
Mobile devices

On small screens, the table automatically changes into stacked cards for better readability.

Future Improvements
Add pagination
Add sorting by price or name
Add product image support
Add authentication
Connect with a real database like MongoDB or MySQL
Author

Mounika

