# PCPAL.LK (Private) Limited — Online Market & Repair Center

Official website for **PCPAL.LK (Private) Limited** (**Tangalle** & **Ambalantota**).

## Features Included
- **Online Market Storefront**: Filterable catalog for Laptops, Desktops & POS, Computer Parts, CCTV & Security Systems, and Network & Wi-Fi Systems (priced in LKR).
- **Shopping Cart, Checkout & Pro-Forma Quotes**: Persistent cart, Tangalle/Ambalantota free pickup or courier delivery, printable receipts & quotes, and instant WhatsApp order formatting.
- **Custom PC Builder**: Live CPU/Motherboard socket & DDR4/DDR5 RAM compatibility checks, wattage estimation, and one-click add-to-cart.
- **CCTV System Estimator**: Calculates camera kits (2MP / 5MP ColorVu / 4K IP PoE), DVR/NVR channels, SkyHawk storage, and Tangalle/Ambalantota installation.
- **Certified Repair Center & Live Tracker**: Service showcase for Laptop, Desktop, CCTV & Network repairs, online repair booking (generates `PCP-REP-XXXX` ticket IDs), and 5-stage live ticket tracking.

## Quick Customization
Open `js/data.js` to update:
- `company.whatsappNumber`, phone numbers, and exact street addresses for Tangalle & Ambalantota.
- Product catalog (`products`), prices, stock counts, and warranty notes.
- Custom PC parts (`pcBuilder`) and repair center info (`repairPillars`).

## Preview Locally on Windows
Open `index.html` directly in your browser, or run the included PowerShell server:
```powershell
powershell -ExecutionPolicy Bypass -File .\start-server.ps1
```
Then visit `http://localhost:8080`.
