# RestoPulse — Complete Updated Master Operations, Packaging & Business Guide (Dec 2026)

**Platform Version:** 4.2.0 (Cloud POS, Neon PostgreSQL Full Sync, Split/Merge Tables & PWA Native Store Packaging)  
**Live Production URL:** `https://restopulse.restopulse-cloud.workers.dev`  
**Staff Login URL:** `https://restopulse.restopulse-cloud.workers.dev/login`  
**Repository Path:** `c:\Users\ManikandanSoundar\OneDrive - Adeahub\Personal Work\spotlight-biriyani-full-kit\spotlight-biriyani`  

---

## 1. Quick Start: Live URLs & Developer Console Controls

| Screen / Portal | URL Path | Purpose |
| :--- | :--- | :--- |
| **Brand Showcase / Diner Site** | `/` | Customer-facing menu, Swiggy/Zomato links, WhatsApp order modal & branch map |
| **Generic Staff Login Gateway** | `/login` | Clean multi-tenant dropdown (`-- Select Restaurant / Tenant --`); zero hardcoded/visible passwords; `autoComplete="off"` enabled |
| **Counter & Floor Billing POS** | `/app/billing` | High-speed billing, Split Bill, Merge Table, Today's Deg Tracker, Dynamic UPI QR, WhatsApp receipts & ESC/POS 58mm/80mm print |
| **Captain Tableside POS** | `/app/captain` | Mobile thumb-friendly waiter terminal for table ordering & KOT dispatch |
| **Stock & Deg Inventory** | `/app/stock` | Raw material inventory, auto-depletion, wastage tracking & daily Deg batch |
| **Developer Super-Admin Console** | `/app/developer` | Configure per-tenant passwords/PINs, module toggles, branches, and **License Mode (`Annual Subscription` vs `One-Time Sale (Frozen)`)** |

### Managing Passwords & PINs Per Tenant (`/app/developer`)
- All hardcoded demo password hints were removed from `/login`.
- To view or change any restaurant's credentials:
  1. Sign into `/app/developer`.
  2. Click **Configure Features** on any tenant card.
  3. Under **Client Profile & Login Passwords**, edit **Owner Email/Password**, **Cashier PIN**, and **Kitchen PIN**, then click **Save Client Profile & Passwords**.

---

## 2. Billing POS Features (Laptop, Tablet & Mobile)

### Device-Adaptive Layout
- **Laptop & PC (Desktop):** Side-by-side layout with Dish Grid on left, Cart & Payment Summary on right, top search bar (`Quick find dish`) positioned neatly between `+ Custom Item` and `Sound`.
- **Smartphones (`< 768px`):** Clean top switcher (`Dishes` vs `Bill`), floating bottom bar (`Items Selected · ₹Total · Pay >`), full-width search bar, and spacious full-width WhatsApp customer mobile input.
- **Clean Dish Cards:** Removed inline deg badges and `⏎ ADD +/-` overlays so every dish title and price stays unobstructed.

### Split Bill & Merge Table (Dine-In)
- **Split Bill:** When items are in the cart, click **Split Bill** (next to `Clear all`) to calculate equal per-guest shares (`2x`, `3x`, `4x`, `5x`) and print.
- **Merge Table:** When an occupied dine-in table is active, click **Merge Table** to pull items from another occupied table into the current table session and automatically vacate the merged source table.

### WhatsApp Receipt Dispatch
- Uses a fixed single browser window (`restopulse_whatsapp`) instead of `_blank`, preventing duplicate WhatsApp Web tabs and session lockouts.
- Automatically copies the formatted bill text to the system clipboard on every send.

---

## 3. Cloud Sync Architecture (Neon PostgreSQL + Offline-First)

Every critical business dataset is stored in **Neon PostgreSQL** with multi-tenant isolation (`tenantId` + `branchId`) while keeping `localStorage` as an instant offline-first buffer (to avoid burning Neon free-tier network transfer quota):

| Dataset | Neon PostgreSQL Sync | Browser Cache | Multi-Tenant Isolated |
| :--- | :--- | :--- | :--- |
| **Bills & Line Items (`Sale`, `SaleLine`)** | Yes (`pushSalesToCloud` on every bill) | Yes | Yes (`tenantId`, `branchId`) |
| **Menu Items & Prices (`Item`)** | Yes (`pullDishesFromCloud`, Dev Console) | Yes | Yes (`tenantId`) |
| **Today's Deg Capacity & Split** | Yes (`PlatformConfig` key `deg_capacity_<tenantId>`) | Yes | Yes (`tenantId`, `branchId`) |
| **Dine-in Tables (`tables`)** | Yes (`PlatformConfig` key `tables_<tenantId>`) | Yes | Yes (`tenantId`) |
| **Kitchen KDS Orders (`kdsOrders`)** | Yes (`PlatformConfig` key `kds_<tenantId>`) | Yes | Yes (`tenantId`) |
| **Stock & Inventory (`stock`, `moves`)** | Yes (`PlatformConfig` key `stock_<tenantId>`) | Yes | Yes (`tenantId`) |

---

## 4. Packaging Native Android `.apk` & Windows `.msix` via PWABuilder (₹0 Cost)

RestoPulse includes a production PWA (`manifest.json` + offline-first Service Worker `sw.js`). Using Microsoft's free **PWABuilder**, you can generate native installers with zero code changes:

