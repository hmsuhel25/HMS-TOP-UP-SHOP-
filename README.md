<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HMS TOP UP SHOP - বিশ্বস্ত গেম টপ-আপ সার্ভিস</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        body { background-color: #0f172a; color: #f8fafc; padding-bottom: 70px; }
        header { background: #1e293b; padding: 15px 20px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #334155; }
        .logo { font-size: 20px; font-weight: bold; color: #38bdf8; }
        .nav-btns button { background: #3b82f6; color: white; border: none; padding: 8px 12px; border-radius: 5px; cursor: pointer; margin-left: 5px; font-size: 13px; }
        .nav-btns button.admin-btn { background: #ef4444; }
        .notice { background: #eab308; color: #000; padding: 10px 15px; font-size: 14px; font-weight: 500; text-align: center; }
        .container { max-width: 900px; margin: 20px auto; padding: 0 15px; }
        .whatsapp-banner { background: linear-gradient(135deg, #16a34a, #15803d); padding: 15px; border-radius: 10px; text-align: center; margin-bottom: 20px; }
        .whatsapp-banner a { display: inline-block; background: #fff; color: #15803d; padding: 8px 16px; border-radius: 20px; text-decoration: none; font-weight: bold; margin-top: 10px; }
        .section-title { font-size: 18px; margin-bottom: 15px; border-left: 4px solid #38bdf8; padding-left: 10px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 15px; margin-bottom: 30px; }
        .card { background: #1e293b; padding: 20px 15px; border-radius: 10px; text-align: center; cursor: pointer; border: 1px solid #334155; transition: 0.2s; }
        .card:hover { border-color: #38bdf8; transform: translateY(-3px); }
        .card h4 { margin: 10px 0 5px; color: #f8fafc; }
        .card p { font-size: 12px; color: #94a3b8; }
        .badge { background: #0284c7; font-size: 11px; padding: 3px 8px; border-radius: 12px; display: inline-block; margin-bottom: 8px; }
        
        /* Order Box & Forms */
        .box { background: #1e293b; padding: 20px; border-radius: 10px; margin-bottom: 20px; border: 1px solid #334155; }
        .hidden { display: none; }
        input, select { width: 100%; padding: 10px; margin: 8px 0 15px; border-radius: 5px; border: 1px solid #475569; background: #0f172a; color: #fff; }
        .btn-submit { width: 100%; background: #22c55e; color: #fff; border: none; padding: 12px; border-radius: 5px; font-size: 16px; font-weight: bold; cursor: pointer; }
        .pkg-btn { background: #334155; color: #fff; border: 1px solid #475569; padding: 10px; border-radius: 5px; margin: 5px; cursor: pointer; }
        .pkg-btn.active { background: #38bdf8; color: #000; font-weight: bold; }
        
        /* Tables */
        table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 14px; }
        th, td { border: 1px solid #334155; padding: 10px; text-align: left; }
        th { background: #0f172a; }
        
        /* Bottom Nav */
        .bottom-nav { position: fixed; bottom: 0; width: 100%; background: #1e293b; display: flex; justify-content: space-around; padding: 12px 0; border-top: 1px solid #334155; }
        .bottom-nav a { color: #cbd5e1; text-decoration: none; font-size: 14px; font-weight: 500; }
    </style>
</head>
<body>

<header>
    <div class="logo">🔥 HMS TOP UP SHOP</div>
    <div class="nav-btns">
        <button onclick="showSection('wallet-sec')">৳ <span id="user-bal">0</span> + Add</button>
        <button onclick="showSection('auth-sec')">Login</button>
        <button class="admin-btn" onclick="showSection('admin-login-sec')">Admin</button>
    </div>
</header>

<div class="notice">
    📢 স্বাগতম HMS TOP UP SHOP-এ! মাত্র ২-৫ মিনিটের মধ্যে অটোমেটিক ডায়মন্ড ডেলিভারি।
</div>

<div class="container">
    <!-- Home Section -->
    <div id="home-sec">
        <div class="whatsapp-banner">
            <h3>অর্ডার বা পেমেন্ট জনিত সমস্যা হলে WhatsApp-এ যোগাযোগ করুন</h3>
            <p>যেকোনো সমস্যায় সাথে সাথে সমাধান</p>
            <a href="https://wa.me" target="_blank">💬 WhatsApp: +880 1645-775925</a>
        </div>

        <h3 class="section-title">🎮 গেম টপ-আপ ও অফারসমূহ</h3>
        <div class="grid">
            <div class="card" onclick="openOrder('FF TopUp BD')"><span class="badge">২ মিনিটে ডেলিভারি 💎</span><h4>FF TopUp BD</h4><p>UID ডায়মন্ড টপ-আপ</p></div>
            <div class="card" onclick="openOrder('Weekly & Monthly')"><span class="badge">অটোমেটিক 👑</span><h4>Weekly & Monthly</h4><p>সাপ্তাহিক ও মাসিক মেম্বারশিপ</p></div>
            <div class="card" onclick="openOrder('Level Up Pass')"><span class="badge">পাস 🚀</span><h4>Level Up Pass</h4><p>লেভেল আপ পাস প্যাকেজ</p></div>
            <div class="card" onclick="openOrder('Evo Access')"><span class="badge">ইভো 🔥</span><h4>Evo Access</h4><p>ইভো গান অ্যাক্সেস পাস</p></div>
            <div class="card" onclick="openOrder('Unipin Voucher')"><span class="badge">ভাউচার 🎟</span><h4>Unipin Voucher</h4><p>ইউনিপিন ভাউচার কোড</p></div>
            <div class="card" onclick="openOrder('Special Airdrop')"><span class="badge">অফার 🎁</span><h4>Special Airdrop</h4><p>স্পেশাল অফার ও এয়ারড্রপ</p></div>
            <div class="card" onclick="openOrder('In-Game TopUp')"><span class="badge">ইন-গেম 🎮</span><h4>In-Game TopUp</h4><p>ইন-গেম লগইন টপ-আপ</p></div>
            <div class="card" onclick="openOrder('Indonesia Server')"><span class="badge">ইন্দোনেশিয়া 🇮🇩</span><h4>Indonesia Server</h4><p>ইন্দোনেশিয়া সার্ভার টপ-আপ</p></div>
        </div>

        <h3 class="section-title">🕒 সাম্প্রতিক অর্ডার স্ট্যাটাস</h3>
        <div class="box">
            <table>
                <thead><tr><th>UID</th><th>প্যাকেজ</th><th>স্ট্যাটাস</th></tr></thead>
                <tbody id="recent-orders">
                    <tr><td>245896321</td><td>115 Diamond</td><td style="color:#22c55e;">Completed</td></tr>
                </tbody>
            </table>
        </div>
    </div>

    <!-- Order Section -->
    <div id="order-sec" class="box hidden">
        <button onclick="showSection('home-sec')" style="background:#475569; color:#fff; border:none; padding:5px 10px; border-radius:4px; margin-bottom:15px; cursor:pointer;">← ফিরে যান</button>
        <h2 id="cat-title" style="color:#38bdf8; margin-bottom:15px;">Category Name</h2>
        
        <h4>১. প্যাকেজ সিলেক্ট করুন</h4>
        <div id="pkg-list" style="margin: 10px 0 20px;">
            <button class="pkg-btn" onclick="selectPkg(this, '25 Diamond', 25)">25 Diamond - ৳25</button>
            <button class="pkg-btn" onclick="selectPkg(this, '115 Diamond', 85)">115 Diamond - ৳85</button>
            <button class="pkg-btn" onclick="selectPkg(this, '240 Diamond', 170)">240 Diamond - ৳170</button>
            <button class="pkg-btn" onclick="selectPkg(this, 'Weekly Membership', 160)">Weekly - ৳160</button>
        </div>

        <h4>২. গেম অ্যাকাউন্ট তথ্য দিন</h4>
        <input type="text" id="player-uid" placeholder="আপনার Free Fire Player UID লিখুন">

        <h4>৩. পেমেন্ট মেথড সিলেক্ট করুন</h4>
        <select id="pay-method">
            <option value="bKash">bKash</option>
            <option value="Nagad">Nagad</option>
            <option value="Rocket">Rocket</option>
            <option value="Wallet">Wallet</option>
        </select>

        <div style="background:#0f172a; padding:15px; border-radius:8px; margin-bottom:15px; border:1px dashed #38bdf8;">
            <p>নিচের পার্সোনাল নম্বরে <strong>৳ <span id="pay-amount">0</span></strong> Send Money করুন:</p>
            <h3 style="color:#eab308; margin:5px 0;">01645775925</h3>
            <input type="text" id="sender-num" placeholder="যে নম্বর থেকে টাকা পাঠিয়েছেন">
            <input type="text" id="trx-id" placeholder="Transaction ID (TrxID) লিখুন">
        </div>

        <button class="btn-submit" onclick="submitOrder()">অর্ডার কনফার্ম করুন</button>
    </div>

    <!-- Wallet Deposit Section -->
    <div id="wallet-sec" class="box hidden">
        <button onclick="showSection('home-sec')" style="background:#475569; color:#fff; border:none; padding:5px 10px; border-radius:4px; margin-bottom:15px; cursor:pointer;">← ফিরে যান</button>
        <h3>💰 ওয়ালেটে টাকা যোগ করুন</h3>
        <p style="margin:10px 0; color:#94a3b8;">নিচের নম্বরে Send Money করে তথ্য দিন। অ্যাডমিন অ্যাপ্রুভ করলে ব্যালেন্স যোগ হবে।</p>
        <h3 style="color:#eab308; margin-bottom:10px;">01645775925</h3>
        <select><option>bKash</option><option>Nagad</option><option>Rocket</option></select>
        <input type="number" placeholder="টাকার পরিমাণ">
        <input type="text" placeholder="Transaction ID">
        <button class="btn-submit" onclick="alert('ডিপোজিট রিকোয়েস্ট পাঠানো হয়েছে!')">রিকোয়েস্ট পাঠান</button>
    </div>

    <!-- My Orders Section -->
    <div id="my-orders-sec" class="box hidden">
        <h3>📦 আমার অর্ডারসমূহ</h3>
        <table>
            <thead><tr><th>ID</th><th>প্যাকেজ</th><th>UID</th><th>মেথড</th><th>স্ট্যাটাস</th></tr></thead>
            <tbody id="my-orders-body"></tbody>
        </table>
    </div>

    <!-- Tutorial Section -->
    <div id="tutorial-sec" class="box hidden">
        <h3>📘 কিভাবে টপ-আপ করবেন?</h3>
        <p style="margin-top:10px; line-height:1.8;">
            <strong>ধাপ ১:</strong> হোম পেজ থেকে আপনার পছন্দের ক্যাটাগরি সিলেক্ট করুন।<br>
            <strong>ধাপ ২:</strong> আপনার পছন্দের ডায়মন্ড বা মেম্বারশিপ প্যাকেজটি সিলেক্ট করুন।<br>
            <strong>ধাপ ৩:</strong> সঠিকভাবে আপনার Free Fire Player UID লিখুন।<br>
            <strong>ধাপ ৪:</strong> bKash, Nagad বা Rocket নম্বরে (01645775925) Send Money করে Transaction ID দিন।<br>
            <strong>ধাপ ৫:</strong> ২-৫ মিনিটের মধ্যে আপনার আইডিতে ডায়মন্ড পৌঁছে যাবে।
        </p>
    </div>

    <!-- Contact Section -->
    <div id="contact-sec" class="box hidden">
        <h3>📞 যোগাযোগ ও সাপোর্ট</h3>
        <p style="margin-top:10px; line-height:1.8;">
            <strong>📞 সাপোর্ট নম্বর:</strong> 01645775925<br>
            <strong>💬 WhatsApp:</strong> +880 1645-775925<br>
            <strong>⏰ সার্ভিস সময়:</strong> প্রতিদিন সকাল ৯টা থেকে রাত ১২টা পর্যন্ত।
        </p>
    </div>

    <!-- Auth Section -->
    <div id="auth-sec" class="box hidden">
        <h3>লগইন / রেজিস্টার করুন</h3>
        <input type="email" placeholder="ইমেইল বা ফোন নম্বর">
        <input type="password" placeholder="পাসওয়ার্ড">
        <button class="btn-submit" onclick="alert('সফলভাবে লগইন হয়েছে!'); showSection('home-sec')">লগইন</button>
    </div>

    <!-- Admin Login Section -->
    <div id="admin-login-sec" class="box hidden">
        <h3>🔐 অ্যাডমিন লগইন</h3>
        <p style="font-size:13px; color:#94a3b8; margin-bottom:10px;">ডিফল্ট ইউজার: admin | পাসওয়ার্ড: 123456</p>
        <input type="text" id="adm-user" placeholder="ইউজারনেম">
        <input type="password" id="adm-pass" placeholder="পাসওয়ার্ড">
        <button class="btn-submit" onclick="adminLogin()">অ্যাডমিন প্যানেলে প্রবেশ করুন</button>
    </div>

    <!-- Admin Panel Section -->
    <div id="admin-panel-sec" class="box hidden">
        <div style="display:flex; justify-content:space-between; align-items:center;">
            <h3>🛡 HMS অ্যাডমিন প্যানেল</h3>
            <button onclick="showSection('home-sec')" style="background:#ef4444; color:#fff; border:none; padding:5px 10px; border-radius:4px;">Logout</button>
        </div>
        <div class="grid" style="margin-top:15px;">
            <div class="card"><h3 id="total-ord">0</h3><p>মোট অর্ডার</p></div>
            <div class="card"><h3 id="pend-ord">0</h3><p>পেন্ডিং অর্ডার</p></div>
            <div class="card"><h3 id="total-sale">৳ 0</h3><p>মোট বিক্রি</p></div>
        </div>
        <h4>অর্ডার ম্যানেজমেন্ট</h4>
        <table>
            <thead><tr><th>UID</th><th>প্যাকেজ</th><th>TrxID</th><th>স্ট্যাটাস</th></tr></thead>
            <tbody id="admin-orders-body"></tbody>
        </table>
    </div>
</div>

<div class="bottom-nav">
    <a href="#" onclick="showSection('home-sec')">🏠 Home</a>
    <a href="#" onclick="showSection('my-orders-sec')">📦 My Orders</a>
    <a href="#" onclick="showSection('tutorial-sec')">📘 Tutorial</a>
    <a href="#" onclick="showSection('contact-sec')">📞 Contact</a>
</div>

<script>
    let selectedPkg = '';
    let selectedPrice = 0;
    let orders = [];

    function showSection(id) {
        const secs = ['home-sec', 'order-sec', 'wallet-sec', 'my-orders-sec', 'tutorial-sec', 'contact-sec', 'auth-sec', 'admin-login-sec', 'admin-panel-sec'];
        secs.forEach(s => document.getElementById(s).classList.add('hidden'));
        document.getElementById(id).classList.remove('hidden');
    }

    function openOrder(cat) {
        document.getElementById('cat-title').innerText = cat;
        showSection('order-sec');
    }

    function selectPkg(btn, name, price) {
        document.querySelectorAll('.pkg-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        selectedPkg = name;
        selectedPrice = price;
        document.getElementById('pay-amount').innerText = price;
    }

    function submitOrder() {
        const uid = document.getElementById('player-uid').value;
        const trx = document.getElementById('trx-id').value;
        const method = document.getElementById('pay-method').value;
        if(!selectedPkg || !uid || !trx) {
            alert('দয়া করে প্যাকেজ, UID এবং Transaction ID সঠিকভাবে দিন!');
            return;
        }
        const order = { id: Math.floor(1000 + Math.random() * 9000), pkg: selectedPkg, uid: uid, method: method, trx: trx, price: selectedPrice, status: 'Pending' };
        orders.push(order);
        updateTables();
        alert('আপনার অর্ডারটি সফলভাবে গ্রহণ করা হয়েছে!');
        showSection('my-orders-sec');
    }

    function updateTables() {
        const myBody = document.getElementById('my-orders-body');
        const admBody = document.getElementById('admin-orders-body');
        const recBody = document.getElementById('recent-orders');
        myBody.innerHTML = ''; admBody.innerHTML = '';
        let totalSale = 0;

        orders.forEach(o => {
            totalSale += o.price;
            myBody.innerHTML += `<tr><td>#${o.id}</td><td>${o.pkg}</td><td>${o.uid}</td><td>${o.method}</td><td style="color:#eab308;">${o.status}</td></tr>`;
            admBody.innerHTML += `<tr><td>${o.uid}</td><td>${o.pkg}</td><td>${o.trx}</td><td>${o.status}</td></tr>`;
        });
        document.getElementById('total-ord').innerText = orders.length;
        document.getElementById('pend-ord').innerText = orders.length;
        document.getElementById('total-sale').innerText = '৳ ' + totalSale;
    }

    function adminLogin() {
        const u = document.getElementById('adm-user').value;
        const p = document.getElementById('adm-pass').value;
        if(u === 'admin' && p === '123456') {
            showSection('admin-panel-sec');
        } else {
            alert('ভুল ইউজারনেম বা পাসওয়ার্ড!');
        }
    }
</script>

</body>
</html>
