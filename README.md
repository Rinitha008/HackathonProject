// backend/server.js
const express = require('express');
const cors = require('cors');

const app = express();
const PORT = 5000;

app.use(cors());
app.use(express.json());

// Mock Database State
let inventory = [
  { id: '1', name: 'Eco-Friendly Packaging Boxes', SKU: 'PKG-001', category: 'Packaging', quantity: 1200, minRequired: 500, warehouse: 'Warehouse A', status: 'In Stock', price: 1.50 },
  { id: '2', name: 'Premium Arabica Coffee Beans', SKU: 'BEA-102', category: 'Raw Materials', quantity: 80, minRequired: 200, warehouse: 'Warehouse B', status: 'Low Stock', price: 18.00 },
  { id: '3', name: 'Industrial Grade Conveyor Belt', SKU: 'MCH-908', category: 'Equipment', quantity: 4, minRequired: 5, warehouse: 'Warehouse A', status: 'Low Stock', price: 1200.00 },
  { id: '4', name: 'Stainless Steel Mixing Bowls', SKU: 'KIT-044', category: 'Kitchenware', quantity: 0, minRequired: 20, warehouse: 'Warehouse C', status: 'Out of Stock', price: 45.00 },
  { id: '5', name: 'Organic Honey (1L)', SKU: 'HON-202', category: 'Ingredients', quantity: 450, minRequired: 100, warehouse: 'Warehouse B', status: 'In Stock', price: 12.50 }
];

let warehouses = [
  { id: 'W1', name: 'Warehouse A', location: 'Chicago, IL', capacity: '78%' },
  { id: 'W2', name: 'Warehouse B', location: 'Austin, TX', capacity: '92%' },
  { id: 'W3', name: 'Warehouse C', location: 'San Diego, CA', capacity: '45%' }
];

// --- API Routes ---

// 1. Get Dashboard Analytics & Overview Metrics
app.get('/api/analytics', (req, res) => {
  const totalItems = inventory.reduce((acc, item) => acc + item.quantity, 0);
  const totalValue = inventory.reduce((acc, item) => acc + (item.quantity * item.price), 0);
  const lowStockItems = inventory.filter(item => item.quantity <= item.minRequired && item.quantity > 0).length;
  const outOfStockItems = inventory.filter(item => item.quantity === 0).length;

  // Simple automated smart procurement recommendations
  const automatedReorders = inventory
    .filter(item => item.quantity <= item.minRequired)
    .map(item => ({
      sku: item.SKU,
      name: item.name,
      suggestedOrder: item.minRequired * 2 - item.quantity,
      priority: item.quantity === 0 ? 'CRITICAL' : 'MEDIUM'
    }));

  res.json({
    metrics: {
      totalItems,
      totalValue: parseFloat(totalValue.toFixed(2)),
      lowStockItems,
      outOfStockItems
    },
    automatedReorders
  });
});

// 2. Get Full Inventory
app.get('/api/inventory', (req, res) => {
  res.json(inventory);
});

// 3. Update Stock (Simulate internal movement / Sales / Receiving)
app.patch('/api/inventory/:id', (req, res) => {
  const { id } = req.params;
  const { quantity } = req.body;

  const itemIndex = inventory.findIndex(item => item.id === id);
  if (itemIndex > -1) {
    inventory[itemIndex].quantity = Number(quantity);
    
    // Recalculate status dynamically
    if (inventory[itemIndex].quantity === 0) {
      inventory[itemIndex].status = 'Out of Stock';
    } else if (inventory[itemIndex].quantity <= inventory[itemIndex].minRequired) {
      inventory[itemIndex].status = 'Low Stock';
    } else {
      inventory[itemIndex].status = 'In Stock';
    }

    return res.json({ success: true, item: inventory[itemIndex] });
  }

  res.status(404).json({ error: 'Item not found' });
});

// 4. Get Multi-Location Warehouse Statuses
app.get('/api/warehouses', (req, res) => {
  res.json(warehouses);
});

app.listen(PORT, () => {
  console.log(`ERP Backend Engine running securely on http://localhost:${PORT}`);
});
