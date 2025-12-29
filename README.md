# BTC
MONNY
import React, { useState, useEffect, useRef } from 'react';
import { Activity, TrendingUp, TrendingDown, Database, Wifi, AlertCircle, BarChart3, Users, Shield, UserPlus, X, CreditCard, CheckCircle } from 'lucide-react';

const DeribitTradeMonitor = () => {
  const [currentUser, setCurrentUser] = useState(null);
  const [username, setUsername] = useState('');
  const [adminCode, setAdminCode] = useState('');
  const [users, setUsers] = useState([]);
  const [showUserPanel, setShowUserPanel] = useState(false);
  const [showPaymentModal, setShowPaymentModal] = useState(false);
  const [newUserEmail, setNewUserEmail] = useState('');
  const [loginError, setLoginError] = useState('');
  const [showAdminCode, setShowAdminCode] = useState(false);
  const [selectedCurrency, setSelectedCurrency] = useState('USD');
  const [paymentForm, setPaymentForm] = useState({
    cardNumber: '',
    expiry: '',
    cvv: '',
    name: ''
  });
  const [logs, setLogs] = useState([]);
  const [trades, setTrades] = useState([]);
  const [priceData, setPriceData] = useState({ btc: [], eth: [] });
  const [stats, setStats] = useState({
    btcChannels: 0,
    ethChannels: 0,
    totalTrades: 0,
    connected: false
  });
  const [isRunning, setIsRunning] = useState(false);
  const logsEndRef = useRef(null);
  const tradesEndRef = useRef(null);

  const addLog = (message, type = 'info') => {
    const timestamp = new Date().toLocaleTimeString();
    setLogs(prev => [...prev.slice(-50), { timestamp, message, type }]);
  };

  const generateMockTrade = (currency) => {
    const strikes = currency === 'BTC' ? [90000, 95000, 100000, 105000, 110000] : [3000, 3200, 3500, 3800, 4000];
    const dates = ['03JAN25', '10JAN25', '27JAN25', '28FEB25', '27MAR25'];
    const types = ['C', 'P'];
    
    const strike = strikes[Math.floor(Math.random() * strikes.length)];
    const date = dates[Math.floor(Math.random() * dates.length)];
    const type = types[Math.floor(Math.random() * types.length)];
    const direction = Math.random() > 0.5 ? 'buy' : 'sell';
    
    const instrument = `${currency}-${date}-${strike}-${type}`;
    const basePrice = currency === 'BTC' ? 0.02 : 0.015;
    const price = (basePrice + Math.random() * 0.05).toFixed(4);
    const amount = (Math.random() * 5 + 0.1).toFixed(2);
    const iv = (20 + Math.random() * 80).toFixed(2);
    const indexPrice = currency === 'BTC' ? (98000 + Math.random() * 4000).toFixed(2) : (3400 + Math.random() * 400).toFixed(2);
    
    return {
      id: Date.now() + Math.random(),
      instrument,
      direction,
      price,
      amount,
      iv,
      indexPrice,
      currency,
      timestamp: new Date().toLocaleTimeString(),
      isBlock: Math.random() > 0.95
    };
  };

  useEffect(() => {
    if (!isRunning) return;

    // Initialize price data
    const initBtcPrice = 98000 + Math.random() * 4000;
    const initEthPrice = 3400 + Math.random() * 400;
    const initialBtc = Array.from({ length: 50 }, (_, i) => ({
      time: Date.now() - (50 - i) * 2000,
      price: initBtcPrice + (Math.random() - 0.5) * 500
    }));
    const initialEth = Array.from({ length: 50 }, (_, i) => ({
      time: Date.now() - (50 - i) * 2000,
      price: initEthPrice + (Math.random() - 0.5) * 50
    }));
    setPriceData({ btc: initialBtc, eth: initialEth });

    // Update prices periodically
    const priceInterval = setInterval(() => {
      setPriceData(prev => {
        const lastBtc = prev.btc[prev.btc.length - 1]?.price || initBtcPrice;
        const lastEth = prev.eth[prev.eth.length - 1]?.price || initEthPrice;
        
        return {
          btc: [...prev.btc.slice(-49), {
            time: Date.now(),
            price: lastBtc + (Math.random() - 0.5) * 200
          }],
          eth: [...prev.eth.slice(-49), {
            time: Date.now(),
            price: lastEth + (Math.random() - 0.5) * 20
          }]
        };
      });
    }, 2000);

    // Initialization sequence
    const initSequence = async () => {
      addLog('Connecting to Deribit WS…', 'info');
      await new Promise(r => setTimeout(r, 800));
      
      addLog('Authenticated.', 'success');
      await new Promise(r => setTimeout(r, 400));
      
      addLog('Fetching instrument list…', 'info');
      await new Promise(r => setTimeout(r, 600));
      
      const btcCount = 450 + Math.floor(Math.random() * 100);
      const ethCount = 380 + Math.floor(Math.random() * 100);
      
      addLog(`BTC instruments: ${btcCount}`, 'info');
      addLog(`ETH instruments: ${ethCount}`, 'info');
      addLog(`Total channels: ${btcCount + ethCount} (BTC: ${btcCount}, ETH: ${ethCount})`, 'info');
      
      setStats(prev => ({ ...prev, btcChannels: btcCount, ethChannels: ethCount, connected: true }));
      
      await new Promise(r => setTimeout(r, 400));
      addLog(`Subscribing to channels 1–400 of ${btcCount + ethCount}…`, 'info');
      await new Promise(r => setTimeout(r, 500));
      addLog('Subscribed to 400 channels in this chunk.', 'success');
      
      await new Promise(r => setTimeout(r, 300));
      addLog(`Subscribing to channels 401–${btcCount + ethCount} of ${btcCount + ethCount}…`, 'info');
      await new Promise(r => setTimeout(r, 500));
      addLog(`Subscribed to ${btcCount + ethCount - 400} channels in this chunk.`, 'success');
      
      await new Promise(r => setTimeout(r, 200));
      addLog('Listening for raw option trades…', 'success');
    };

    initSequence();

    // Generate random trades
    const tradeInterval = setInterval(() => {
      if (Math.random() > 0.3) {
        const currency = Math.random() > 0.5 ? 'BTC' : 'ETH';
        const trade = generateMockTrade(currency);
        
        setTrades(prev => [trade, ...prev.slice(0, 19)]);
        setStats(prev => ({ ...prev, totalTrades: prev.totalTrades + 1 }));
        
        addLog(
          `${trade.instrument} | ${trade.direction} | price ${trade.price} | amount ${trade.amount}${trade.isBlock ? ' [BLOCK]' : ''}`,
          trade.direction === 'buy' ? 'buy' : 'sell'
        );
      }
    }, 1500 + Math.random() * 2000);

    return () => {
      clearInterval(tradeInterval);
      clearInterval(priceInterval);
    };
  }, [isRunning]);

  useEffect(() => {
    logsEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [logs]);

  useEffect(() => {
    tradesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [trades]);

  const drawChart = (canvasRef, data, color) => {
    if (!canvasRef.current || data.length === 0) return;
    
    const canvas = canvasRef.current;
    const ctx = canvas.getContext('2d');
    const width = canvas.width;
    const height = canvas.height;
    
    ctx.clearRect(0, 0, width, height);
    
    const prices = data.map(d => d.price);
    const minPrice = Math.min(...prices);
    const maxPrice = Math.max(...prices);
    const priceRange = maxPrice - minPrice || 1;
    
    // Draw gradient background
    const gradient = ctx.createLinearGradient(0, 0, 0, height);
    gradient.addColorStop(0, `${color}40`);
    gradient.addColorStop(1, `${color}05`);
    
    ctx.beginPath();
    ctx.moveTo(0, height);
    
    data.forEach((point, i) => {
      const x = (i / (data.length - 1)) * width;
      const y = height - ((point.price - minPrice) / priceRange) * height;
      
      if (i === 0) {
        ctx.lineTo(x, y);
      } else {
        ctx.lineTo(x, y);
      }
    });
    
    ctx.lineTo(width, height);
    ctx.closePath();
    ctx.fillStyle = gradient;
    ctx.fill();
    
    // Draw line
    ctx.beginPath();
    data.forEach((point, i) => {
      const x = (i / (data.length - 1)) * width;
      const y = height - ((point.price - minPrice) / priceRange) * height;
      
      if (i === 0) {
        ctx.moveTo(x, y);
      } else {
        ctx.lineTo(x, y);
      }
    });
    
    ctx.strokeStyle = color;
    ctx.lineWidth = 2;
    ctx.stroke();
  };

  const btcCanvasRef = useRef(null);
  const ethCanvasRef = useRef(null);

  useEffect(() => {
    drawChart(btcCanvasRef, priceData.btc, '#f7931a');
  }, [priceData.btc]);

  useEffect(() => {
    drawChart(ethCanvasRef, priceData.eth, '#627eea');
  }, [priceData.eth]);

  const handleLogin = () => {
    if (!username.trim()) {
      setLoginError('Username is required');
      return;
    }
    
    setLoginError('');
    const ADMIN_CODE = '676845';
    
    const existingUser = users.find(u => u.username.toLowerCase() === username.toLowerCase());
    
    if (existingUser) {
      // User exists - just log them in
      if (!existingUser.hasPaid && !existingUser.isAdmin) {
        setCurrentUser(existingUser);
        setShowPaymentModal(true);
        return;
      }
      setCurrentUser(existingUser);
      addLog(`${existingUser.username} logged in${existingUser.isAdmin ? ' (Admin)' : ''}`, 'success');
      setUsername('');
      setAdminCode('');
    } else {
      // New user
      const isAdminRequest = adminCode.trim() !== '';
      
      if (isAdminRequest && adminCode !== ADMIN_CODE) {
        setLoginError('Invalid admin code');
        return;
      }
      
      const hasValidAdminCode = adminCode === ADMIN_CODE;
      
      const newUser = {
        id: users.length + 1,
        username: username.trim(),
        isAdmin: hasValidAdminCode,
        hasPaid: hasValidAdminCode, // Free membership with admin code
        joinedAt: new Date().toISOString()
      };
      
      if (!hasValidAdminCode) {
        // Show payment modal for non-admin users
        setCurrentUser(newUser);
        setUsers([...users, newUser]);
        setShowPaymentModal(true);
        setUsername('');
        setAdminCode('');
        return;
      }
      
      setUsers([...users, newUser]);
      setCurrentUser(newUser);
      addLog(`${newUser.username} joined as Admin with free membership`, 'success');
      setUsername('');
      setAdminCode('');
    }
  };

  const toggleAdmin = (userId) => {
    if (!currentUser?.isAdmin) return;
    
    setUsers(users.map(u => 
      u.id === userId ? { ...u, isAdmin: !u.isAdmin } : u
    ));
    
    const user = users.find(u => u.id === userId);
    addLog(`${currentUser.username} ${user.isAdmin ? 'removed admin from' : 'granted admin to'} ${user.username}`, 'info');
  };

  const promoteToAdmin = (userId, code) => {
    const ADMIN_CODE = '676845';
    
    if (code !== ADMIN_CODE) {
      return false;
    }
    
    setUsers(users.map(u => 
      u.id === userId ? { ...u, isAdmin: true } : u
    ));
    
    return true;
  };

  const inviteUser = () => {
    if (!currentUser?.isAdmin || !newUserEmail.trim()) return;
    
    const inviteCode = Math.random().toString(36).substring(2, 10).toUpperCase();
    addLog(`Invite sent to ${newUserEmail} (Code: ${inviteCode})`, 'success');
    setNewUserEmail('');
  };

  const removeUser = (userId) => {
    if (!currentUser?.isAdmin) return;
    
    const user = users.find(u => u.id === userId);
    if (user.id === currentUser.id) return; // Can't remove yourself
    
    setUsers(users.filter(u => u.id !== userId));
    addLog(`${currentUser.username} removed ${user.username}`, 'info');
  };

  const handlePayment = () => {
    if (!paymentForm.cardNumber || !paymentForm.expiry || !paymentForm.cvv || !paymentForm.name) {
      return;
    }
    
    // Update user payment status
    setUsers(users.map(u => 
      u.id === currentUser.id ? { ...u, hasPaid: true } : u
    ));
    
    setCurrentUser({ ...currentUser, hasPaid: true });
    addLog(`${currentUser.username} completed membership payment`, 'success');
    setShowPaymentModal(false);
    setPaymentForm({ cardNumber: '', expiry: '', cvv: '', name: '' });
  };

  const canAccessMonitor = currentUser?.hasPaid || currentUser?.isAdmin;

  // Payment Modal Component
  const PaymentModal = () => (
    <div className="fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center z-50 p-6">
      <div className="bg-slate-800 border border-slate-700 rounded-lg p-8 max-w-md w-full">
        <div className="flex items-center gap-3 mb-6">
          <CreditCard className="w-8 h-8 text-blue-400" />
          <h2 className="text-2xl font-bold">Membership Payment</h2>
        </div>
        
        <div className="mb-6 bg-blue-600/20 border border-blue-600 rounded-lg p-4">
          <div className="flex items-center justify-between mb-2">
            <span className="text-lg font-semibold">Monthly Membership</span>
            <span className="text-2xl font-bold text-blue-400">$19.99</span>
          </div>
          <p className="text-sm text-slate-400">
            Access to live trading data, analytics, and monitoring tools
          </p>
        </div>

        <div className="space-y-4 mb-6">
          <div>
            <label className="block text-sm text-slate-400 mb-2">Card Number</label>
            <input
              type="text"
              value={paymentForm.cardNumber}
              onChange={(e) => setPaymentForm({ ...paymentForm, cardNumber: e.target.value })}
              placeholder="1234 5678 9012 3456"
              maxLength="19"
              className="w-full bg-slate-900/60 border border-slate-600 rounded px-4 py-2 focus:outline-none focus:border-blue-400"
            />
          </div>
          
          <div className="grid grid-cols-2 gap-4">
            <div>
              <label className="block text-sm text-slate-400 mb-2">Expiry Date</label>
              <input
                type="text"
                value={paymentForm.expiry}
                onChange={(e) => setPaymentForm({ ...paymentForm, expiry: e.target.value })}
                placeholder="MM/YY"
                maxLength="5"
                className="w-full bg-slate-900/60 border border-slate-600 rounded px-4 py-2 focus:outline-none focus:border-blue-400"
              />
            </div>
            <div>
              <label className="block text-sm text-slate-400 mb-2">CVV</label>
              <input
                type="text"
                value={paymentForm.cvv}
                onChange={(e) => setPaymentForm({ ...paymentForm, cvv: e.target.value })}
                placeholder="123"
                maxLength="4"
                className="w-full bg-slate-900/60 border border-slate-600 rounded px-4 py-2 focus:outline-none focus:border-blue-400"
              />
            </div>
          </div>
          
          <div>
            <label className="block text-sm text-slate-400 mb-2">Cardholder Name</label>
            <input
              type="text"
              value={paymentForm.name}
              onChange={(e) => setPaymentForm({ ...paymentForm, name: e.target.value })}
              placeholder="John Doe"
              className="w-full bg-slate-900/60 border border-slate-600 rounded px-4 py-2 focus:outline-none focus:border-blue-400"
            />
          </div>
        </div>

        <button
          onClick={handlePayment}
          className="w-full bg-green-600 hover:bg-green-700 px-6 py-3 rounded-lg font-semibold transition-all mb-3"
        >
          Complete Payment
        </button>
        
        <div className="text-center">
          <button
            onClick={() => setShowAdminCode(!showAdminCode)}
            className="text-xs text-blue-400 hover:text-blue-300 underline mb-2"
          >
            {showAdminCode ? 'Hide admin code' : 'Have an admin code?'}
          </button>
          {showAdminCode && (
            <p className="text-sm text-slate-400 bg-slate-900/60 rounded p-3 font-mono">
              -.... --... -.... ---.. ....- .....
            </p>
          )}
        </div>
      </div>
    </div>
  );

  const canControlBot = currentUser?.isAdmin;

  if (!currentUser) {
    return (
      <div className="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white flex items-center justify-center p-6">
        <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-8 max-w-md w-full">
          <div className="flex items-center gap-3 mb-6">
            <Shield className="w-8 h-8 text-blue-400" />
            <h1 className="text-2xl font-bold">Deribit Monitor Login</h1>
          </div>
          <div className="space-y-4">
            <div>
              <label className="block text-sm text-slate-400 mb-2">Username</label>
              <input
                type="text"
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                onKeyPress={(e) => e.key === 'Enter' && handleLogin()}
                placeholder="Enter your username"
                className="w-full bg-slate-900/60 border border-slate-600 rounded px-4 py-2 focus:outline-none focus:border-blue-400"
              />
            </div>
            <div>
              <label className="block text-sm text-slate-400 mb-2">
                Admin Code <span className="text-slate-500">(optional)</span>
              </label>
              <input
                type="password"
                value={adminCode}
                onChange={(e) => setAdminCode(e.target.value)}
                onKeyPress={(e) => e.key === 'Enter' && handleLogin()}
                placeholder="Enter admin code to join as admin"
                className="w-full bg-slate-900/60 border border-slate-600 rounded px-4 py-2 focus:outline-none focus:border-blue-400"
              />
            </div>
            {loginError && (
              <div className="bg-red-600/20 border border-red-600 rounded px-4 py-2 text-sm text-red-400">
                {loginError}
              </div>
            )}
            <button
              onClick={handleLogin}
              className="w-full bg-blue-600 hover:bg-blue-700 px-6 py-3 rounded-lg font-semibold transition-all"
            >
              Login
            </button>
          </div>
        </div>
      </div>
    );
  }

  if (!canAccessMonitor) {
    return (
      <>
        {showPaymentModal && <PaymentModal />}
      </>
    );
  }

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white p-6">
      {showPaymentModal && <PaymentModal />}
      <div className="max-w-7xl mx-auto">
        <div className="mb-6">
          <div className="flex items-center justify-between mb-4">
            <div className="flex items-center gap-3">
              <Activity className="w-8 h-8 text-blue-400" />
              <h1 className="text-3xl font-bold">Deribit Options Trade Monitor</h1>
            </div>
            <button
              onClick={() => {
                setIsRunning(!isRunning);
                if (!isRunning) {
                  setLogs([]);
                  setTrades([]);
                  setStats({ btcChannels: 0, ethChannels: 0, totalTrades: 0, connected: false });
                }
              }}
              className={`px-6 py-2 rounded-lg font-semibold transition-all ${
                isRunning 
                  ? 'bg-red-600 hover:bg-red-700' 
                  : 'bg-green-600 hover:bg-green-700'
              }`}
            >
              {isRunning ? 'Stop' : 'Start'} Bot
            </button>
          </div>

          <div className="grid grid-cols-4 gap-4">
            <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
              <div className="flex items-center gap-2 mb-2">
                <Wifi className={`w-5 h-5 ${stats.connected ? 'text-green-400' : 'text-gray-400'}`} />
                <span className="text-sm text-slate-400">Connection</span>
              </div>
              <div className="text-2xl font-bold">{stats.connected ? 'Active' : 'Idle'}</div>
            </div>

            <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
              <div className="flex items-center gap-2 mb-2">
                <Database className="w-5 h-5 text-orange-400" />
                <span className="text-sm text-slate-400">BTC Channels</span>
              </div>
              <div className="text-2xl font-bold">{stats.btcChannels}</div>
            </div>

            <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
              <div className="flex items-center gap-2 mb-2">
                <Database className="w-5 h-5 text-purple-400" />
                <span className="text-sm text-slate-400">ETH Channels</span>
              </div>
              <div className="text-2xl font-bold">{stats.ethChannels}</div>
            </div>

            <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
              <div className="flex items-center gap-2 mb-2">
                <Activity className="w-5 h-5 text-blue-400" />
                <span className="text-sm text-slate-400">Total Trades</span>
              </div>
              <div className="text-2xl font-bold">{stats.totalTrades}</div>
            </div>
          </div>
        </div>

        <div className="grid grid-cols-2 gap-6 mb-6">
          <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
            <div className="flex items-center justify-between mb-3">
              <div className="flex items-center gap-2">
                <BarChart3 className="w-5 h-5 text-orange-400" />
                <h2 className="text-xl font-bold">BTC Price</h2>
              </div>
              {priceData.btc.length > 0 && (
                <div className="text-2xl font-bold text-orange-400">
                  ${priceData.btc[priceData.btc.length - 1].price.toFixed(2)}
                </div>
              )}
            </div>
            <canvas ref={btcCanvasRef} width={600} height={150} className="w-full" />
          </div>

          <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
            <div className="flex items-center justify-between mb-3">
              <div className="flex items-center gap-2">
                <BarChart3 className="w-5 h-5 text-purple-400" />
                <h2 className="text-xl font-bold">ETH Price</h2>
              </div>
              {priceData.eth.length > 0 && (
                <div className="text-2xl font-bold text-purple-400">
                  ${priceData.eth[priceData.eth.length - 1].price.toFixed(2)}
                </div>
              )}
            </div>
            <canvas ref={ethCanvasRef} width={600} height={150} className="w-full" />
          </div>
        </div>

        <div className="grid grid-cols-2 gap-6">
          <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
            <h2 className="text-xl font-bold mb-4 flex items-center gap-2">
              <AlertCircle className="w-5 h-5" />
              System Logs
            </h2>
            <div className="bg-black/40 rounded p-3 h-96 overflow-y-auto font-mono text-sm">
              {logs.map((log, idx) => (
                <div key={idx} className="mb-1">
                  <span className="text-slate-500">[{log.timestamp}]</span>{' '}
                  <span className={
                    log.type === 'success' ? 'text-green-400' :
                    log.type === 'error' ? 'text-red-400' :
                    log.type === 'buy' ? 'text-blue-400' :
                    log.type === 'sell' ? 'text-orange-400' :
                    'text-slate-300'
                  }>
                    {log.message}
                  </span>
                </div>
              ))}
              <div ref={logsEndRef} />
            </div>
          </div>

          <div className="bg-slate-800/50 backdrop-blur border border-slate-700 rounded-lg p-4">
            <h2 className="text-xl font-bold mb-4">Recent Trades</h2>
            <div className="space-y-2 h-96 overflow-y-auto">
              {trades.map(trade => (
                <div key={trade.id} className="bg-slate-900/60 border border-slate-700 rounded p-3">
                  <div className="flex items-center justify-between mb-2">
                    <span className="font-mono text-sm font-semibold">{trade.instrument}</span>
                    <span className="text-xs text-slate-400">{trade.timestamp}</span>
                  </div>
                  <div className="grid grid-cols-2 gap-2 text-sm">
                    <div className="flex items-center gap-1">
                      {trade.direction === 'buy' ? (
                        <TrendingUp className="w-4 h-4 text-green-400" />
                      ) : (
                        <TrendingDown className="w-4 h-4 text-red-400" />
                      )}
                      <span className={trade.direction === 'buy' ? 'text-green-400' : 'text-red-400'}>
                        {trade.direction.toUpperCase()}
                      </span>
                    </div>
                    <div>Price: <span className="text-yellow-400">{trade.price}</span></div>
                    <div>Amount: {trade.amount}</div>
                    <div>IV: {trade.iv}%</div>
                  </div>
                  {trade.isBlock && (
                    <div className="mt-2 text-xs bg-purple-600/20 text-purple-300 px-2 py-1 rounded inline-block">
                      BLOCK TRADE
                    </div>
                  )}
                </div>
              ))}
              <div ref={tradesEndRef} />
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default DeribitTradeMonitor;
