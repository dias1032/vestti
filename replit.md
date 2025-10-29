# Vestti Marketplace

## Overview

Vestti is a social marketplace platform built with Next.js 15, enabling users to buy and sell products in a modern e-commerce environment. The platform features a feed-based social experience where buyers can follow stores, view posts, and interact with sellers through integrated messaging. The application uses Supabase for backend services (authentication, database, storage) and integrates MercadoPago for payment processing with marketplace fee splitting.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: Next.js 15 with App Router  
**Recent Migration**: Project migrated from Vercel to Replit (October 2025)
- Updated Supabase server client for Next.js 15 async cookies() API
- Resolved file casing conflicts (Header.tsx/header.tsx, Footer.tsx/footer.tsx)
- Configured dev and production servers for port 5000 with 0.0.0.0 binding
- Server Components by default for optimal performance
- Client Components (`"use client"`) for interactive features
- TypeScript for type safety
- Tailwind CSS v4 with custom design tokens

**UI Components**: Radix UI primitives with shadcn/ui styling
- Consistent design system using CSS variables for theming
- Dark mode support via next-themes
- Mobile-first responsive design with dedicated mobile navigation

**State Management**:
- React Context API for cart state (`CartProvider`)
- Local storage persistence for unauthenticated users
- Database sync for authenticated users
- Real-time updates via Supabase subscriptions

**Routing Strategy**:
- App Router with file-based routing
- Protected routes via middleware
- Server-side redirects for authentication flows
- Legacy HTML files (cart.html, login.html, etc.) appear to be deprecated in favor of Next.js routes

### Backend Architecture

**Authentication**: Supabase Auth with SSR support
- Server-side session management via cookies
- Middleware updates sessions on each request
- Role-based access control (buyer, seller, admin)
- Custom server/client Supabase clients for different contexts

**API Routes**: Next.js API routes (implied by `/api/` references)
- `/api/criar-pagamento` - MercadoPago payment preference creation
- `/api/send-onesignal-email` - Email notifications
- `/api/user/update-preferences` - User settings persistence
- Server Actions for secure operations (e.g., `get-mercadopago-key.ts`)

**Database Schema** (Supabase/PostgreSQL):
Key tables include:
- `profiles` - Extended user data
- `products` - Product catalog with categories and stores
- `stores` - Seller stores with verification status
- `orders` & `order_items` - Transaction records
- `messages` - Direct messaging between users
- `store_posts` - Social feed content
- `store_followers` - Store following relationships
- `wishlists` - Product wishlist functionality
- `cart_items` - Shopping cart persistence
- `financial_transactions` - Marketplace revenue tracking
- `notifications` - User notifications
- `banners` - Homepage carousel content

**Real-time Features**:
- Supabase Realtime subscriptions for chat messages
- Live notification updates
- Order status changes

### External Dependencies

**Payment Processing**: MercadoPago
- SDK loaded via CDN (`https://sdk.mercadopago.com/js/v2`)
- Public key fetched via Server Action to avoid client-side exposure
- Marketplace fee calculation (percentage-based on seller plan)
- Webhook handling for payment status updates
- Support for credit card, PIX, and boleto payments

**Email Service**: OneSignal (implied by `/api/send-onesignal-email`)
- Support ticket notifications
- Order confirmations
- Transactional emails

**Image Hosting**: Supabase Storage
- Product images
- User avatars
- Store logos and banners

**Analytics**: Vercel Analytics
- Built-in performance monitoring

**Date Formatting**: date-fns with pt-BR locale
- Relative timestamps ("2 hours ago")
- Consistent date formatting across the platform

**Key Third-party Libraries**:
- React Hook Form with Zod validation
- Embla Carousel for image galleries
- Lucide React for icons
- cmdk for command palette functionality
- Class Variance Authority for component variants

**Deployment**: Vercel
- Automatic deployments from repository
- Edge runtime support
- Environment variable management
- Synced with v0.app for design iterations