<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
  <title>FiiND • Zero‑to‑Legend Implementation Plan</title>
  <!-- Bootstrap 5 + Icons + Fonts -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300..800&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #6366f1;
      --primary-dark: #4f46e5;
      --secondary: #ec489a;
      --success: #10b981;
      --warning: #f59e0b;
      --dark: #0f172a;
      --light: #f8fafc;
      --gray: #64748b;
    }
    body {
      font-family: 'Inter', sans-serif;
      background: #f1f5f9;
      scroll-behavior: smooth;
    }
    .hero {
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 100%);
      color: white;
      padding: 4rem 0;
      margin-bottom: 2rem;
    }
    .hero h1 {
      font-weight: 800;
      font-size: 3rem;
    }
    .hero .badge {
      background: var(--primary);
      font-size: 0.8rem;
    }
    .card-milestone {
      border-left: 4px solid var(--primary);
      transition: all 0.2s ease;
    }
    .card-milestone:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(0,0,0,0.1);
    }
    .progress-bar-custom {
      background: var(--primary);
    }
    .checklist-item {
      list-style: none;
      padding-left: 0;
    }
    .checklist-item li {
      padding: 0.4rem 0;
      border-bottom: 1px solid #e2e8f0;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .checklist-item li i {
      width: 24px;
      color: var(--primary);
    }
    .folder-tree {
      background: #1e293b;
      color: #e2e8f0;
      padding: 1rem;
      border-radius: 12px;
      font-family: 'Courier New', monospace;
      font-size: 0.85rem;
      overflow-x: auto;
    }
    .phase-badge {
      background: var(--primary);
      color: white;
      font-size: 0.7rem;
      font-weight: 600;
      padding: 0.2rem 0.6rem;
      border-radius: 20px;
      display: inline-block;
      margin-bottom: 0.5rem;
    }
    .accordion-button:not(.collapsed) {
      background-color: rgba(99, 102, 241, 0.1);
      color: var(--primary);
    }
    footer {
      background: #0f172a;
      color: #94a3b8;
      padding: 2rem 0;
      margin-top: 3rem;
    }
  </style>
</head>
<body>

<!-- Hero -->
<section class="hero text-center">
  <div class="container">
    <span class="badge mb-3">🚀 RESTART · SELLER FIRST · BEST PRACTICES</span>
    <h1 class="display-4 fw-bold">FiiND Marketplace<br>Zero‑to‑Legend Implementation Plan</h1>
    <p class="lead mt-3">From `mkdir` to production — seller‑side first, buyer‑side second, <br> every feature tested, no shortcuts.</p>
    <div class="mt-4 d-flex justify-content-center gap-3 flex-wrap">
      <div class="badge bg-success p-2">✅ Seller → Buyer order</div>
      <div class="badge bg-primary p-2">📁 Best‑practice structure</div>
      <div class="badge bg-warning text-dark p-2">🧪 Test after each step</div>
      <div class="badge bg-info p-2">📦 20 sellers + products pre‑loaded</div>
    </div>
  </div>
</section>

<!-- Main content -->
<div class="container mb-5">
  <!-- Progress Overview -->
  <div class="row mb-4">
    <div class="col-md-12">
      <div class="card shadow-sm">
        <div class="card-body">
          <h5><i class="fas fa-chart-line text-primary me-2"></i>Overall progress</h5>
          <div class="progress" style="height: 12px;">
            <div id="globalProgress" class="progress-bar progress-bar-custom" style="width: 0%;" role="progressbar"></div>
          </div>
          <small class="text-muted">Use checkboxes below to track your journey – progress updates automatically.</small>
        </div>
      </div>
    </div>
  </div>

  <!-- Navigation Tabs -->
  <ul class="nav nav-tabs mb-4" id="planTab" role="tablist">
    <li class="nav-item" role="presentation">
      <button class="nav-link active" id="foundation-tab" data-bs-toggle="tab" data-bs-target="#foundation" type="button" role="tab">🏗️ 1. Foundation</button>
    </li>
    <li class="nav-item" role="presentation">
      <button class="nav-link" id="sellers-tab" data-bs-toggle="tab" data-bs-target="#sellers" type="button" role="tab">🛒 2. Seller Development</button>
    </li>
    <li class="nav-item" role="presentation">
      <button class="nav-link" id="buyers-tab" data-bs-toggle="tab" data-bs-target="#buyers" type="button" role="tab">🔍 3. Buyer Development</button>
    </li>
    <li class="nav-item" role="presentation">
      <button class="nav-link" id="advanced-tab" data-bs-toggle="tab" data-bs-target="#advanced" type="button" role="tab">⚡ 4. Advanced & Launch</button>
    </li>
  </ul>

  <div class="tab-content">
    <!-- ================== FOUNDATION ================== -->
    <div class="tab-pane fade show active" id="foundation" role="tabpanel">
      <div class="card shadow-sm mb-4">
        <div class="card-header bg-white fw-bold">📁 Directory Structure & Environment Setup</div>
        <div class="card-body">
          <div class="row">
            <div class="col-md-6">
              <h6><i class="fas fa-server me-2 text-primary"></i>Backend (Node.js + Express)</h6>
              <div class="folder-tree">
                <pre style="margin:0; background:transparent; color:#e2e8f0;">
