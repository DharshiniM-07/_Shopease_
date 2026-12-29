# ShopEase Final Build Plan

## 1. Project purpose

ShopEase is a React + Vite + Tailwind e-commerce demo for college students buying low-cost stationery and gadgets.

The main goal is to build a fully functional working e-commerce demo. Learning and practising React is also an important goal. The project is for educational and portfolio purposes, not for selling real products.

The project should focus on:

- Functional features
- Responsive design
- Accessibility
- Smooth user experience
- Beginner-friendly code
- A realistic finish within 45 hours

The project is not a real online shop. It does not have a backend, real authentication, real payment processing, live inventory, or real delivery tracking.

---

## 2. Final decisions from the /grill-me session

### Main goal

- Build a working e-commerce demo for college students.
- Use the project to learn and practise React.
- Use it for education and a portfolio.
- Do not build it for real product sales.

### Checkout

- Demo checkout is accepted.
- Checkout does not take real money.
- Checkout does not process real card or UPI payments.
- Guest checkout is allowed.
- A customer should be able to checkout without logging in.
- Checkout can collect address and demo payment-form details.
- Checkout creates a demo order in localStorage.

### Login

- Login is a demo login.
- It is not real authentication.
- Passwords must never be stored.
- Demo login is for showing logged-in UI and protecting Order History.

### Order History

- Order History requires login.
- A logged-in demo user can view purchase history on the same browser.
- Order History includes purchase history and a demo tracking timeline.
- There is no separate Order Tracking page.
- Tracking status is demo data, not real delivery progress.

### Priority

- Search and category filters are the highest-priority feature.
- If time runs out, keep search and category filters working.
- The next priorities are cart, checkout, and Order History.

### Scope

- Original pages: Home, Product List, Product Detail, Cart, Checkout, Login.
- Added page: Order History.
- No separate Order Tracking page.
- No backend.
- JSON file plus localStorage only.

---

## 3. Product brief

ShopEase is an online shopping website that allows customers to browse and purchase products easily.

Target buyers are college students looking for a simple and convenient shopping experience.

Features:

1. Product listing with search and category filters.
2. Shopping cart and demo checkout.
3. Order History with purchase history and demo tracking.

The original brief mentions "secure checkout." In this frontend-only demo, real secure checkout is not possible. The app will demonstrate form validation and fake order creation without storing payment secrets.

---

## 4. Technical plan

### Main tools

- React 19
- Vite
- Tailwind CSS
- React Router
- JavaScript / JSX
- JSON product data
- localStorage

### Beginner-friendly choices

- Use JavaScript/JSX instead of TypeScript for the first build.
- Use React Context for cart, demo auth, and orders.
- Do not use Redux.
- Keep components small and easy to read.
- Build one feature at a time.
- Avoid advanced abstractions until the core app works.

### Data storage

- Product catalog: `src/data/products.json`
- Cart: localStorage
- Demo logged-in user: localStorage
- Demo orders: localStorage
- No database
- No server
- No API

---

## 5. Pages

### Home

- Header/navigation
- Hero section
- Featured products
- Category shortcuts
- Simple welcome/message section

### Product List

- Search box
- Category filter
- Price filter
- Sort option
- Product grid
- Empty result message

This is the highest-priority page.

### Product Detail

- Product image
- Name
- Description
- Price
- Category
- Stock
- Quantity selector
- Add to cart button
- Related products

### Cart

- Cart items
- Quantity controls
- Remove item
- Clear cart
- Subtotal
- Delivery fee
- Total
- Continue shopping
- Go to checkout

### Checkout

- Guest checkout allowed
- Shipping address form
- Contact details
- Demo payment form
- Order summary
- Validation errors
- Place demo order button
- Demo order confirmation

Checkout must clearly say "Demo Checkout."

### Login

- Email input
- Password input
- Validation
- Demo login button
- Demo logout button when logged in
- Explanation that this is demo login, not real authentication

### Order History

- Requires demo login
- List of previous demo orders
- Order date
- Order ID
- Order total
- Order status
- Ordered items
- Shipping address
- Demo tracking timeline
- Optional demo status advancement button
- Empty state when no orders exist

