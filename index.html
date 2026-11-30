<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zenova Fresh | Instant Essentials, Absolute Freshness</title>
  <meta name="description" content="Order Indian groceries, Nigerian foodstuffs, fresh fruits, daily dairy, and kids toys in Lagos with instant delivery by Krishnyansh Zenova Peaks Ltd." />
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Paystack & Flutterwave Production Inline Scripts -->
  <script src="https://js.paystack.co/v2/inline.js"></script>
  <script src="https://checkout.flutterwave.com/v3.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Plus Jakarta Sans', sans-serif; }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col">

  <!-- TOP BRAND BAR -->
  <header class="sticky top-0 z-40 bg-[#0B192C] text-white shadow-lg border-b border-amber-500/30">
    <div class="max-w-7xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-700 flex items-center justify-center font-extrabold text-lg text-white shadow border border-amber-400/50">
          ZF
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="font-extrabold text-lg tracking-tight text-white">ZENOVA <span class="text-amber-400">FRESH</span></h1>
            <span class="text-[10px] uppercase tracking-wider bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 px-2 py-0.5 rounded-full font-semibold">Lagos Express</span>
          </div>
          <p class="text-[11px] text-slate-300">Instant essentials, absolute freshness.</p>
        </div>
      </div>

      <!-- Search Bar -->
      <div class="order-3 md:order-2 w-full md:w-96">
        <input id="searchInput" type="text" placeholder="Search Basmati, Garri, Milk, Paneer, Toys..."
          class="w-full px-4 py-2 rounded-xl bg-slate-800/90 border border-slate-700 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-amber-400" />
      </div>

      <!-- Action Buttons -->
      <div class="order-2 md:order-3 flex items-center gap-2">
        <button id="authBtn" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold border border-slate-700 transition">
          Sign In
        </button>
        <button id="adminToggleBtn" class="hidden px-3 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 text-slate-950 text-xs font-extrabold transition">
          Admin Panel
        </button>
        <button id="cartBtn" class="relative px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold flex items-center gap-2 shadow transition">
          <span>Cart</span>
          <span id="cartCount" class="bg-white text-emerald-800 px-2 py-0.5 rounded-full font-extrabold">0</span>
        </button>
      </div>
    </div>

    <!-- CATEGORY PILLS -->
    <div class="bg-[#11223A] border-t border-slate-800">
      <div id="categoryTabs" class="max-w-7xl mx-auto px-4 py-2.5 flex items-center gap-2 overflow-x-auto no-scrollbar text-xs font-semibold">
        <button data-cat="ALL" class="cat-btn active bg-amber-400 text-slate-950 px-3.5 py-1.5 rounded-full whitespace-nowrap">All Items</button>
        <button data-cat="Indian Groceries" class="cat-btn bg-slate-800 text-slate-200 hover:bg-slate-700 px-3.5 py-1.5 rounded-full whitespace-nowrap">🇮🇳 Indian Groceries</button>
        <button data-cat="Nigerian Foodstuffs" class="cat-btn bg-slate-800 text-slate-200 hover:bg-slate-700 px-3.5 py-1.5 rounded-full whitespace-nowrap">🇳🇬 Nigerian Foodstuffs</button>
        <button data-cat="Fruits & Vegetables" class="cat-btn bg-slate-800 text-slate-200 hover:bg-slate-700 px-3.5 py-1.5 rounded-full whitespace-nowrap">🥬 Fruits & Vegetables</button>
        <button data-cat="Daily Dairy & Bakery" class="cat-btn bg-slate-800 text-slate-200 hover:bg-slate-700 px-3.5 py-1.5 rounded-full whitespace-nowrap">🥛 Daily Dairy & Bakery</button>
        <button data-cat="Kids Toys & Essentials" class="cat-btn bg-slate-800 text-slate-200 hover:bg-slate-700 px-3.5 py-1.5 rounded-full whitespace-nowrap">🧸 Kids Toys & Essentials</button>
      </div>
    </div>
  </header>

  <!-- MAIN CONTENT AREA -->
  <main class="max-w-7xl mx-auto w-full px-4 py-6 flex-1">

    <!-- STOREFRONT VIEW -->
    <section id="storefrontView">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-5">
        <div>
          <h2 id="activeCategoryTitle" class="text-xl font-extrabold text-slate-900">All Fresh & Pantry Essentials</h2>
          <p class="text-xs text-slate-500">Same-day delivery across Lagos • Pay via Paystack, Flutterwave, or Direct Bank Transfer</p>
        </div>
        <span id="productCountBadge" class="text-xs font-semibold bg-slate-200 text-slate-700 px-3 py-1 rounded-full">Loading catalog...</span>
      </div>

      <div id="productGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- OWNER ADMIN DASHBOARD VIEW -->
    <section id="adminView" class="hidden space-y-6">
      <div class="bg-[#0B192C] text-white p-6 rounded-2xl shadow-lg flex flex-wrap items-center justify-between gap-4 border border-amber-500/30">
        <div>
          <span class="text-xs uppercase tracking-widest text-amber-400 font-bold">KRISHNYANSH ZENOVA PEAKS LTD • ADMIN</span>
          <h2 class="text-2xl font-extrabold mt-1">Inventory, Custom Pricing & Live Orders</h2>
          <p class="text-xs text-slate-300 mt-1">Set your own NGN prices, toggle availability, or seed the full multi-category catalog into Firebase.</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button id="seedCatalogBtn" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold shadow">
            + Seed Full Starter Catalog (48 Items)
          </button>
          <button id="backToStoreBtn" class="px-4 py-2.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-xs font-bold">
            Back to Storefront
          </button>
        </div>
      </div>

      <!-- Add New Product Form -->
      <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200">
        <h3 class="font-bold text-base text-slate-900 mb-3">Add New Product</h3>
        <form id="addProductForm" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
          <input id="newProdName" type="text" required placeholder="Product Name (e.g., India Gate Basmati 5kg)" class="px-3 py-2 border rounded-xl text-sm" />
          <select id="newProdCat" class="px-3 py-2 border rounded-xl text-sm">
            <option value="Indian Groceries">Indian Groceries</option>
            <option value="Nigerian Foodstuffs">Nigerian Foodstuffs</option>
            <option value="Fruits & Vegetables">Fruits & Vegetables</option>
            <option value="Daily Dairy & Bakery">Daily Dairy & Bakery</option>
            <option value="Kids Toys & Essentials">Kids Toys & Essentials</option>
          </select>
          <input id="newProdUnit" type="text" required placeholder="Unit (e.g., 5kg Bag / 1 Litre / 1 Pc)" class="px-3 py-2 border rounded-xl text-sm" />
          <input id="newProdPrice" type="number" min="0" required placeholder="Price in NGN (e.g., 18500)" class="px-3 py-2 border rounded-xl text-sm" />
          <button type="submit" class="bg-[#0B192C] hover:bg-slate-800 text-amber-400 font-bold text-sm rounded-xl py-2 px-4">
            Save Item
          </button>
        </form>
      </div>

      <!-- Admin Price & Stock Table -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="p-4 border-b border-slate-200 flex items-center justify-between">
          <h3 class="font-bold text-base text-slate-900">Live Price & Stock Manager (Click Save on Any Row)</h3>
          <span class="text-xs text-slate-500">Items priced at ₦0 show as "Price on Request" until you set a price</span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead class="bg-slate-100 text-slate-700 uppercase">
              <tr>
                <th class="p-3">Item</th>
                <th class="p-3">Category</th>
                <th class="p-3">Unit</th>
                <th class="p-3">Your Price (₦ NGN)</th>
                <th class="p-3">Stock Status</th>
                <th class="p-3">Actions</th>
              </tr>
            </thead>
            <tbody id="adminProductRows" class="divide-y divide-slate-200"></tbody>
          </table>
        </div>
      </div>

      <!-- Live Customer Orders Table -->
      <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
        <div class="p-4 border-b border-slate-200">
          <h3 class="font-bold text-base text-slate-900">Customer Orders & Payment Verification</h3>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left text-xs">
            <thead class="bg-slate-100 text-slate-700 uppercase">
              <tr>
                <th class="p-3">Order ID</th>
                <th class="p-3">Customer & Delivery Address</th>
                <th class="p-3">Items</th>
                <th class="p-3">Total (₦)</th>
                <th class="p-3">Payment Method & Ref</th>
                <th class="p-3">Status</th>
                <th class="p-3">Action</th>
              </tr>
            </thead>
            <tbody id="adminOrderRows" class="divide-y divide-slate-200"></tbody>
          </table>
        </div>
      </div>
    </section>
  </main>

  <!-- CART & CHECKOUT DRAWER MODAL -->
  <div id="cartModal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-xs flex justify-end">
    <div class="bg-white w-full max-w-md h-full flex flex-col shadow-2xl">
      <div class="p-4 bg-[#0B192C] text-white flex items-center justify-between">
        <h3 class="font-bold text-base">Your Zenova Fresh Basket</h3>
        <button id="closeCartBtn" class="text-slate-300 hover:text-white text-xl font-bold">&times;</button>
      </div>

      <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

      <!-- Checkout Form -->
      <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
        <div class="flex justify-between text-sm font-extrabold">
          <span>Total Payable:</span>
          <span id="cartTotalDisplay" class="text-emerald-700 text-lg">₦0</span>
        </div>

        <input id="custName" type="text" placeholder="Full Name *" class="w-full px-3 py-2 border rounded-xl text-xs bg-white" />
        <div class="grid grid-cols-2 gap-2">
          <input id="custEmail" type="email" placeholder="Email Address *" class="w-full px-3 py-2 border rounded-xl text-xs bg-white" />
          <input id="custPhone" type="tel" placeholder="WhatsApp Phone *" class="w-full px-3 py-2 border rounded-xl text-xs bg-white" />
        </div>
        <input id="custAddress" type="text" placeholder="Lagos Delivery Address (Street, Area) *" class="w-full px-3 py-2 border rounded-xl text-xs bg-white" />

        <!-- Payment Gateway Selector -->
        <div class="space-y-1.5">
          <label class="block text-[11px] font-bold text-slate-700 uppercase">Select Payment Method</label>
          <select id="paymentMethod" class="w-full px-3 py-2 border rounded-xl text-xs font-semibold bg-white">
            <option value="paystack">Paystack (Card / Bank / USSD - Instant)</option>
            <option value="flutterwave">Flutterwave (Card / Transfer - Instant)</option>
            <option value="bank_transfer">Direct Nigerian Bank Transfer (Manual Verification)</option>
          </select>
        </div>

        <!-- Direct Nigerian Bank Transfer Box -->
        <div id="bankTransferBox" class="hidden p-3 rounded-xl bg-amber-50 border border-amber-300 text-xs space-y-2">
          <p class="font-bold text-amber-900">Transfer exact total to our Corporate Account:</p>
          <div class="bg-white p-2.5 rounded-lg border border-amber-200 space-y-0.5">
            <p><span class="text-slate-500">Bank:</span> <strong id="displayBankName">YOUR BANK NAME</strong></p>
            <p><span class="text-slate-500">Account Name:</span> <strong id="displayAcctName">KRISHNYANSH ZENOVA PEAKS LTD</strong></p>
            <p><span class="text-slate-500">Account Number:</span> <strong id="displayAcctNum" class="text-sm text-emerald-700">0000000000</strong></p>
          </div>
          <input id="transferSenderName" type="text" placeholder="Sender Account Name / Session ID *" class="w-full px-3 py-2 border rounded-lg text-xs bg-white" />
        </div>

        <button id="placeOrderBtn" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-sm shadow-lg transition">
          Pay & Complete Order
        </button>
      </div>
    </div>
  </div>

  <!-- AUTH MODAL -->
  <div id="authModal" class="fixed inset-0 z-50 hidden bg-black/60 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-sm w-full p-6 space-y-4 shadow-2xl">
      <div class="flex justify-between items-center">
        <h3 class="font-extrabold text-lg text-slate-900">Account / Admin Login</h3>
        <button id="closeAuthBtn" class="text-slate-400 hover:text-slate-700 text-xl">&times;</button>
      </div>
      <p class="text-xs text-slate-500">Sign in with your registered Admin email to manage prices and verify bank transfers.</p>
      <input id="loginEmail" type="email" placeholder="Email Address" class="w-full px-3 py-2.5 border rounded-xl text-sm" />
      <input id="loginPassword" type="password" placeholder="Password" class="w-full px-3 py-2.5 border rounded-xl text-sm" />
      <div class="flex gap-2">
        <button id="emailSignInBtn" class="flex-1 py-2.5 bg-[#0B192C] text-amber-400 font-bold rounded-xl text-xs">Sign In</button>
        <button id="emailSignUpBtn" class="flex-1 py-2.5 bg-slate-200 text-slate-800 font-bold rounded-xl text-xs">Create Account</button>
      </div>
    </div>
  </div>

  <!-- FOOTER -->
  <footer class="bg-[#0B192C] text-slate-300 text-xs mt-12 border-t border-amber-500/30">
    <div class="max-w-7xl mx-auto px-4 py-8 grid grid-cols-1 md:grid-cols-3 gap-6">
      <div>
        <h4 class="font-extrabold text-white text-sm">ZENOVA FRESH</h4>
        <p class="text-amber-400 text-[11px] font-semibold mt-0.5">A Division of KRISHNYANSH ZENOVA PEAKS LTD (RC-9810296)</p>
        <p class="mt-2 text-slate-400">Instant essentials, absolute freshness. Indian groceries, Nigerian foodstuffs, fresh produce, daily dairy, and kids toys delivered across Lagos.</p>
      </div>
      <div>
        <h4 class="font-bold text-white mb-2">Customer Care & Orders</h4>
        <p>WhatsApp / Call: +234 906 786 2223</p>
        <p>Email: Info@krishnyanshzenovapeaks.com</p>
        <p>Web: www.krishnyanshzenovapeaks.com</p>
      </div>
      <div>
        <h4 class="font-bold text-white mb-2">Accepted Payments</h4>
        <p>Paystack • Flutterwave • Direct Nigerian Bank Transfer</p>
        <p class="mt-2 text-slate-400">&copy; 2026 KRISHNYANSH ZENOVA PEAKS LTD. All rights reserved.</p>
      </div>
    </div>
  </footer>

  <!-- FIREBASE & PAYMENT ENGINE -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-app.js";
    import { getAuth, signInWithEmailAndPassword, createUserWithEmailAndPassword, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-auth.js";
    import { getFirestore, collection, doc, setDoc, addDoc, updateDoc, deleteDoc, onSnapshot, query, orderBy, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.0.2/firebase-firestore.js";

    // =========================================================================
    // 1. REPLACE WITH YOUR LIVE CREDENTIALS
    // =========================================================================
    const firebaseConfig = {
      apiKey: "YOUR_FIREBASE_API_KEY",
      authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
      projectId: "YOUR_PROJECT_ID",
      storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
      messagingSenderId: "YOUR_SENDER_ID",
      appId: "YOUR_APP_ID"
    };

    const ADMIN_EMAILS = [
      "info@krishnyanshzenovapeaks.com",
      "krishnyanshzenovapeaksltd@gmail.com"
    ];

    const PAYSTACK_PUBLIC_KEY = "pk_live_REPLACE_WITH_YOUR_PAYSTACK_PUBLIC_KEY";
    const FLUTTERWAVE_PUBLIC_KEY = "FLWPUBK-REPLACE_WITH_YOUR_FLUTTERWAVE_PUBLIC_KEY";

    const BANK_DETAILS = {
      bankName: "YOUR NIGERIAN BANK NAME (e.g., GTBank / Zenith / Access)",
      accountName: "KRISHNYANSH ZENOVA PEAKS LTD",
      accountNumber: "0123456789"
    };
    // =========================================================================

    document.getElementById("displayBankName").textContent = BANK_DETAILS.bankName;
    document.getElementById("displayAcctName").textContent = BANK_DETAILS.accountName;
    document.getElementById("displayAcctNum").textContent = BANK_DETAILS.accountNumber;

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    // Full Multi-Category Starter Catalog (Price = 0 by default so you set your own prices in Admin Panel)
    const STARTER_CATALOG = [
      // Indian Groceries
      { id: "ind-basmati-5kg", name: "India Gate Classic Basmati Rice", category: "Indian Groceries", unit: "5kg Bag", price: 0, inStock: true, emoji: "🍚" },
      { id: "ind-atta-5kg", name: "Aashirvaad Shudh Chakki Whole Wheat Atta", category: "Indian Groceries", unit: "5kg Bag", price: 0, inStock: true, emoji: "🌾" },
      { id: "ind-toor-dal", name: "Arhar / Toor Dal (Split Pigeon Peas)", category: "Indian Groceries", unit: "1kg Pack", price: 0, inStock: true, emoji: "🫘" },
      { id: "ind-chana-dal", name: "Chana Dal (Split Bengal Gram)", category: "Indian Groceries", unit: "1kg Pack", price: 0, inStock: true, emoji: "🫘" },
      { id: "ind-moong-dal", name: "Yellow Moong Dal", category: "Indian Groceries", unit: "1kg Pack", price: 0, inStock: true, emoji: "🫘" },
      { id: "ind-rajma", name: "Kashmiri Red Rajma (Kidney Beans)", category: "Indian Groceries", unit: "1kg Pack", price: 0, inStock: true, emoji: "🫘" },
      { id: "ind-garam-masala", name: "MDH Garam Masala Powder", category: "Indian Groceries", unit: "100g Box", price: 0, inStock: true, emoji: "🌶️" },
      { id: "ind-turmeric", name: "Pure Haldi (Turmeric Powder)", category: "Indian Groceries", unit: "200g Pack", price: 0, inStock: true, emoji: "🟡" },
      { id: "ind-cumin", name: "Whole Jeera (Cumin Seeds)", category: "Indian Groceries", unit: "200g Pack", price: 0, inStock: true, emoji: "🌿" },
      { id: "ind-ghee", name: "Amul Pure Cow Ghee", category: "Indian Groceries", unit: "1 Litre Tin", price: 0, inStock: true, emoji: "🫙" },
      { id: "ind-paneer", name: "Fresh Malai Paneer Block", category: "Indian Groceries", unit: "400g Pack", price: 0, inStock: true, emoji: "🧀" },
      { id: "ind-tata-tea", name: "Tata Tea Gold Leaf", category: "Indian Groceries", unit: "500g Pack", price: 0, inStock: true, emoji: "🍵" },
      { id: "ind-maggi", name: "Maggi 2-Minute Masala Noodles (Pack of 4)", category: "Indian Groceries", unit: "280g Pack", price: 0, inStock: true, emoji: "🍜" },
      { id: "ind-papad", name: "Lijjat Urad Papad", category: "Indian Groceries", unit: "200g Pack", price: 0, inStock: true, emoji: "🫓" },

      // Nigerian Foodstuffs
      { id: "ng-ofada-rice", name: "Stone-Free Local Ofada Rice", category: "Nigerian Foodstuffs", unit: "5kg Bag", price: 0, inStock: true, emoji: "🍚" },
      { id: "ng-garri-ijebu", name: "Crispy Ijebu Garri (White)", category: "Nigerian Foodstuffs", unit: "1 Paint Bucket", price: 0, inStock: true, emoji: "🥣" },
      { id: "ng-garri-yellow", name: "Premium Yellow Garri", category: "Nigerian Foodstuffs", unit: "1 Paint Bucket", price: 0, inStock: true, emoji: "🥣" },
      { id: "ng-poundo-yam", name: "Ayoola Poundo Yam Flour", category: "Nigerian Foodstuffs", unit: "1.8kg Pack", price: 0, inStock: true, emoji: "🥔" },
      { id: "ng-semovita", name: "Golden Penny Semovita", category: "Nigerian Foodstuffs", unit: "2kg Pack", price: 0, inStock: true, emoji: "🌾" },
      { id: "ng-honey-beans", name: "Picked Oloyin Honey Beans", category: "Nigerian Foodstuffs", unit: "1 Paint Bucket", price: 0, inStock: true, emoji: "🫘" },
      { id: "ng-palm-oil", name: "Pure Red Palm Oil (Unadulterated)", category: "Nigerian Foodstuffs", unit: "5 Litre Keg", price: 0, inStock: true, emoji: "🫗" },
      { id: "ng-egusi", name: "Hand-Peeled Egusi (Melon Seeds)", category: "Nigerian Foodstuffs", unit: "1 Derica", price: 0, inStock: true, emoji: "🌻" },
      { id: "ng-ogbono", name: "Grade-A Draw Ogbono Seeds", category: "Nigerian Foodstuffs", unit: "500g Pack", price: 0, inStock: true, emoji: "🌰" },
      { id: "ng-crayfish", name: "Dry Oron Crayfish (Whole)", category: "Nigerian Foodstuffs", unit: "1 Paint Bucket", price: 0, inStock: true, emoji: "🦐" },
      { id: "ng-stockfish", name: "Norwegian Stockfish Cuts (Okporoko)", category: "Nigerian Foodstuffs", unit: "500g Pack", price: 0, inStock: true, emoji: "🐟" },
      { id: "ng-plantain", name: "Fresh Ripe / Unripe Plantain Bunch", category: "Nigerian Foodstuffs", unit: "1 Bunch (6-8 pcs)", price: 0, inStock: true, emoji: "🍌" },

      // Fruits & Vegetables
      { id: "fv-tomatoes", name: "Fresh Jos Red Tomatoes", category: "Fruits & Vegetables", unit: "1kg Basket", price: 0, inStock: true, emoji: "🍅" },
      { id: "fv-rodo", name: "Fresh Scotch Bonnet Pepper (Ata Rodo)", category: "Fruits & Vegetables", unit: "500g Pack", price: 0, inStock: true, emoji: "🌶️" },
      { id: "fv-onions", name: "Red Sokoto Onions", category: "Fruits & Vegetables", unit: "1kg Bag", price: 0, inStock: true, emoji: "🧅" },
      { id: "fv-okra", name: "Fresh Tender Okra", category: "Fruits & Vegetables", unit: "500g Pack", price: 0, inStock: true, emoji: "🫛" },
      { id: "fv-spinach", name: "Fresh Green Spinach (Efo Tete)", category: "Fruits & Vegetables", unit: "2 Bunches", price: 0, inStock: true, emoji: "🥬" },
      { id: "fv-apples", name: "Crisp Red Gala Apples", category: "Fruits & Vegetables", unit: "Pack of 6", price: 0, inStock: true, emoji: "🍎" },
      { id: "fv-watermelon", name: "Sweet Whole Watermelon", category: "Fruits & Vegetables", unit: "1 Whole Fruit", price: 0, inStock: true, emoji: "🍉" },
      { id: "fv-pineapple", name: "Sweet Sugar-Loaf Pineapple", category: "Fruits & Vegetables", unit: "1 Whole Fruit", price: 0, inStock: true, emoji: "🍍" },

      // Daily Dairy & Bakery
      { id: "dy-eggs", name: "Fresh Farm Table Eggs", category: "Daily Dairy & Bakery", unit: "1 Crate (30 Eggs)", price: 0, inStock: true, emoji: "🥚" },
      { id: "dy-peak-milk", name: "Peak Full Cream Instant Milk Powder", category: "Daily Dairy & Bakery", unit: "400g Refill", price: 0, inStock: true, emoji: "🥛" },
      { id: "dy-hollandia", name: "Hollandia Evaporated / Drinking Yoghurt", category: "Daily Dairy & Bakery", unit: "1 Litre Pack", price: 0, inStock: true, emoji: "🧃" },
      { id: "dy-fresh-milk", name: "Chilled Whole Fresh Milk", category: "Daily Dairy & Bakery", unit: "1 Litre Bottle", price: 0, inStock: true, emoji: "🥛" },
      { id: "dy-butter", name: "Salted Table Butter", category: "Daily Dairy & Bakery", unit: "250g Tub", price: 0, inStock: true, emoji: "🧈" },
      { id: "dy-bread", name: "Fresh Family Sliced White/Wheat Bread", category: "Daily Dairy & Bakery", unit: "800g Loaf", price: 0, inStock: true, emoji: "🍞" },
      { id: "dy-curd", name: "Fresh Plain Dahi / Greek Yogurt", category: "Daily Dairy & Bakery", unit: "500g Tub", price: 0, inStock: true, emoji: "🥣" },

      // Kids Toys & Essentials
      { id: "toy-blocks", name: "100-Piece Creative Building Blocks Set", category: "Kids Toys & Essentials", unit: "1 Box Set", price: 0, inStock: true, emoji: "🧱" },
      { id: "toy-rc-car", name: "High-Speed Remote Control Racing Car", category: "Kids Toys & Essentials", unit: "1 Box", price: 0, inStock: true, emoji: "🏎️" },
      { id: "toy-puzzle", name: "Wooden Alphabet & Number Learning Puzzle", category: "Kids Toys & Essentials", unit: "1 Board", price: 0, inStock: true, emoji: "🧩" },
      { id: "toy-teddy", name: "Soft Cuddly Plush Teddy Bear", category: "Kids Toys & Essentials", unit: "1 Piece (35cm)", price: 0, inStock: true, emoji: "🧸" },
      { id: "toy-football", name: "Kids Size-4 Training Football", category: "Kids Toys & Essentials", unit: "1 Ball", price: 0, inStock: true, emoji: "⚽" },
      { id: "toy-art-kit", name: "68-Piece Kids Crayons & Coloring Art Kit", category: "Kids Toys & Essentials", unit: "1 Carry Case", price: 0, inStock: true, emoji: "🎨" }
    ];

    let products = [];
    let cart = JSON.parse(localStorage.getItem("zenova_fresh_cart") || "[]");
    let selectedCategory = "ALL";
    let searchQuery = "";
    let currentUser = null;
    let isAdmin = false;

    const formatNGN = (amount) => "₦" + Number(amount || 0).toLocaleString("en-NG");

    // Listen to Products Collection in Firestore (Falls back to STARTER_CATALOG before first seed)
    onSnapshot(collection(db, "products"), (snapshot) => {
      if (snapshot.empty) {
        products = [...STARTER_CATALOG];
      } else {
        products = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
      }
      renderProducts();
      renderAdminProducts();
    }, () => {
      products = [...STARTER_CATALOG];
      renderProducts();
      renderAdminProducts();
    });

    // Listen to Orders Collection (Admin View)
    onSnapshot(query(collection(db, "orders"), orderBy("createdAt", "desc")), (snapshot) => {
      const orders = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
      renderAdminOrders(orders);
    });

    // Render Storefront Grid
    function renderProducts() {
      const grid = document.getElementById("productGrid");
      const filtered = products.filter(p => {
        const matchCat = selectedCategory === "ALL" || p.category === selectedCategory;
        const matchSearch = p.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
                            p.category.toLowerCase().includes(searchQuery.toLowerCase());
        return matchCat && matchSearch;
      });

      document.getElementById("productCountBadge").textContent = `${filtered.length} items available`;

      grid.innerHTML = filtered.map(p => {
        const hasPrice = Number(p.price) > 0;
        const canOrder = p.inStock && hasPrice;
        return `
          <div class="bg-white rounded-2xl border border-slate-200 p-4 flex flex-col justify-between shadow-xs hover:shadow-md transition">
            <div>
              <div class="flex items-center justify-between mb-2">
                <span class="text-2xl">${p.emoji || "🛒"}</span>
                <span class="text-[10px] font-bold px-2 py-0.5 rounded-full ${p.inStock ? 'bg-emerald-50 text-emerald-700' : 'bg-rose-50 text-rose-700'}">
                  ${p.inStock ? 'In Stock' : 'Out of Stock'}
                </span>
              </div>
              <span class="text-[10px] font-semibold uppercase tracking-wide text-slate-400">${p.category}</span>
              <h3 class="font-bold text-sm text-slate-900 mt-0.5 line-clamp-2">${p.name}</h3>
              <p class="text-xs text-slate-500 mt-0.5">${p.unit}</p>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between gap-2">
              <span class="font-extrabold text-sm ${hasPrice ? 'text-slate-900' : 'text-amber-600 text-xs'}">
                ${hasPrice ? formatNGN(p.price) : 'Price Coming Soon'}
              </span>
              <button onclick="window.addToCart('${p.id}')" ${!canOrder ? 'disabled' : ''}
                class="px-3 py-1.5 rounded-xl text-xs font-bold transition ${canOrder ? 'bg-[#0B192C] hover:bg-emerald-600 text-white' : 'bg-slate-100 text-slate-400 cursor-not-allowed'}">
                ${canOrder ? '+ Add' : 'Unavailable'}
              </button>
            </div>
          </div>
        `;
      }).join("");
    }

    // Cart Operations
    window.addToCart = (id) => {
      const prod = products.find(p => p.id === id);
      if (!prod || !prod.inStock || Number(prod.price) <= 0) return;
      const existing = cart.find(c => c.id === id);
      if (existing) existing.qty += 1;
      else cart.push({ id: prod.id, name: prod.name, price: Number(prod.price), unit: prod.unit, qty: 1 });
      saveCart();
    };

    window.updateCartQty = (id, delta) => {
      const idx = cart.findIndex(c => c.id === id);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      saveCart();
    };

    function saveCart() {
      localStorage.setItem("zenova_fresh_cart", JSON.stringify(cart));
      const count = cart.reduce((sum, i) => sum + i.qty, 0);
      document.getElementById("cartCount").textContent = count;
      renderCartModal();
    }

    function renderCartModal() {
      const list = document.getElementById("cartItemsList");
      const total = cart.reduce((sum, i) => sum + (i.price * i.qty), 0);
      document.getElementById("cartTotalDisplay").textContent = formatNGN(total);

      if (cart.length === 0) {
        list.innerHTML = `<p class="text-center text-slate-400 text-sm py-12">Your basket is empty. Add fresh essentials to begin.</p>`;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex items-center justify-between bg-slate-50 p-3 rounded-xl border border-slate-200">
          <div>
            <p class="font-bold text-xs text-slate-900">${item.name}</p>
            <p class="text-[11px] text-slate-500">${item.unit} • ${formatNGN(item.price)} each</p>
          </div>
          <div class="flex items-center gap-2">
            <button onclick="window.updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded-lg bg-slate-200 font-bold text-xs">-</button>
            <span class="text-xs font-extrabold w-4 text-center">${item.qty}</span>
            <button onclick="window.updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded-lg bg-emerald-600 text-white font-bold text-xs">+</button>
          </div>
        </div>
      `).join("");
    }

    // Checkout & Triple Payment Processing
    document.getElementById("paymentMethod").addEventListener("change", (e) => {
      document.getElementById("bankTransferBox").classList.toggle("hidden", e.target.value !== "bank_transfer");
    });

    document.getElementById("placeOrderBtn").addEventListener("click", async () => {
      if (cart.length === 0) return alert("Your cart is empty.");
      const name = document.getElementById("custName").value.trim();
      const email = document.getElementById("custEmail").value.trim();
      const phone = document.getElementById("custPhone").value.trim();
      const address = document.getElementById("custAddress").value.trim();
      const method = document.getElementById("paymentMethod").value;

      if (!name || !email || !phone || !address) {
        return alert("Please enter your full name, email, WhatsApp phone, and Lagos delivery address.");
      }

      const totalAmount = cart.reduce((sum, i) => sum + (i.price * i.qty), 0);
      const txRef = "ZF-" + Date.now();

      const saveOrderToFirestore = async (paymentStatus, reference, extraInfo = "") => {
        await addDoc(collection(db, "orders"), {
          orderRef: txRef,
          customerName: name,
          customerEmail: email,
          customerPhone: phone,
          deliveryAddress: address,
          items: cart,
          totalNGN: totalAmount,
          paymentMethod: method,
          paymentReference: reference,
          senderNote: extraInfo,
          status: paymentStatus,
          createdAt: serverTimestamp()
        });
        cart = [];
        saveCart();
        document.getElementById("cartModal").classList.add("hidden");
        alert(`Order ${txRef} submitted! Status: ${paymentStatus}. Thank you for shopping with Zenova Fresh.`);
      };

      if (method === "paystack") {
        const paystack = new PaystackPop();
        paystack.newTransaction({
          key: PAYSTACK_PUBLIC_KEY,
          email: email,
          amount: totalAmount * 100, // Paystack expects kobo
          currency: "NGN",
          reference: txRef,
          onSuccess: async (transaction) => {
            await saveOrderToFirestore("PAID (Paystack)", transaction.reference);
          },
          onCancel: () => alert("Paystack payment cancelled.")
        });
      } else if (method === "flutterwave") {
        FlutterwaveCheckout({
          public_key: FLUTTERWAVE_PUBLIC_KEY,
          tx_ref: txRef,
          amount: totalAmount,
          currency: "NGN",
          payment_options: "card, banktransfer, ussd",
          customer: { email, phone_number: phone, name },
          customizations: {
            title: "Zenova Fresh",
            description: "Instant essentials, absolute freshness."
          },
          callback: async (response) => {
            if (response.status === "successful" || response.status === "completed") {
              await saveOrderToFirestore("PAID (Flutterwave)", String(response.transaction_id));
            }
          }
        });
      } else if (method === "bank_transfer") {
        const sender = document.getElementById("transferSenderName").value.trim();
        if (!sender) return alert("Please enter the Sender Name or Bank Session ID for your transfer.");
        await saveOrderToFirestore("PENDING BANK VERIFICATION", txRef, sender);
      }
    });

    // Admin Panel Functions (Seed, Set Custom Prices, Verify Orders)
    document.getElementById("seedCatalogBtn").addEventListener("click", async () => {
      if (!isAdmin) return alert("Admin sign-in required.");
      for (const item of STARTER_CATALOG) {
        await setDoc(doc(db, "products", item.id), item, { merge: true });
      }
      alert("All 48 Indian, Nigerian, Fresh Produce, Dairy & Toy items have been seeded to Firestore! Set your prices below.");
    });

    document.getElementById("addProductForm").addEventListener("submit", async (e) => {
      e.preventDefault();
      if (!isAdmin) return alert("Admin sign-in required.");
      const name = document.getElementById("newProdName").value.trim();
      const category = document.getElementById("newProdCat").value;
      const unit = document.getElementById("newProdUnit").value.trim();
      const price = Number(document.getElementById("newProdPrice").value);
      const id = "custom-" + Date.now();
      await setDoc(doc(db, "products", id), { id, name, category, unit, price, inStock: true, emoji: "🛍️" });
      e.target.reset();
    });

    function renderAdminProducts() {
      const tbody = document.getElementById("adminProductRows");
      tbody.innerHTML = products.map(p => `
        <tr>
          <td class="p-3 font-bold text-slate-900">${p.emoji || "🛒"} ${p.name}</td>
          <td class="p-3 text-slate-600">${p.category}</td>
          <td class="p-3 text-slate-600">${p.unit}</td>
          <td class="p-3">
            <input id="price-${p.id}" type="number" min="0" value="${p.price}" class="w-28 px-2 py-1 border rounded-lg font-bold text-slate-900" />
          </td>
          <td class="p-3">
            <select id="stock-${p.id}" class="px-2 py-1 border rounded-lg">
              <option value="true" ${p.inStock ? 'selected' : ''}>In Stock</option>
              <option value="false" ${!p.inStock ? 'selected' : ''}>Out of Stock</option>
            </select>
          </td>
          <td class="p-3 flex gap-1.5">
            <button onclick="window.saveProductEdit('${p.id}')" class="px-3 py-1 bg-emerald-600 text-white rounded-lg font-bold">Save</button>
            <button onclick="window.deleteProduct('${p.id}')" class="px-2 py-1 bg-rose-100 text-rose-700 rounded-lg font-bold">Del</button>
          </td>
        </tr>
      `).join("");
    }

    window.saveProductEdit = async (id) => {
      const newPrice = Number(document.getElementById(`price-${id}`).value);
      const inStock = document.getElementById(`stock-${id}`).value === "true";
      await setDoc(doc(db, "products", id), { price: newPrice, inStock }, { merge: true });
      alert("Price & stock updated live!");
    };

    window.deleteProduct = async (id) => {
      if (confirm("Delete this item from catalog?")) await deleteDoc(doc(db, "products", id));
    };

    function renderAdminOrders(orders) {
      const tbody = document.getElementById("adminOrderRows");
      tbody.innerHTML = orders.map(o => `
        <tr>
          <td class="p-3 font-mono font-bold">${o.orderRef}</td>
          <td class="p-3"><strong>${o.customerName}</strong> (${o.customerPhone})<br/><span class="text-slate-500">${o.deliveryAddress}</span></td>
          <td class="p-3">${(o.items || []).map(i => `${i.qty}x ${i.name}`).join(", ")}</td>
          <td class="p-3 font-extrabold text-emerald-700">${formatNGN(o.totalNGN)}</td>
          <td class="p-3 uppercase">${o.paymentMethod}<br/><span class="text-slate-500">${o.paymentReference} ${o.senderNote ? '(' + o.senderNote + ')' : ''}</span></td>
          <td class="p-3 font-bold">${o.status}</td>
          <td class="p-3">
            <button onclick="window.markOrderDispatched('${o.id}')" class="px-3 py-1 bg-[#0B192C] text-amber-400 rounded-lg font-bold">Verify & Dispatch</button>
          </td>
        </tr>
      `).join("");
    }

    window.markOrderDispatched = async (docId) => {
      await updateDoc(doc(db, "orders", docId), { status: "VERIFIED & OUT FOR DELIVERY" });
    };

    // UI Navigation & Auth Listeners
    document.querySelectorAll(".cat-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".cat-btn").forEach(b => {
          b.classList.remove("bg-amber-400", "text-slate-950");
          b.classList.add("bg-slate-800", "text-slate-200");
        });
        btn.classList.remove("bg-slate-800", "text-slate-200");
        btn.classList.add("bg-amber-400", "text-slate-950");
        selectedCategory = btn.dataset.cat;
        document.getElementById("activeCategoryTitle").textContent = selectedCategory === "ALL" ? "All Fresh & Pantry Essentials" : selectedCategory;
        renderProducts();
      });
    });

    document.getElementById("searchInput").addEventListener("input", (e) => {
      searchQuery = e.target.value;
      renderProducts();
    });

    document.getElementById("cartBtn").addEventListener("click", () => document.getElementById("cartModal").classList.remove("hidden"));
    document.getElementById("closeCartBtn").addEventListener("click", () => document.getElementById("cartModal").classList.add("hidden"));
    document.getElementById("authBtn").addEventListener("click", () => {
      if (currentUser) signOut(auth);
      else document.getElementById("authModal").classList.remove("hidden");
    });
    document.getElementById("closeAuthBtn").addEventListener("click", () => document.getElementById("authModal").classList.add("hidden"));

    document.getElementById("adminToggleBtn").addEventListener("click", () => {
      document.getElementById("storefrontView").classList.add("hidden");
      document.getElementById("adminView").classList.remove("hidden");
    });
    document.getElementById("backToStoreBtn").addEventListener("click", () => {
      document.getElementById("adminView").classList.add("hidden");
      document.getElementById("storefrontView").classList.remove("hidden");
    });

    document.getElementById("emailSignInBtn").addEventListener("click", async () => {
      const email = document.getElementById("loginEmail").value.trim();
      const pass = document.getElementById("loginPassword").value;
      try {
        await signInWithEmailAndPassword(auth, email, pass);
        document.getElementById("authModal").classList.add("hidden");
      } catch (err) { alert(err.message); }
    });

    document.getElementById("emailSignUpBtn").addEventListener("click", async () => {
      const email = document.getElementById("loginEmail").value.trim();
      const pass = document.getElementById("loginPassword").value;
      try {
        await createUserWithEmailAndPassword(auth, email, pass);
        document.getElementById("authModal").classList.add("hidden");
      } catch (err) { alert(err.message); }
    });

    onAuthStateChanged(auth, (user) => {
      currentUser = user;
      isAdmin = !!(user && ADMIN_EMAILS.includes(user.email.toLowerCase()));
      document.getElementById("authBtn").textContent = user ? "Sign Out" : "Sign In";
      document.getElementById("adminToggleBtn").classList.toggle("hidden", !isAdmin);
    });

    saveCart();
  </script>
</body>
</html>