FiiND-backend/
├── .env
├── .gitignore
├── package.json
├── server.js
├── src/
│   ├── config/          (database, env, constants)
│   ├── models/          (PostgreSQL models)
│   ├── controllers/     (business logic)
│   ├── routes/          (API endpoints)
│   ├── middleware/      (auth, validation, error)
│   ├── services/        (email, upload, websocket)
│   ├── utils/           (helpers, jwt, responses)
│   ├── validators/      (express-validator schemas)
│   └── jobs/            (cron, background tasks)
├── migrations/          (DB versioning)
├── seeds/               (20 sellers + products)
└── tests/               (unit + integration)
                </pre>
              </div>
            </div>
            <div class="col-md-6">
              <h6><i class="fab fa-flutter me-2 text-primary"></i>Frontend (Flutter + Riverpod)</h6>
              <div class="folder-tree">
                <pre style="margin:0; background:transparent; color:#e2e8f0;">
FiiND-mobile/
├── lib/
│   ├── core/            (themes, constants, routes)
│   ├── data/            (repositories, models, API)
│   ├── domain/          (entities, usecases)
│   ├── presentation/    (screens, widgets, providers)
│   ├── services/        (auth, location, storage)
│   └── utils/           (helpers, extensions)
├── assets/              (fonts, images)
├── test/                (unit, widget tests)
└── integration_test/    (e2e)
                </pre>
              </div>
            </div>
          </div>
          <hr>
          <h6 class="mt-3">⚙️ Environment & Best Practices</h6>
          <ul class="checklist-item">
            <li><i class="fas fa-check-circle text-success"></i>Node.js 20 LTS + npm workspaces (optional)</li>
            <li><i class="fas fa-check-circle text-success"></i>PostgreSQL 16 – use connection pool, read replicas later</li>
            <li><i class="fas fa-check-circle text-success"></i>ESLint + Prettier (backend), Flutter analyze (frontend)</li>
            <li><i class="fas fa-check-circle text-success"></i>Environment variables: PORT, DB_URL, JWT_SECRET, etc.</li>
            <li><i class="fas fa-check-circle text-success"></i>Git flow: main → develop → feature branches, conventional commits</li>
            <li><i class="fas fa-check-circle text-success"></i>Docker compose for local Postgres + Redis (cache later)</li>
          </ul>
          <div class="form-check mt-3">
            <input class="form-check-input task-check" type="checkbox" data-category="foundation" data-point="1">
            <label class="form-check-label fw-semibold">✅ Foundation step completed – folders created, DB running, linting active</label>
          </div>
        </div>
      </div>

      <div class="card shadow-sm">
        <div class="card-header bg-white fw-bold">🗃️ Database Schema (Seller‑First focus)</div>
        <div class="card-body">
          <p><strong>Core tables (simplified for v1):</strong> users, seller_details, products, product_analytics, saved_items, follows, shares, chats, messages.</p>
          <pre class="bg-light p-3 rounded" style="font-size:0.8rem;">