### Not Found

- Simple 404 page
- Link back to Home

---

## 6. Folder structure

```text
shopease/
  public/
    images/
  src/
    assets/
    components/
      layout/
        Header.jsx
        Footer.jsx
        Navbar.jsx
        MobileMenu.jsx
        PageContainer.jsx
      ui/
        Button.jsx
        Input.jsx
        Select.jsx
        Modal.jsx
        EmptyState.jsx
        LoadingSpinner.jsx
      products/
        ProductCard.jsx
        ProductGrid.jsx
        ProductFilters.jsx
        SearchBar.jsx
        CategoryFilter.jsx
        PriceFilter.jsx
      cart/
        CartItem.jsx
        CartSummary.jsx
        QuantityControl.jsx
      checkout/
        CheckoutForm.jsx
        AddressForm.jsx
        PaymentDemoForm.jsx
        OrderSummary.jsx
        OrderConfirmation.jsx
      orders/
        OrderHistoryList.jsx
        OrderCard.jsx
        OrderStatusTimeline.jsx
        OrderItemRow.jsx
      auth/
        LoginForm.jsx
        ProtectedRoute.jsx
      common/
        Breadcrumbs.jsx
        ErrorMessage.jsx
    pages/
      Home.jsx
      ProductList.jsx
      ProductDetail.jsx
      Cart.jsx
      Checkout.jsx
      Login.jsx
      OrderHistory.jsx
      NotFound.jsx
    data/
      products.json
      categories.json
    hooks/
      useLocalStorage.js
      useCart.js
      useOrders.js
    context/
      CartContext.jsx
      AuthContext.jsx
      OrderContext.jsx
    services/
      storage.js
      productService.js
      orderService.js
    utils/
      formatCurrency.js
      calculateTotals.js
      validateCheckout.js
      constants.js
    App.jsx
    main.jsx
    index.css
  project-brief.md
  package.json
  vite.config.js
  index.html
  README.md
```

This structure is modular, but it should not stop the beginner from building simple files first. Components can be combined if that keeps the code understandable.

---

## 7. Component list

### Layout and shared UI

- `Header`
- `Navbar`
- `MobileMenu`
- `Footer`
- `PageContainer`
- `Button`
- `Input`
- `Select`
- `Modal`
- `EmptyState`
- `LoadingSpinner`
- `Breadcrumbs`
- `ErrorMessage`

### Products

- `SearchBar`
- `CategoryFilter`
- `PriceFilter`
- `ProductFilters`
- `ProductCard`
- `ProductGrid`

### Cart

- `CartItem`
- `QuantityControl`
- `CartSummary`
- Cart count badge in `Header`

### Checkout

- `CheckoutForm`
- `AddressForm`
- `PaymentDemoForm`
- `OrderSummary`
- `OrderConfirmation`

### Login

- `LoginForm`
- `ProtectedRoute`

### Order History

- `OrderHistoryList`
- `OrderCard`
- `OrderStatusTimeline`
- `OrderItemRow`

### Pages

- `Home`
- `ProductList`
- `ProductDetail`
- `Cart`
- `Checkout`
- `Login`
- `OrderHistory`
- `NotFound`

---

## 8. Data model

### Product

```js
{
  id: "p-001",
  name: "Gel Pen Set",
  description: "A smooth-writing set for daily notes.",
  price: 49,
  category: "Stationery",
  stock: 25,
  image: "/images/gel-pens.jpg",
  featured: true,
  rating: 4.6
}
```

Rules:

- `id` must be unique.
- `price` is a number in INR.
- `stock` is an integer.
- `category` must match `categories.json`.
- `featured` controls featured products on Home.

### Cart item

```js
{
  productId: "p-001",
  quantity: 2
}
```

Cart items should store product IDs and quantities. The app should join cart items with product JSON when calculating names and totals.

Do not copy product prices into the cart if the catalog can change.

### Demo user

```js
{
  id: "demo-user",
  name: "Student User",
  email: "student@example.com",
  isLoggedIn: true
}
```