### Step-by-Step: Generate Signed Android `.apk`
1. Open **[https://www.pwabuilder.com/](https://www.pwabuilder.com/)** in Chrome (do not click Chrome's "Install app" on pwabuilder.com itself).
2. Enter `https://restopulse.restopulse-cloud.workers.dev/login` and click **Start**.
3. Click **Package For Stores** → under **Android (Google Play)**, click **Generate Package**.
4. Scroll down inside the **Google Play Store Package Options** popup: select **Signing key: `New`** (keep country code `IN` or `US`), then click **Download Package**.
5. Chrome downloads a `.zip` file to your **Downloads** folder. Right-click it → **Extract All...**.
6. **CRITICAL — Signing Key Backup:** Keep **`signing-key-info.txt`** and the **`.keystore`** file inside a safe backup folder on your PC/Google Drive if you ever publish updates to Google Play later.
7. **CRITICAL — How to Install `.apk`:** Never double-click an `.apk` file on Windows (Windows only opens Android `.apk` files in code editors). Send the signed **`.apk`** to the shop owner's Android phone/tablet via WhatsApp and tap it on the phone to install (`-unsigned.apk` will fail on Android — always send the signed `.apk`).

### Step-by-Step: Install on Windows PC from `RestoPulse.zip`
1. On PWABuilder → **Package For Stores** → under **Microsoft Store (Windows)** click **Generate Package** and download **`RestoPulse.zip`**.
2. Open **`Downloads\RestoPulse.zip`** and click **Extract all** at the top of File Explorer (never run files directly inside the unextracted zip!).
3. Open the extracted **`RestoPulse`** folder — right-click **`install.ps1`** → click **Run with PowerShell** (follow any Windows prompt/certificate install to sideload **`RestoPulse.sideload.msix`**).
4. **Fastest Alternative on Any Shop's Windows PC (No Zip Needed):** Open `https://restopulse.restopulse-cloud.workers.dev/login` in Chrome or Microsoft Edge → click the **Install RestoPulse (`+`)** button in the right side of the address bar → creates an instant desktop icon & standalone app window in 2 seconds with zero sideload certificates needed!

### Direct Mobile Browser Install
- **Android Mobile Chrome:** Visit `https://restopulse.restopulse-cloud.workers.dev/login`, refresh once so `sw.js` activates, tap `⋮` (top-right menu) → **Install app** (or **Add to Home screen**).

---

## 5. Updating a Client's Google Business Profile Website Link

When onboarding a shop that already has an old link on Google Maps/Search (e.g., replacing a temporary GitHub link with RestoPulse):
1. Sign into the Google account managing their **Google Business Profile**.
2. Search their restaurant name on Google Search or Maps → click **Edit profile** → **Contact**.
3. Replace the **Website** field with `https://restopulse.restopulse-cloud.workers.dev/` (or their tenant link).
4. Click **Save** (Google usually publishes the change within minutes to 24 hours).

---

## 6. Sales Playbook: AnnamPOS Comparison, "Live Shop" Objection & One-Time Sales

### AnnamPOS (~₹7,000/yr) vs. RestoPulse
| Feature | AnnamPOS (~₹7,000/yr) | RestoPulse |
| :--- | :--- | :--- |
| Fast Counter Billing + KOT/KDS | Yes | **Yes** |
| Dine-in Split Bill & Merge Table | Yes | **Yes** |
| Stock / Inventory Tracking | Yes | **Yes** |
| Hardware Setup | Windows PC / Android setup | **Zero-hardware — runs on any existing phone, tablet, or PC** |
| Swiggy/Zomato Commission & True Profit Audit | Basic reporting | **Real-time deduction & true profit per bill** |
| Biriyani / Daily Deg Batch Countdown | No | **Yes (160 plates batch, live depletion)** |
| WhatsApp Digital Receipts + Dynamic UPI QR | Extra / Add-on | **Built-in free (Zero SMS cost)** |

### Handling *"Is your software running live in any shop?"*
- Offer a **14-day to 30-day Free Live Pilot** to 1–2 friendly local shops (such as Spot Light Biriyani) in exchange for using them as your live demo shop and testimonial.
- Once even 1 shop bills daily, show real recent orders on your phone during pitches.

### Handling *"One-Time Investment / One-Time Sale"* Requests
In `/app/developer` → **Client Profile & Login Passwords**, you can mark any client as **`💎 One-Time Sale (Frozen)`** and record their exact license terms in `licenseNote`.

| Plan Model | Pricing Suggestion | What Is Included | Updates & Support Rule |
| :--- | :--- | :--- | :--- |
| **🔄 Annual Subscription** *(Recommended)* | ₹7,000 – ₹9,000 / year | Full Cloud POS, Neon DB hosting, ongoing updates & WhatsApp support | All new features & bug fixes included while active |
| **💎 One-Time Sale (Frozen)** | ₹15,000 – ₹25,000 once | Current version + initial menu setup + 3 months onboarding support | **Frozen version — no future feature updates included.** Free support ends after 90 days; optional ₹2,500–₹3,500/yr AMC covers cloud DB hosting & upgrades after Year 1 |

---

## 7. Developer Deployment & GitHub Token Refresh SOP

1. **Make changes & verify build:**
   ```powershell
   npm run build
   ```
2. **Commit & push to `main`** (Cloudflare Workers auto-deploys from `main`):
   ```powershell
   git add -A
   git commit -m "your commit message"
   git push origin main
   ```
3. **If GitHub push says `Invalid username or token`:**
   - Go to `https://github.com/settings/tokens` → **Generate new token (classic)** → Note: `RestoPulse`, Expiration: **No expiration** (or 90 days), check **`repo`** → **Generate token** → use the new `ghp_...` token to push.