-- users (common for buyers & sellers)
id UUID PK, email, phone, username, first_name, last_name, password_hash,
is_buyer, is_seller, seller_approved, gold_tick, profile_completed, ...

-- seller_details (only for sellers)
user_id FK, business_name, business_address, national_id_number, ...

-- products
id, user_id FK, title, description, price, category, condition, images (JSONB),
stock, status, views, clicks, location_name, latitude, longitude

-- product_analytics (daily rollup)
product_id, date, views, clicks

-- saved_items (favorites)
user_id, product_id, created_at

-- follows
follower_id, followee_id, source, created_at

-- shares
user_id, product_id, share_token, platform, click_count

-- chats & messages (WebSocket ready)
conversations, messages, conversation_participants
          </pre>
          <div class="form-check mt-2">
            <input class="form-check-input task-check" type="checkbox" data-category="foundation" data-point="2">
            <label class="form-check-label fw-semibold">✅ Database schema migrated & seeded with 20 sellers (emails, shops, products)</label>
          </div>
        </div>
      </div>
    </div>

    <!-- ================== SELLER DEVELOPMENT ================== -->
    <div class="tab-pane fade" id="sellers" role="tabpanel">
      <div class="alert alert-info">
        <i class="fas fa-lightbulb"></i> <strong>Seller‑first strategy</strong> – we build the seller side completely (auth, shop, listings, analytics) and populate <strong>20 fake sellers</strong> with 5–10 products each. This gives the buyer side real data to consume.
      </div>

      <!-- Seller Milestones accordion -->
      <div class="accordion" id="sellerAccordion">
        <!-- Milestone S1 -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#s1">
              📌 S1: Seller Authentication & Profile (backend + frontend)
            </button>
          </h2>
          <div id="s1" class="accordion-collapse collapse show" data-bs-parent="#sellerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: POST /api/v1/auth/register/seller (email, phone, password, business details, ID docs) – store pending approval</li>
                <li><i class="far fa-square"></i> Backend: POST /api/v1/auth/login (username/email + password) – return JWT + seller_approved flag</li>
                <li><i class="far fa-square"></i> Backend: Admin approval flow (admin marks seller_approved = true + optionally gold_tick)</li>
                <li><i class="far fa-square"></i> Frontend (Flutter): RegisterSellerScreen, LoginScreen (seller mode), splash → seller home if approved</li>
                <li><i class="far fa-square"></i> Create seed script: 20 sellers with valid emails, phone numbers, and approved = true</li>
                <li><i class="far fa-square"></i> <strong>Tested:</strong> register, login, admin approval, JWT protected seller routes.</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="seller" data-point="s1"><label>✔ S1 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- S2: Shop & Location Management -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#s2">
              📌 S2: Shop Profile & Seller Locations
            </button>
          </h2>
          <div id="s2" class="accordion-collapse collapse" data-bs-parent="#sellerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: GET/PUT /api/v1/sellers/shop (shop_name, logo, description, contact)</li>
                <li><i class="far fa-square"></i> Backend: CRUD /api/v1/sellers/locations (physical table / mall spots with lat/lng)</li>
                <li><i class="far fa-square"></i> Frontend: SellerShopScreen (edit shop), SellerLocationsScreen (add/remove primary location)</li>
                <li><i class="far fa-square"></i> Seed additional location data for the 20 sellers (assign realistic malls/coordinates in Harare).</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="seller" data-point="s2"><label>✔ S2 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- S3: Product Listings (full CRUD) -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#s3">
              📌 S3: Product Management (Create, Read, Update, Delete)
            </button>
          </h2>
          <div id="s3" class="accordion-collapse collapse" data-bs-parent="#sellerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: POST /api/v1/products (title, price, category, images, stock, condition, location_id)</li>
                <li><i class="far fa-square"></i> Backend: GET /api/v1/sellers/listings (paginated, filter by status)</li>
                <li><i class="far fa-square"></i> Backend: PUT /api/v1/products/:id/status (active / sold / out_of_stock)</li>
                <li><i class="far fa-square"></i> Frontend: SellerAddProductScreen (image picker, location selector, price input)</li>
                <li><i class="far fa-square"></i> Frontend: SellerListingsScreen (grid view, edit, delete, mark as sold)</li>
                <li><i class="far fa-square"></i> Seed at least 100 products in total across the 20 sellers (10 categories: electronics, fashion, furniture…).</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="seller" data-point="s3"><label>✔ S3 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- S4: Analytics & Tracking (views/clicks) -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#s4">
              📌 S4: Seller Analytics (views, clicks, conversion)
            </button>
          </h2>
          <div id="s4" class="accordion-collapse collapse" data-bs-parent="#sellerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: POST /api/v1/track/view (increment product views, store daily rollup)</li>
                <li><i class="far fa-square"></i> Backend: GET /api/v1/sellers/analytics (product performance, 7‑day trends)</li>
                <li><i class="far fa-square"></i> Frontend: SellerDashboardScreen with charts (views, clicks, top products)</li>
                <li><i class="far fa-square"></i> Write a script to simulate 200 random product views/clicks to populate analytics.</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="seller" data-point="s4"><label>✔ S4 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- S5: Seller Chat (WebSocket) -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#s5">
              📌 S5: Real‑time Chat for Sellers (receive messages)
            </button>
          </h2>
          <div id="s5" class="accordion-collapse collapse" data-bs-parent="#sellerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: WebSocket server (ws library) – authenticate via JWT, store messages in PostgreSQL.</li>
                <li><i class="far fa-square"></i> Backend: REST endpoints to fetch conversations + messages, mark as read.</li>
                <li><i class="far fa-square"></i> Frontend (seller part): ChatListScreen, ChatDetailScreen (send/receive text, images later).</li>
                <li><i class="far fa-square"></i> Since buyers are not built yet, test using Postman or a mock buyer client.</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="seller" data-point="s5"><label>✔ S5 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
      </div>
      <div class="mt-3 text-center">
        <div class="badge bg-success p-2">✅ When S1‑S5 are done, the seller side is fully functional and populated with real data. Now we move to buyer development.</div>
      </div>
    </div>

    <!-- ================== BUYER DEVELOPMENT ================== -->
    <div class="tab-pane fade" id="buyers" role="tabpanel">
      <div class="alert alert-success">
        <i class="fas fa-check-circle"></i> Seller side is ready – 20 sellers, 100+ products, locations, analytics, chat. Now we build the buyer experience to consume all this data.
      </div>

      <div class="accordion" id="buyerAccordion">
        <!-- B1: Buyer Auth & Profile -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button" type="button" data-bs-toggle="collapse" data-bs-target="#b1">
              📌 B1: Buyer Registration & Profile
            </button>
          </h2>
          <div id="b1" class="accordion-collapse collapse show" data-bs-parent="#buyerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: /auth/register/buyer (email, phone, password) – email verification optional at start</li>
                <li><i class="far fa-square"></i> Frontend: BuyerRegisterScreen & BuyerLoginScreen</li>
                <li><i class="far fa-square"></i> Backend: /auth/profile (GET, PUT) – buyers can update name, address, city</li>
                <li><i class="far fa-square"></i> Test with 10 new buyer accounts (you can also use real phones for OTP later).</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="buyer" data-point="b1"><label>✔ B1 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- B2: Product Discovery – search, filters, local listings -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#b2">
              📌 B2: Product Discovery (Search, Filters, Map View)
            </button>
          </h2>
          <div id="b2" class="accordion-collapse collapse" data-bs-parent="#buyerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: GET /api/v1/search/products (full‑text + category/price/condition/location filters)</li>
                <li><i class="far fa-square"></i> Backend: GET /api/v1/listings/local?lat=&lng=&radius= (distance inside SQL)</li>
                <li><i class="far fa-square"></i> Frontend: BuyerHomeScreen with “Near you” section, category chips, search bar.</li>
                <li><i class="far fa-square"></i> Frontend: SearchResultScreen with sort (price, distance) and filter bottom sheet.</li>
                <li><i class="far fa-square"></i> Test by searching for “iPhone” or “shoes” using the seeded products.</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="buyer" data-point="b2"><label>✔ B2 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- B3: Product Details, Save, Like, Share, Follow -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#b3">
              📌 B3: Engagement – Like, Save, Follow, Share
            </button>
          </h2>
          <div id="b3" class="accordion-collapse collapse" data-bs-parent="#buyerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: POST /users/saved-items, DELETE, GET saved items</li>
                <li><i class="far fa-square"></i> Backend: POST /products/:id/like (toggle), GET like status</li>
                <li><i class="far fa-square"></i> Backend: POST /users/follow/:sellerId (follow/unfollow seller)</li>
                <li><i class="far fa-square"></i> Backend: GET /sellers/:id/products (list all products from a seller) – used in seller profile</li>
                <li><i class="far fa-square"></i> Frontend: ProductDetailScreen with like button, “Save” icon, follow seller button, share product (use share plugin).</li>
                <li><i class="far fa-square"></i> Test: a buyer likes 5 products, follows 3 sellers, saved items appear in “My favourites”.</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="buyer" data-point="b3"><label>✔ B3 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- B4: Buyer Chat (initiate + real‑time) -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#b4">
              📌 B4: Buyer → Seller Real‑Time Chat
            </button>
          </h2>
          <div id="b4" class="accordion-collapse collapse" data-bs-parent="#buyerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: POST /chats (create conversation from product detail or seller profile)</li>
                <li><i class="far fa-square"></i> Backend: WebSocket already implemented – buyer connects with token, sends messages to seller</li>
                <li><i class="far fa-square"></i> Frontend: Chat button on product detail & seller profile → navigate to ChatDetailScreen.</li>
                <li><i class="far fa-square"></i> Test: buyer sends “Hello, is this still available?” to a seller, seller receives push (if seller frontend open).</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="buyer" data-point="b4"><label>✔ B4 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <!-- B5: Activity Feed & Trends -->
        <div class="accordion-item">
          <h2 class="accordion-header">
            <button class="accordion-button collapsed" type="button" data-bs-toggle="collapse" data-bs-target="#b5">
              📌 B5: Trending, Recommended, Activity Feed
            </button>
          </h2>
          <div id="b5" class="accordion-collapse collapse" data-bs-parent="#buyerAccordion">
            <div class="accordion-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Backend: GET /buyer/trending (products with most views/likes in last 7 days)</li>
                <li><i class="far fa-square"></i> Backend: GET /buyer/recommended (based on saved categories / followed sellers)</li>
                <li><i class="far fa-square"></i> Frontend: Home screen tabs – “For You”, “Trending”, “Following” (products from followed sellers).</li>
                <li><i class="far fa-square"></i> Test: after following a seller, new products appear in Following feed.</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="buyer" data-point="b5"><label>✔ B5 completed</label></div></li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ================== ADVANCED & LAUNCH ================== -->
    <div class="tab-pane fade" id="advanced" role="tabpanel">
      <div class="row">
        <div class="col-md-6">
          <div class="card shadow-sm mb-4">
            <div class="card-header bg-white fw-bold">⚙️ Performance & DevOps</div>
            <div class="card-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Redis caching for trending products & user sessions</li>
                <li><i class="far fa-square"></i> Elasticsearch for lightning‑fast search (replaces ILIKE queries)</li>
                <li><i class="far fa-square"></i> Cloudinary or S3 for product images (uploaded via Flutter)</li>
                <li><i class="far fa-square"></i> CI/CD: GitHub Actions – on push to main, run tests, build Flutter, deploy backend to DigitalOcean droplet</li>
                <li><i class="far fa-square"></i> Monitoring: Sentry for errors, Prometheus + Grafana basics</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="adv" data-point="adv1"><label>✔ Performance layer ready</label></div></li>
              </ul>
            </div>
          </div>
        </div>
        <div class="col-md-6">
          <div class="card shadow-sm mb-4">
            <div class="card-header bg-white fw-bold">🛡️ Security & Compliance</div>
            <div class="card-body">
              <ul class="checklist-item">
                <li><i class="far fa-square"></i> Rate limiting on API (express-rate-limit)</li>
                <li><i class="far fa-square"></i> Helmet.js, CORS properly configured</li>
                <li><i class="far fa-square"></i> Input sanitization + parameterized queries (SQL injection safe)</li>
                <li><i class="far fa-square"></i> JWT refresh token rotation</li>
                <li><i class="far fa-square"></i> Basic GDPR: account deletion endpoint, privacy policy</li>
                <li><div class="form-check"><input class="form-check-input task-check" data-category="adv" data-point="adv2"><label>✔ Security checklist done</label></div></li>
              </ul>
            </div>
          </div>
        </div>
      </div>
      <div class="card shadow-sm">
        <div class="card-header bg-white fw-bold">🚀 Launch Plan (10 weeks after ground zero)</div>
        <div class="card-body">
          <div class="row text-center">
            <div class="col">Week 1-2: Foundation + Seller auth ✔️</div>
            <div class="col">Week 3-4: Seller products + analytics → 20 sellers seeded</div>
            <div class="col">Week 5-6: Buyer discovery + likes/follows</div>
            <div class="col">Week 7-8: Chat + real‑time, performance tweaks</div>
            <div class="col">Week 9-10: Beta with 50 real users, bug fixes, store submission</div>
          </div>
          <div class="mt-3">
            <label class="fw-semibold">✅ Final launch criteria:</label>
            <ul class="mt-2">
              <li><i class="fas fa-check-circle text-success"></i> All critical seller flows work (create product, receive order enquiry)</li>
              <li><i class="fas fa-check-circle text-success"></i> Buyer can search, save, chat, follow, share</li>
              <li><i class="fas fa-check-circle text-success"></i> No major crashes – crash‑free rate > 99.5%</li>
              <li><i class="fas fa-check-circle text-success"></i> Response times < 400ms for 90% of requests</li>
            </ul>
          </div>
          <div class="form-check mt-3">
            <input class="form-check-input task-check" data-category="adv" data-point="launch">
            <label class="form-check-label fw-bold">🏆 Project official launch – live on Play Store & App Store</label>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Daily development checklist style -->
  <div class="card mt-4 shadow-sm">
    <div class="card-header bg-white fw-bold">📅 Daily Workflow (how to use this plan)</div>
    <div class="card-body">
      <ol>
        <li>Pick ONE milestone from the tabs above (e.g., “S3: Product Management”).</li>
        <li>Implement both backend endpoints and the corresponding Flutter UI in the same day.</li>
        <li>Test manually (via Postman + Flutter hot reload) – ensure everything works before moving to next item.</li>
        <li>Check the checkbox and the global progress will automatically update.</li>
        <li>When a full phase (seller / buyer) is 100% checked, run the seeders to refresh data and do a regression test.</li>
      </ol>
      <p class="text-muted small mt-2"><i class="fas fa-lightbulb"></i> Pro tip: use <code>git commit</code> after every working checkbox. Keep a `CHANGELOG.md`.</p>
    </div>
  </div>