For the first prototype:

- Email must look valid.
- Password must have at least 6 characters.
- Password is never stored.
- Login creates a demo user object.
- Login is not real authentication.

### Demo order

```js
{
  id: "ord-20261229-001",
  userId: "demo-user",
  createdAt: "2026-12-29T11:39:22.955+05:30",
  status: "Confirmed",
  statusHistory: [
    {
      status: "Confirmed",
      at: "2026-12-29T11:39:22.955+05:30"
    }
  ],
  items: [
    {
      productId: "p-001",
      name: "Gel Pen Set",
      price: 49,
      quantity: 2
    }
  ],
  shippingAddress: {
    fullName: "Student User",
    phone: "9999999999",
    line1: "College Hostel",
    city: "Chennai",
    state: "Tamil Nadu",
    postalCode: "600001"
  },
  subtotal: 98,
  deliveryFee: 20,
  total: 118,
  paymentMethod: "Demo Card"
}
```

Rules:

- `id` must be unique.
- `statusHistory` records demo tracking changes.
- `items` stores name and price snapshots for old orders.
- `paymentMethod` is only a UI label.
- Never store card number, CVV, UPI PIN, or password.
- `userId` links an order to the demo user.

### Demo statuses

Use:

- `Confirmed`
- `Packed`
- `Shipped`
- `Out for delivery`
- `Delivered`

Checkout creates `Confirmed`.

The Order History page shows the timeline. A clearly labeled "Demo: advance status" button can move the order to the next status. It updates localStorage only.

---

## 9. Build order

The plan uses 15 weeks at 3 hours per week, for 45 hours total.

### Week 1 - Setup and project map

- Install Tailwind CSS and React Router.
- Create folders.
- Create placeholder pages.
- Configure routes.
- Confirm `npm run dev`.
- Confirm `npm run build`.
- Deliverable: all seven pages open through navigation.

### Week 2 - Product data

- Create 20-30 low-cost products.
- Create categories.
- Create `productService.js`.
- Add loading/error handling.
- Deliverable: product JSON loads into the UI.

### Week 3 - Shared UI and Home

- Build `Button`, `Input`, `Select`, `EmptyState`.
- Build `Header`, `Navbar`, `Footer`.
- Build Home hero.
- Build featured products.
- Build category shortcuts.
- Deliverable: responsive Home page.

### Week 4 - Search and category filters

Highest-priority feature.

- Build `SearchBar`.
- Build `CategoryFilter`.
- Build `PriceFilter`.
- Build `ProductGrid`.
- Implement search.
- Implement category filter.
- Implement price filter.
- Implement sorting.
- Test combinations of search/category/price.
- Deliverable: Product List search and category filters work correctly.

### Week 5 - Product Detail

- Build detail layout.
- Show product description, price, stock, and category.
- Add quantity selector.
- Add add-to-cart action.
- Add related products.
- Deliverable: each product URL shows the correct product.

### Week 6 - Cart

- Build `CartContext`.
- Build `useCart`.
- Build `CartItem`.
- Build `QuantityControl`.
- Build `CartSummary`.
- Implement add/remove/update/clear.
- Save cart in localStorage.
- Deliverable: cart survives refresh.

### Week 7 - Demo login

- Build `AuthContext`.
- Build `LoginForm`.
- Build `ProtectedRoute`.
- Validate email.
- Validate password length.
- Never store password.
- Save demo user in localStorage.
- Deliverable: demo login/logout works.

### Week 8 - Checkout form

- Build `CheckoutForm`.
- Build `AddressForm`.
- Build `PaymentDemoForm`.
- Build `OrderSummary`.
- Allow guest checkout.
- Validate required address fields.
- Validate phone and postal code.
- Validate demo payment fields.
- Clearly label checkout as demo.
- Deliverable: checkout form validates.

### Week 9 - Demo order creation

- Build `OrderContext`.
- Build `orderService`.
- Build `useOrders`.
- Create order on checkout submit.
- Save order in localStorage.
- Add item snapshots.
- Add subtotal, delivery fee, and total.
- Add `Confirmed` status.
- Clear cart after successful demo order.
- Show demo confirmation.
- Deliverable: a demo order is created.

