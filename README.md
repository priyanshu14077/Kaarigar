# Kaarigar Frontend

A modern Next.js frontend application for the Kaarigar artisan marketplace platform.

## Features

### 🎨 User Interface

- **Responsive Design** - Mobile-first approach with Tailwind CSS
- **Multi-language Support** - 7 languages (Hindi, English, Bangla, Kannada, Punjabi, Tamil, Gujarati)
- **Dark/Light Mode** - Theme switching capability
- **Accessibility** - WCAG compliant components

### 🔐 Authentication

- **Firebase Auth** - Secure authentication with email/password and social login
- **Role-based Access** - Artisan, Buyer, and Admin user roles
- **Protected Routes** - Route protection based on authentication status

### 🛒 E-commerce Features

- **Product Catalog** - Browse and search products with advanced filtering
- **Shopping Cart** - Persistent cart with real-time updates
- **Checkout Process** - Stripe-powered secure payment processing
- **Order Management** - Track orders and manage order history

### 🤖 AI Integration

- **Smart Search** - AI-powered product search and recommendations
- **Image Upload** - Drag-and-drop image upload with AI processing
- **Auto-translation** - Real-time content translation
- **Content Moderation** - AI-powered inappropriate content detection

### 📱 Progressive Web App

- **Offline Support** - Service worker for offline functionality
- **Push Notifications** - Real-time notifications for orders and updates
- **App-like Experience** - Native app-like interface

## Technology Stack

- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: Zustand
- **Data Fetching**: TanStack Query (React Query)
- **Forms**: React Hook Form with Zod validation
- **Authentication**: Firebase Auth
- **Payments**: Stripe Elements
- **Internationalization**: react-i18next
- **Animations**: Framer Motion
- **Icons**: Lucide React

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── auth/              # Authentication pages
│   ├── marketplace/       # Marketplace pages
│   ├── artisans/          # Artisan pages
│   ├── profile/           # User profile pages
│   └── dashboard/         # Dashboard pages
├── components/            # Reusable UI components
│   ├── ui/               # Base UI components
│   ├── forms/            # Form components
│   ├── layout/           # Layout components
│   └── features/         # Feature-specific components
├── lib/                  # Utility libraries
│   ├── firebase.ts       # Firebase configuration
│   ├── api.ts           # API client
│   ├── i18n.ts          # Internationalization
│   └── utils.ts         # Utility functions
├── store/                # Zustand stores
│   ├── auth.ts          # Authentication state
│   ├── cart.ts          # Shopping cart state
│   └── ui.ts            # UI state
├── hooks/                # Custom React hooks
├── types/                # TypeScript type definitions
└── styles/               # Global styles
```

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- Firebase project
- Stripe account

### Installation

1. **Clone and install dependencies**

```bash
cd frontend
npm install
```

2. **Environment Setup**

```bash
cp env.local.example .env.local
# Edit .env.local with your configuration
```

3. **Start Development Server**

```bash
npm run dev
```

4. **Open in Browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Environment Variables

Create a `.env.local` file with the following variables:

```env
# Firebase Configuration
NEXT_PUBLIC_FIREBASE_API_KEY=your-firebase-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789:web:abcdef123456

# Backend API
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_API_BASE_URL=http://localhost:3001/api

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key

# Google Cloud
NEXT_PUBLIC_GOOGLE_CLOUD_PROJECT_ID=your-project-id
NEXT_PUBLIC_GOOGLE_VISION_API_KEY=your-vision-api-key
NEXT_PUBLIC_GEMINI_PRO_API_KEY=your-gemini-api-key

# App Configuration
NEXT_PUBLIC_APP_NAME=Kaarigar
NEXT_PUBLIC_APP_DESCRIPTION=Global Artisan Marketplace
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

## Key Features Implementation

### Authentication Flow

```typescript
// Firebase authentication with role-based access
const { user, login, logout, isAuthenticated } = useAuthStore();

// Protected routes
if (!isAuthenticated) {
  return <LoginPage />;
}
```

### Multi-language Support

```typescript
// Language switching
const { t, i18n } = useTranslation();

// Change language
i18n.changeLanguage("hi"); // Switch to Hindi
```

### State Management

```typescript
// Zustand stores for global state
const { items, addItem, removeItem } = useCartStore();
const { user, setUser } = useAuthStore();
```

### API Integration

```typescript
// TanStack Query for data fetching
const { data: products, isLoading } = useQuery({
  queryKey: ["products"],
  queryFn: () => api.get("/products").then((res) => res.data),
});
```

## Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server

# Code Quality
npm run lint         # Run ESLint
npm run type-check   # Run TypeScript checks
npm run test         # Run tests (when implemented)

# Analysis
npm run analyze      # Analyze bundle size
```

## Deployment

### Vercel (Recommended)

1. Connect your GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Google Cloud Platform

```bash
# Build the application
npm run build

# Deploy to Google Cloud Run
gcloud run deploy kaarigar-frontend \
  --source . \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

### Docker

```bash
# Build Docker image
docker build -t kaarigar-frontend .

# Run container
docker run -p 3000:3000 kaarigar-frontend
```

## Performance Optimization

### Image Optimization

- Next.js Image component with automatic optimization
- WebP format support with fallbacks
- Lazy loading for better performance

### Code Splitting

- Automatic code splitting with Next.js
- Dynamic imports for heavy components
- Route-based splitting

### Caching

- Static generation for product pages
- Incremental Static Regeneration (ISR)
- API response caching with TanStack Query

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For support and questions:

- Create an issue in the repository
- Contact the development team
- Check the documentation wiki