</div>

<footer class="text-center">
  <div class="container">
    <p class="mb-0">FiiND Implementation Plan – “If you can see it in your head, you can hold it in your hand.”</p>
    <p class="small">Build with ❤️ using Node.js, Flutter, PostgreSQL – seller first, buyer second, no shortcuts.</p>
  </div>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0-alpha1/dist/js/bootstrap.bundle.min.js"></script>
<script>
  // Automatically calculate overall progress based on checkboxes
  function updateGlobalProgress() {
    const allChecks = document.querySelectorAll('.task-check');
    const total = allChecks.length;
    const checked = Array.from(allChecks).filter(chk => chk.checked).length;
    const percent = total === 0 ? 0 : Math.round((checked / total) * 100);
    const progressBar = document.getElementById('globalProgress');
    if (progressBar) progressBar.style.width = percent + '%';
  }

  // Attach event listeners to all dynamic and existing checkboxes
  function bindCheckboxEvents() {
    document.querySelectorAll('.task-check').forEach(checkbox => {
      checkbox.removeEventListener('change', updateGlobalProgress);
      checkbox.addEventListener('change', updateGlobalProgress);
    });
  }

  // Observe for dynamically added checkboxes (accordion can load later)
  const observer = new MutationObserver(() => {
    bindCheckboxEvents();
    updateGlobalProgress();
  });
  observer.observe(document.body, { childList: true, subtree: true });

  // initial
  bindCheckboxEvents();
  updateGlobalProgress();
</script>
</body>
</html>
```