### Week 10 - Order History and demo tracking

- Build `OrderHistoryList`.
- Build `OrderCard`.
- Build `OrderStatusTimeline`.
- Build `OrderItemRow`.
- Require demo login to open Order History.
- Show purchase history.
- Show order date, ID, total, items, address, and status.
- Show demo tracking timeline.
- Add optional demo status advancement.
- Deliverable: Order History works with demo tracking.

### Week 11 - Navigation and responsive polish

- Add cart count.
- Add login/logout state.
- Add Order History link.
- Improve mobile menu.
- Test mobile/tablet/desktop layouts.
- Deliverable: navigation is consistent.

### Week 12 - Accessibility and UX

- Add form labels.
- Add keyboard focus states.
- Add alt text.
- Use semantic headings.
- Add empty states.
- Add loading/error states.
- Add accessible form error messages.
- Deliverable: key flows work with keyboard basics.

### Week 13 - Testing and bug fixing

Test:

- Search/category/price combinations
- Cart quantity edge cases
- Cart refresh
- Guest checkout
- Checkout validation
- Demo order creation
- Demo login/logout
- Order History login protection
- Order History display
- Demo status advancement
- localStorage reset
- Invalid localStorage data

Deliverable: a simple test checklist with all cases passing.

### Week 14 - Cleanup and build

- Optimize images.
- Remove unused code.
- Improve simple component structure.
- Avoid unnecessary re-renders.
- Run `npm run build`.
- Run `npm run lint`.
- Fix build/lint errors.
- Deliverable: clean build and lint.

### Week 15 - Final demo and documentation

- Write README setup instructions.
- Explain demo limitations.
- Explain guest checkout.
- Explain demo login.
- Explain demo tracking.
- Create a short demo script.
- Test Home to Product List to Detail to Cart to Guest Checkout to Order History.
- Deliverable: ready-to-present portfolio demo.

---

## 10. Minimum viable product

By Week 10, the app should support:

- Browse products.
- Search products.
- Filter by category.
- Filter by price.
- Sort products.
- Open product details.
- Add/update/remove cart items.
- Save cart in localStorage.
- Demo login/logout.
- Guest checkout.
- Checkout form validation.
- Create a demo order.
- Clear cart after order.
- Require login for Order History.
- View purchase history.
- View demo tracking timeline.
- Advance demo status.

Search and category filters are the most important feature to keep if time runs out.

---

## 11. User flows

### Guest shopping flow

1. Open Home.
2. Browse categories or go to Product List.
3. Search or filter products.
4. Open Product Detail.
5. Add product to cart.
6. Open Cart.
7. Update quantities.
8. Go to Checkout.
9. Complete guest address form.
10. Enter demo payment details.
11. Place demo order.
12. See demo confirmation.

Guest checkout is allowed.

### Demo login flow

1. Open Login.
2. Enter valid email.
3. Enter password with at least 6 characters.
4. Login creates demo user.
5. Password is not stored.
6. Open Order History.

### Order History flow

1. Login with demo login.
2. Open Order History.
3. See previous demo orders.
4. Open order details.
5. See items, address, total, and demo timeline.
6. Optionally advance demo status.

If the user is not logged in, Order History should show a login prompt or redirect to Login.

---

## 12. Limitations

### No real backend

- No server-side account system.
- No database.
- No real order storage.
- No real inventory.
- No real delivery API.

### Demo login

- Login is only a frontend demonstration.
- It does not authenticate against a server.
- It does not create a real account.
- Passwords are never stored.
- A user can edit localStorage.

### Demo checkout

- Checkout does not take real money.
- Checkout does not process real payment.
- Demo payment fields are only for UI practice.
- Card numbers/CVV/UPI PIN must never be stored.
- Real secure checkout requires a backend and payment provider.

### Demo tracking

- Tracking status is fake demo data.
- Status advancement does not come from a courier.
- No real delivery progress is available.
- The UI must clearly say "Demo tracking."

