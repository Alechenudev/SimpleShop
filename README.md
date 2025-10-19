# E-commerce Website

A modern, responsive e-commerce application built with React, TypeScript, and Tailwind CSS.

## Features

### ✅ Product Browsing
- Grid layout displaying product cards with images, names, prices, and descriptions
- Responsive design (1-4 columns based on screen size)
- Product categories and stock status badges
- Hover effects and smooth transitions

### ✅ Shopping Cart
- Sidebar cart with real-time updates
- Add/remove items and adjust quantities
- Persistent cart storage (localStorage)
- Visual cart badge showing item count
- Smooth animations and transitions

### ✅ Search & Filtering
- Real-time product search by name and description
- Category filtering dropdown
- Results counter
- Empty state handling

### ✅ Checkout Process
- Two-step checkout flow:
  1. Shipping information form
  2. Payment details form
- Order summary sidebar with itemized breakdown
- Tax and shipping calculations
- Order confirmation page with order number
- Form validation

### ✅ Responsive Design
- Mobile-first approach
- Optimized for desktop, tablet, and mobile devices
- Sticky header and cart
- Touch-friendly interactions

## Tech Stack

- **Framework**: React 18 with TypeScript
- **Routing**: React Router v6
- **Styling**: Tailwind CSS with shadcn/ui components
- **State Management**: React Context API
- **Build Tool**: Vite
- **Icons**: Lucide React

## Project Structure

```
src/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── ProductCard.tsx  # Individual product display
│   ├── ProductGrid.tsx  # Main product listing with filters
│   ├── CartSidebar.tsx  # Shopping cart sidebar
│   ├── Checkout.tsx     # Checkout flow
│   └── home.tsx         # Home page wrapper
├── contexts/
│   └── CartContext.tsx  # Cart state management
├── data/
│   └── products.ts      # Mock product data
├── types/
│   └── product.ts       # TypeScript interfaces
└── App.tsx              # Main app with routing
```

## Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Features in Detail

### Cart Management
- Persistent cart using localStorage
- Real-time price calculations
- Quantity controls with +/- buttons
- Remove items functionality
- Empty cart state

### Product Filtering
- Search across product names and descriptions
- Filter by category (Electronics, Accessories, Footwear, Home, Fitness)
- Dynamic results count
- Smooth filtering without page reload

### Checkout Flow
1. **Shipping Information**: Collect customer details and delivery address
2. **Payment Details**: Secure payment form (simulated)
3. **Order Confirmation**: Display order number and summary

### Design Highlights
- Modern, clean UI with consistent spacing
- Professional color scheme using shadcn/ui design tokens
- Smooth hover effects and transitions
- Accessible form controls
- Toast notifications for user feedback
- Loading states and empty states

## Mock Data

The application includes 12 sample products across 5 categories:
- Electronics (5 products)
- Accessories (3 products)
- Footwear (1 product)
- Home (2 products)
- Fitness (2 products)

Products include realistic images from Unsplash and varied price points ($24.99 - $299.99).