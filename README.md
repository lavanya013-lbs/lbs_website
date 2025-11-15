# LBS - Modern E-Commerce Website

A modern, responsive e-commerce website built with React and Vite. Features product browsing, detailed product views, and a fully functional shopping cart with state management.

## Features

- 🛍️ **Product Browsing**: Browse through a curated collection of products with beautiful card layouts
- 📱 **Responsive Design**: Fully responsive UI that works seamlessly on all devices
- 🛒 **Shopping Cart**: Add, remove, and update quantities with persistent cart storage
- 🎨 **Modern UI**: Clean, modern design with smooth animations and transitions
- 🔄 **State Management**: React Context API for efficient cart state management
- 💾 **Local Storage**: Cart data persists across browser sessions

## Tech Stack

- **React 18** - UI library
- **React Router** - Client-side routing
- **Vite** - Build tool and dev server
- **CSS3** - Modern styling with CSS variables and responsive design

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The production build will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
lbs/
├── src/
│   ├── components/       # Reusable components
│   │   ├── Navbar.jsx
│   │   └── ProductCard.jsx
│   ├── context/          # React Context for state management
│   │   └── CartContext.jsx
│   ├── pages/            # Page components
│   │   ├── Home.jsx
│   │   ├── Products.jsx
│   │   ├── ProductDetail.jsx
│   │   └── Cart.jsx
│   ├── data/             # Product data
│   │   └── products.js
│   ├── App.jsx           # Main app component
│   ├── main.jsx          # Entry point
│   └── index.css         # Global styles
├── index.html
├── package.json
└── vite.config.js
```

## Features in Detail

### Product Listing
- Grid layout with product cards
- Product images, names, prices, and ratings
- Responsive design that adapts to screen size

### Product Detail Page
- Large product image
- Detailed product information
- Quantity selector
- Add to cart functionality

### Shopping Cart
- View all cart items
- Update item quantities
- Remove items
- Calculate subtotal and shipping
- Free shipping on orders over $100
- Persistent cart using localStorage

### Navigation
- Responsive navigation bar
- Cart icon with item count badge
- Mobile-friendly hamburger menu

## Customization

### Adding Products

Edit `src/data/products.js` to add or modify products. Each product should have:
- `id`: Unique identifier
- `name`: Product name
- `price`: Product price (number)
- `image`: Image URL
- `description`: Product description
- `category`: Product category
- `inStock`: Boolean for stock status
- `rating`: Rating value (0-5)

### Styling

The app uses CSS variables defined in `src/index.css`. You can customize colors, spacing, and other design tokens by modifying these variables.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.