### localStorage

- Data can be deleted by the browser/user.
- Data can be edited by the user.
- Private browsing may clear it.
- Storage is not secure.
- LocalStorage is suitable only for a frontend demo.

### Product catalog

- Product JSON is static.
- There is no admin dashboard.
- Product updates require editing JSON and rebuilding.
- Stock is demo data.

### "Secure checkout"

The original brief says "secure checkout." This plan does not claim real security.

Real secure checkout would require:

- Backend server
- Payment provider
- Server-side payment intent/order creation
- HTTPS
- Secure authentication
- Secret API keys on the server
- Webhooks
- Server-side validation
- Secure database

This project cannot provide those features with JSON and localStorage only.

---

## 13. Risks and mitigation

### Time runs out

Risk:

- The app may not finish all features.

Mitigation:

- Keep search and category filters working first.
- Keep cart working next.
- Freeze advanced features.
- Use simple components.
- Stop at weekly milestones.

### Scope grows too large

Risk:

- Real auth, real payments, admin dashboard, delivery API, or notifications consume the 45 hours.

Mitigation:

- Keep all advanced features for later.
- Use demo login and demo checkout.
- Do not add a backend.

### localStorage errors

Risk:

- Invalid JSON or old storage schema can break the app.

Mitigation:

- Validate parsed JSON.
- Use fallback empty values.
- Add a reset demo data option.
- Version storage keys.

### Demo login confusion

Risk:

- Users may think demo login is real authentication.

Mitigation:

- Label it "Demo Login."
- Explain that it does not authenticate.
- Never store passwords.

### Demo checkout confusion

Risk:

- Users may think checkout takes real money.

Mitigation:

- Label it "Demo Checkout."
- Use fake payment form fields.
- Never store payment secrets.
- Explain limitations in README.

### Demo tracking confusion

Risk:

- Users may think status changes are real delivery updates.

Mitigation:

- Label timeline "Demo tracking."
- Use "Demo: advance status."
- Explain no courier API exists.

### Product images

Risk:

- Copied images may have unclear licenses or large file sizes.

Mitigation:

- Use original/simple placeholders or properly licensed images.
- Optimize image sizes.

### Beginner complexity

Risk:

- Context, hooks, services, routing, and localStorage may be confusing.

Mitigation:

- Build one feature at a time.
- Keep functions small.
- Use simple names.
- Add comments only for non-obvious logic.
- Use one context for one purpose.

---

## 14. Later-phase ideas

These features are not required for the 45-hour MVP:

- Real backend
- Real account authentication
- Payment provider integration
- Server-side order creation
- Real inventory
- Real delivery tracking API
- Admin product dashboard
- Admin order dashboard
- Email notifications
- Wishlist
- Reviews and ratings
- Search suggestions
- Multiple addresses
- Coupons
- Real product sales

---

## 15. Definition of done

The project is complete when:

- All seven pages route correctly.
- Home is responsive.
- Product search works.
- Category filter works.
- Price filter works.
- Product Detail works.
- Cart persists in localStorage.
- Cart totals are correct.
- Guest checkout works.
- Checkout validation works.
- Demo order is created.
- Cart clears after demo order.
- Demo login/logout works.
- Order History requires login.
- Purchase history displays correctly.
- Demo tracking timeline displays.
- Demo status advancement works.
- Responsive layouts work on mobile/tablet/desktop.
- Key flows work with keyboard basics.
- `npm run build` succeeds.
- `npm run lint` succeeds.
- README explains setup and demo limitations.
- Final demo flow works from Home to checkout to Order History.

---

## 16. Final project statement

ShopEase will be a beginner-friendly, frontend-only e-commerce demo for college students. It will focus on a working product catalog, strong search/category filtering, cart, guest demo checkout, demo login, and login-protected Order History with demo tracking.

The project is for learning and portfolio use. It will not sell real products or take real payments. The plan is realistic for 45 hours over 15 weeks because it keeps the scope small, uses localStorage instead of a backend, and treats advanced security/auth/payment/tracking features as later-phase work.
