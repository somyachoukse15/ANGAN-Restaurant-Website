# ANGAN – Family Restaurant & Dhaba

Official website and customer ordering interface for **ANGAN – Family Restaurant & Dhaba**, Choukse Brother's.

## Features
- Responsive restaurant website with Home, About, Services, Menu and Contact sections.
- Searchable menu grouped by category.
- Add/remove quantities and live cart total.
- Checkout captures customer name, phone, dine-in/takeaway, optional table number and kitchen notes.
- WhatsApp order handoff to the restaurant so a separate phone can receive the order.
- No external food-photo URLs; the visual identity uses local CSS artwork, so broken stock-photo links are avoided.

## Run locally
Open `index.html` in a browser. For a local web server, run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Important ordering note
The current checkout opens WhatsApp with the order pre-filled for the restaurant's first listed contact number (9993609923). The customer must press **Send** in WhatsApp. This is not an automatic order database or payment confirmation system.

For a full multi-device order dashboard, connect Firebase Firestore and add authenticated admin access before using it as a production POS. Never expose Firebase service-account keys or private credentials in this public repository.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select `main` and `/ (root)`, then Save.
4. Wait for the Pages URL to appear.

## Menu
Prices are displayed in Indian rupees and based on the printed menu card. Items marked “Price at restaurant” should be confirmed by staff before ordering. Taxes, availability and final bill are confirmed by the restaurant.

## Brand
- Name: ANGAN – Family Restaurant & Dhaba
- Proprietor branding: Choukse Brother's
- Slogans: “Order from the road, eat when you arrive” and “Ghar jaisa swad, ghar jaisi shuddhata”
- Pure vegetarian restaurant.
