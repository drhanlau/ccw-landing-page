# ProHardware - E-Commerce Landing Page

A modern, responsive landing page for a hardware e-commerce store built with HTML, CSS, and vanilla JavaScript.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations and transitions
- **Interactive Elements**:
  - Shopping cart functionality with visual feedback
  - Newsletter subscription form
  - Smooth scroll navigation
  - Mobile hamburger menu
  - Product "Add to Cart" buttons with notifications
  - Scroll reveal animations
- **Performance Optimized**: Lightweight with no external dependencies
- **Accessibility**: Semantic HTML and ARIA labels for better accessibility

## Structure

```
ccw-landing-page/
├── index.html       # Main HTML structure
├── styles.css       # CSS styling and responsive design
├── script.js        # JavaScript for interactivity
└── README.md        # Documentation
```

## Sections

1. **Header/Navigation**: Fixed navigation bar with logo, menu links, search, and cart
2. **Hero Section**: Eye-catching hero with CTA buttons and key statistics
3. **Features**: Four key features highlighting store benefits
4. **Categories**: Six product categories with hover effects
5. **Featured Products**: Product cards with badges, ratings, and prices
6. **Newsletter**: Email subscription section
7. **Footer**: Links, contact information, and social media

## Getting Started

Simply open `index.html` in a web browser to view the landing page.

```bash
# If you have Python installed, you can run a local server:
python -m http.server 8000

# Or with Node.js:
npx serve
```

Then navigate to `http://localhost:8000` in your browser.

## Customization

### Colors

Edit the CSS custom properties in `styles.css`:

```css
:root {
    --primary-color: #ff6b35;
    --secondary-color: #1e293b;
    /* ... other colors */
}
```

### Content

- Update text content in `index.html`
- Replace placeholder icons with real images
- Modify product information and prices

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available under the MIT License.

## Future Enhancements

- Backend integration for real product data
- User authentication and account management
- Real shopping cart with checkout process
- Product search functionality
- Product detail pages
- Customer reviews and ratings
- Payment gateway integration
