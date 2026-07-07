// frontend/src/App.jsx
import React, { useState, useEffect } from 'react';
import { Package, AlertTriangle, Home, RefreshCw, Layers, TrendingUp, DollarSign } from 'lucide-react';

export default function App() {
  const [inventory, setInventory] = useState([]);
  const [analytics, setAnalytics] = useState({ metrics: {}, automatedReorders: [] });
  const [warehouses, setWarehouses] = useState([]);
  const [loading, setLoading] = useState(true);

  const fetchData = async () => {
    try {
      const [invRes, analyticRes, whRes] = await Promise.all([
        fetch('http://localhost:5000/api/inventory'),
        fetch('http://localhost:5000/api/analytics'),
        fetch('http://localhost:5000/api/warehouses')
      ]);
      const invData = await invRes.json();
      const analyticData = await analyticRes.json();
      const whData = await whRes.json();
      setInventory(invData);
      setAnalytics(analyticData);
      setWarehouses(whData);
      setLoading(false);
    } catch (error) {
      console.error("Error syncing with ERP database server:", error);
    }
  };

  useEffect(() => {
    fetchData();
  }, []);

  const adjustStock = async (id, currentQty, delta) => {
    const newQty = Math.max(0, currentQty + delta);
    try {
      const response = await fetch(`http://localhost:5000/api/inventory/${id}`, {
        method: 'PATCH',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ quantity: newQty })
      });
      if (response.ok) {
        fetchData(); // Refresh system analytics dynamically
      }
    } catch (error) {
      console.error("Failed to post stock adjustments:", error);
    }
  };

  if (loading) {
    return (
      <div className="min-h-screen bg-slate-900 text-white flex items-center justify-center font-sans">
        <div className="flex flex-col items-center gap-4">
          <RefreshCw className="animate-spin text-blue-500 w-12 h-12" />
          <p className="text-slate-400 tracking-wider">INITIALIZING UNIFIED ERP SYSTEM...</p>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 font-sans selection:bg-blue-600 selection:text-white">
      {/* Top Navigation Control Bar */}
      <header className="border-b border-slate-800 bg-slate-900/50 backdrop-blur sticky top-0 z-50 px-6 py-4 flex justify-between items-center">
        <div className="flex items-center gap-3">
          <div className="bg-blue-600 p-2 rounded-lg text-white shadow-lg shadow-blue-500/20">
            <Layers className="w-6 h-6" />
          </div>
          <div>
            <h1 className="font-bold text-lg tracking-tight">ApexERP</h1>
            <p className="text-xs text-slate-400">Operations, Inventory & Procurement Engine</p>
          </div>
        </div>
        <button 
          onClick={fetchData} 
          className="flex items-center gap-2 bg-slate-800 hover:bg-slate-750 transition text-slate-200 px-4 py-2 rounded-lg text-sm font-medium border border-slate-700"
        >
          <RefreshCw className="w-4 h-4" /> Force System Sync
        </button>
      </header>
      <main className="p-6 max-w-7xl mx-auto space-y-6"> 
        {/* Real-time Metric Overview Blocks */}
        <section className="grid grid-cols-1 md:grid-cols-4 gap-4">
          <div className="bg-slate-900 p-5 rounded-xl border border-slate-800 flex items-center justify-between">
            <div>
              <p className="text-xs font-semibold tracking-wider uppercase text-slate-400">Total Units Handled</p>
              <p className="text-2xl font-bold mt-1 text-slate-100">{analytics.metrics.totalItems}</p>
            </div>
            <Package className="text-blue-500 w-8 h-8 opacity-80" />
          </div>
          <div className="bg-slate-900 p-5 rounded-xl border border-slate-800 flex items-center justify-between">
            <div>
              <p className="text-xs font-semibold tracking-wider uppercase text-slate-400">Net Valuation</p>
              <p className="text-2xl font-bold mt-1 text-emerald-400">${analytics.metrics.totalValue?.toLocaleString()}</p>
            </div>
            <DollarSign className="text-emerald-500 w-8 h-8 opacity-80" />
          </div>
          <div className="bg-slate-900 p-5 rounded-xl border border-slate-800 flex items-center justify-between">
            <div>
              <p className="text-xs font-semibold tracking-wider uppercase text-slate-400">Low Stock SKU Alerts</p>
              <p className="text-2xl font-bold mt-1 text-amber-400">{analytics.metrics.lowStockItems}</p>
            </div>
            <AlertTriangle className="text-amber-500 w-8 h-8 opacity-80" />
          </div>
          <div className="bg-slate-900 p-5 rounded-xl border border-slate-800 flex items-center justify-between">
            <div>
              <p className="text-xs font-semibold tracking-wider uppercase text-slate-400">Critical Stockouts</p>
              <p className="text-2xl font-bold mt-1 text-rose-500">{analytics.metrics.outOfStockItems}</p>
            </div>
            <AlertTriangle className="text-rose-500 w-8 h-8 opacity-80" />
          </div>
        </section>
        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          {/* Main Inventory Log Ledger Table */}
          <section className="lg:col-span-2 bg-slate-900 rounded-xl border border-slate-800 overflow-hidden">
            <div className="p-5 border-b border-slate-800 flex justify-between items-center">
              <h2 className="font-semibold text-base flex items-center gap-2">
                <Package className="w-5 h-5 text-blue-500" /> Master Stock Registry
              </h2>
              <span className="text-xs px-2.5 py-1 rounded-full bg-slate-800 text-slate-400 border border-slate-700">
                Live Monitoring
              </span>
            </div>
            <div className="overflow-x-auto">
              <table className="w-full text-left text-sm">
                <thead className="bg-slate-950 text-slate-400 text-xs tracking-wider uppercase border-b border-slate-800">
                  <tr>
                    <th className="p-4">Product Details</th>
                    <th className="p-4">Warehouse</th>
                    <th className="p-4 text-center">Quantities Available</th>
                    <th className="p-4 text-center">Status</th>
                    <th className="p-4 text-right">Actions</th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-slate-800">
                  {inventory.map((item) => (
                    <tr key={item.id} className="hover:bg-slate-850/40 transition">
                      <td className="p-4">
                        <div className="font-medium text-slate-200">{item.name}</div>
                        <div className="text-xs text-slate-500 mt-0.5">SKU: <span className="font-mono text-slate-400">{item.SKU}</span> | {item.category}</div>
                      </td>
                      <td className="p-4 text-slate-300 text-xs">
                        <span className="inline-flex items-center gap-1">
                          <Home className="w-3 h-3 text-slate-500" /> {item.warehouse}
                        </span>
                      </td>
                      <td className="p-4 text-center font-semibold font-mono text-slate-100">
                        {item.quantity} <span className="text-xs text-slate-500 font-normal">/ {item.minRequired} min</span>
                      </td>
                      <td className="p-4 text-center">
                        <span className={`inline-block px-2 py-1 text-xs font-semibold rounded-md tracking-wide ${
                          item.status === 'In Stock' ? 'bg-emerald-500/10 text-emerald-400 border border-emerald-500/20' :
                          item.status === 'Low Stock' ? 'bg-amber-500/10 text-amber-400 border border-amber-500/20' :
                          'bg-rose-500/10 text-rose-400 border border-rose-500/20'
                        }`}>
                          {item.status}
                        </span>
                      </td>
                      <td className="p-4 text-right">
                        <div className="inline-flex gap-1.5 bg-slate-950 p-1 rounded-md border border-slate-800">
                          <button 
                            onClick={() => adjustStock(item.id, item.quantity, -10)} 
                            className="px-2 py-0.5 hover:bg-slate-800 text-slate-400 hover:text-slate-200 text-xs font-mono rounded"
                          >
                            -10
                          </button>
                          <button 
                            onClick={() => adjustStock(item.id, item.quantity, 10)} 
                            className="px-2 py-0.5 hover:bg-slate-800 text-blue-400 hover:text-blue-300 text-xs font-mono rounded"
                          >
                            +10
                          </button>
                        </div>
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </section>
          {/* Sidebar Operations Control Room */}
          <div className="space-y-6">
            {/* Intelligent Procurement Engine Suggestions Box */}
            <section className="bg-slate-900 p-5 rounded-xl border border-slate-800 space-y-4">
              <h2 className="font-semibold text-base text-slate-100 flex items-center gap-2">
                <TrendingUp className="w-5 h-5 text-purple-400" /> Predictive Procurement
              </h2>
              <p className="text-xs text-slate-400 leading-relaxed">
                Automated predictive tracking recommends restock levels based on minimum requirement parameters.
              </p>
              <div className="space-y-2 max-h-64 overflow-y-auto">
                {analytics.automatedReorders.length === 0 ? (
                  <p className="text-xs text-emerald-400 bg-emerald-950/20 border border-emerald-900 p-3 rounded-lg">
                    ✓ All inventory assets securely clear baseline limits.
                  </p>
                ) : (
                  analytics.automatedReorders.map((order, index) => (
                    <div key={index} className="p-3 bg-slate-950 rounded-lg border border-slate-800 flex justify-between items-center text-xs">
                      <div>
                        <div className="font-medium text-slate-300">{order.name}</div>
                        <div className="text-slate-500 text-[11px] font-mono mt-0.5">Rec. Order: +{order.suggestedOrder} units</div>
                      </div>
                      <span className={`px-2 py-0.5 rounded text-[10px] font-bold tracking-wide ${
                        order.priority === 'CRITICAL' ? 'bg-rose-500/20 text-rose-400 border border-rose-500/30' : 'bg-amber-500/20 text-amber-400 border border-amber-500/30'
                      }`}>
                        {order.priority}
                      </span>
                    </div>
                  ))
                )}
              </div>
            </section>
            {/* Infrastructure Operations Metrics Box */}
            <section className="bg-slate-900 p-5 rounded-xl border border-slate-800 space-y-4">
              <h2 className="font-semibold text-base text-slate-100 flex items-center gap-2">
                <Home className="w-5 h-5 text-blue-400" /> Multi-Branch Footprint
              </h2>
              <div className="space-y-3">
                {warehouses.map((wh) => (
                  <div key={wh.id} className="space-y-1.5">
                    <div className="flex justify-between text-xs font-medium">
                      <span className="text-slate-300">{wh.name} <span className="text-slate-500 font-normal">({wh.location})</span></span>
                      <span className="text-slate-400">{wh.capacity} Capacity</span>
                    </div>
                    <div className="w-full bg-slate-950 h-2 rounded-full overflow-hidden border border-slate-800">
                      <div 
                        className={`h-full rounded-full transition-all duration-500 ${
                          parseInt(wh.capacity) > 90 ? 'bg-rose-500' : parseInt(wh.capacity) > 70 ? 'bg-amber-500' : 'bg-blue-500'
                        }`}
                        style={{ width: wh.capacity }}
                      ></div>
                    </div>
                  </div>
                ))}
              </div>
            </section>
          </div>
        </div>
      </main>
    </div>
  );
}
