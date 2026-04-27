<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title> CRYPTO097 </title>
  <script src="https://telegram.org/js/telegram-web-app.js"></script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: -apple-system, sans-serif; }
    body { background: #0e1621; color: #fff; padding: 20px; }
    .screen { display: none; }
    .screen.active { display: block; }
    h2 { margin-bottom: 20px; text-align: center; }
    input, button, select {
      width: 100%; padding: 12px; margin: 8px 0; border-radius: 8px;
      border: 1px solid #2b5278; background: #17212b; color: #fff; font-size: 16px;
    }
    button { background: #2b5278; border: none; font-weight: 600; cursor: pointer; }
    button:hover { background: #3a6d99; }
    .btn-group { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 20px 0; }
    .card {
      background: #17212b; padding: 15px; border-radius: 12px; 
      margin: 10px 0; border: 1px solid #2b5278;
    }
    .back { background: #444; margin-bottom: 15px; }
    .address { word-break: break-all; font-size: 14px; background: #0e1621; padding: 10px; border-radius: 6px; margin-top: 8px; }
    .balance { text-align: center; font-size: 24px; margin: 20px 0; color: #5dc1ff; }
  </style>
</head>
<body>

  <!-- Login Screen -->
  <div id="login" class="screen active">
    <h2>Welcome Back</h2>
    <input type="text" id="username" placeholder="Username" />
    <input type="password" id="password" placeholder="Password" />
    <button onclick="login()">Login</button>
  </div>

  <!-- Home Screen -->
  <div id="home" class="screen">
    <h2>Mini Wallet</h2>
    <div class="balance">Balance: $0.00</div>
    <div class="btn-group">
      <button onclick="showScreen('deposit')">Deposit</button>
      <button onclick="showScreen('withdraw')">Withdraw</button>
    </div>
    <button onclick="logout()" style="background:#b23b3b">Logout</button>
  </div>

  <!-- Deposit Screen -->
  <div id="deposit" class="screen">
    <button class="back" onclick="showScreen('home')">← Back</button>
    <h2>Deposit Funds</h2>
    <div class="card" onclick="showCrypto()">
      <strong>💰 Crypto</strong>
      <p>BTC, USDT, ETH</p>
    </div>
    <div class="card" onclick="alert('UPI: yourupi@bank')">
      <strong>📱 UPI</strong>
      <p>Instant transfer</p>
    </div>
    <div class="card" onclick="alert('Fampay ID: yourid@fam')">
      <strong>💳 Fampay</strong>
      <p>Pay via Fampay</p>
    </div>

    <!-- Crypto Addresses -->
    <div id="cryptoList" style="display:none;">
      <div class="card">
        <strong>Bitcoin (BTC)</strong>
        <div class="address" onclick="copyText('bc1qxyz...')">bc1qxyz...your_btc_address</div>
      </div>
      <div class="card">
        <strong>USDT (TRC20)</strong>
        <div class="address" onclick="copyText('TXYZ...')">TXYZ...your_usdt_address</div>
      </div>
      <div class="card">
        <strong>Ethereum (ETH)</strong>
        <div class="address" onclick="copyText('0xABC...')">0xABC...your_eth_address</div>
      </div>
    </div>
  </div>

  <!-- Withdraw Screen -->
  <div id="withdraw" class="screen">
    <button class="back" onclick="showScreen('home')">← Back</button>
    <h2>Withdraw</h2>
    <input type="number" placeholder="Amount" />
    <input type="text" placeholder="UPI ID or Crypto Address" />
    <button onclick="alert('Withdraw request sent!')">Submit</button>
  </div>

<script>
  const tg = window.Telegram.WebApp;
  tg.expand();
  tg.ready();

  function showScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    if(id !== 'deposit') document.getElementById('cryptoList').style.display = 'none';
  }

  function login() {
    const user = document.getElementById('username').value;
    if(user) showScreen('home');
    else tg.showAlert('Enter username');
  }

  function logout() { showScreen('login'); }
  function showCrypto() {
    document.getElementById('cryptoList').style.display = 'block';
  }
  function copyText(text) {
    navigator.clipboard.writeText(text);
    tg.showAlert('Address copied!');
  }
</script>
</body>
</html>
