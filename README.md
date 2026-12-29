# Shopping Cart

A small, browser-based shopping cart project built as a front-end practice exercise. The page displays a catalog of laptop products and lets users manage a cart in a Persian, right-to-left interface.

Live demo: https://shopping-card-eta.vercel.app/

## Features

- Browse a catalog of laptop products with descriptions and prices.
- Add products to the cart, change quantities, or remove individual items.
- View the cart total and clear the cart.
- Keep cart contents between page reloads using the browser's `localStorage`.
- Use a Persian (RTL) interface with responsive styling.

## Built With

- HTML
- CSS
- Vanilla JavaScript
- [Boxicons](https://boxicons.com/) for icons

## Getting Started

No package installation or build step is required. Clone the repository and serve its root directory with any static web server. For example, with Python:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## Project Structure

```text
.
├── index.html        # Store page and cart markup
├── css/
│   ├── input.css     # CSS source
│   └── styles.css    # Styles used by the page
├── js/
│   └── app.js        # Product catalog and cart behavior
├── images/           # Store and product images
└── fonts/            # Font assets
```

## Notes

This is a front-end demo. Cart data is stored only in the current browser; there is no backend, user account, or payment integration. The checkout button is part of the interface and does not process an order.
