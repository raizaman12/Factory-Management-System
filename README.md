# Factory Management System (Mini ERP)

A comprehensive Manufacturing Management System built with MERN stack (MongoDB, Express.js, React.js, Node.js) designed to digitize manual factory processes for a medium-scale garments manufacturing company.

## Features

### 🔐 Authentication & Authorization
- JWT-based authentication
- Role-based access control (Admin, Store Manager, Production Manager, Quality Inspector, Accounts Officer)
- Secure password hashing with bcrypt

### 📦 Inventory Management
- Add raw materials (fabric, thread, zippers, buttons, etc.)
- Track quantities and units
- Issue materials to production
- Real-time inventory updates

### 🏭 Production Management
- Create production orders
- Track cutting and stitching progress
- Update production status
- Monitor deadlines

### ✅ Quality Inspection
- Perform quality checks on production orders
- Mark items as Pass/Fail
- Add defect notes
- Only passed items can be added to warehouse

### 📦 Warehouse Management
- Add finished goods (only QC-passed items)
- Track warehouse stock
- Link items to production orders and quality checks

### 💰 Sales & Dispatch
- Create sales orders
- Check warehouse stock availability
- Update dispatch status
- Automatic stock reduction on dispatch

### 🧾 Invoicing
- Generate invoices from sales orders
- Track payment status (Pending, Partially Paid, Paid, Overdue)
- Calculate taxes and discounts
- Manage due dates

## Tech Stack

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing

### Frontend
- React.js 18
- React Router DOM
- Axios for API calls
- Context API for state management
- Vite for build tooling

## Project Structure

```
FactorySystem/
├── backend/
│   ├── controllers/      # Route controllers
│   ├── models/          # MongoDB schemas
│   ├── routes/          # API routes
│   ├── middleware/      # Auth & authorization middleware
│   ├── scripts/         # Seed data script
│   ├── server.js        # Express server
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/  # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── services/    # API services
│   │   ├── context/     # Context providers
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   └── package.json
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in backend directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/factory_system
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
```

4. Start MongoDB service (if running locally):
```bash
# Windows
net start MongoDB

# macOS/Linux
sudo systemctl start mongod
# or
mongod
```

5. Seed the database with initial data:
```bash
npm run seed
```

6. Start the backend server:
```bash
# Development mode
npm run dev

# Production mode
npm start
```

The backend server will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in frontend directory (optional):
```env
VITE_API_URL=http://localhost:5000/api
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Default User Accounts

After running the seed script, you can login with these accounts:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@factory.com | admin123 |
| Store Manager | store@factory.com | store123 |
| Production Manager | production@factory.com | prod123 |
| Quality Inspector | quality@factory.com | quality123 |
| Accounts Officer | accounts@factory.com | accounts123 |

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (Protected)

### Inventory
- `GET /api/inventory` - Get all inventory items
- `POST /api/inventory` - Add new inventory item (Store Manager, Admin)
- `POST /api/inventory/issue` - Issue material to production
- `PUT /api/inventory/:id` - Update inventory item
- `DELETE /api/inventory/:id` - Delete inventory item

### Production
- `GET /api/production` - Get all production orders
- `POST /api/production` - Create production order (Production Manager, Admin)
- `PUT /api/production/:id/status` - Update order status
- `PUT /api/production/:id/cutting` - Update cutting status
- `PUT /api/production/:id/stitching` - Update stitching status

### Quality
- `GET /api/quality` - Get all quality checks
- `POST /api/quality` - Create quality check (Quality Inspector, Admin)

### Warehouse
- `GET /api/warehouse` - Get all warehouse items
- `POST /api/warehouse` - Add warehouse item (Store Manager, Admin)
- `POST /api/warehouse/add-from-quality` - Add from quality check
- `PUT /api/warehouse/:id` - Update warehouse item
- `DELETE /api/warehouse/:id` - Delete warehouse item

### Sales
- `GET /api/sales` - Get all sales orders
- `POST /api/sales` - Create sales order (Accounts Officer, Admin)
- `PUT /api/sales/:id/dispatch` - Update dispatch status

### Invoice
- `GET /api/invoice` - Get all invoices
- `POST /api/invoice/generate/:salesOrderId` - Generate invoice
- `PUT /api/invoice/:id/payment` - Update payment status

## Workflow

### Typical Manufacturing Workflow:

1. **Inventory Management**: Store Manager adds raw materials to inventory
2. **Production Planning**: Production Manager creates production orders
3. **Material Issue**: Store Manager issues materials from inventory to production
4. **Production Tracking**: Production Manager updates cutting and stitching progress
5. **Quality Inspection**: Quality Inspector performs quality checks (only passed items proceed)
6. **Warehouse Entry**: Store Manager adds QC-passed items to warehouse
7. **Sales Order**: Accounts Officer creates sales orders from warehouse stock
8. **Dispatch**: Store Manager dispatches the order (auto-reduces warehouse stock)
9. **Invoicing**: Accounts Officer generates invoice from sales order
10. **Payment Tracking**: Accounts Officer updates payment status

## Database Collections

- **Users** - User accounts with roles
- **Inventory** - Raw materials stock
- **ProductionOrders** - Production orders
- **ProductionStatus** - Cutting and stitching progress
- **QualityChecks** - Quality inspection records
- **Warehouse** - Finished goods stock
- **SalesOrders** - Customer orders
- **Invoices** - Invoice records

## Development Notes

- All API routes are protected with JWT authentication
- Role-based access control is implemented at route level
- Frontend automatically handles token expiration and redirects to login
- Warehouse only accepts items that have passed quality check
- Stock is automatically reduced when materials are issued or orders are dispatched

## Contributing

This is a complete production-ready system. All features are fully functional and connected to MongoDB.

## License

This project is created for educational and commercial use.

## Support

For issues or questions, please refer to the codebase documentation or contact the development team.