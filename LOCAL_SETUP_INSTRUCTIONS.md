# Capoeira Club Croydon - Local Development Setup

## Prerequisites

Before you begin, ensure you have the following installed on your local machine:

- **Node.js** (version 22.x or higher) - [Download here](https://nodejs.org/)
- **pnpm** (package manager) - Install with: `npm install -g pnpm`
- **VS Code** (recommended) - [Download here](https://code.visualstudio.com/)

## Setup Instructions

### 1. Extract the Project

Extract the `capoeira-club-croydon-local.zip` file to your desired location.

### 2. Open in VS Code

```bash
cd capoeira-club-croydon
code .
```

### 3. Install Dependencies

```bash
pnpm install
```

### 4. Environment Variables

Create a `.env` file in the root directory. For local development without backend features, you can use these minimal settings:

```env
# Database (optional for frontend-only development)
DATABASE_URL="your_database_connection_string"

# JWT Secret (optional for frontend-only development)
JWT_SECRET="your_jwt_secret_key"

# Other environment variables are optional for local frontend development
```

**Note:** The full backend features (user authentication, database, email notifications) require the Manus platform environment variables. For local development, you can work on the frontend UI without these.

### 5. Run Development Server

```bash
pnpm dev
```

The website will be available at `http://localhost:3000`

## Project Structure

```
capoeira-club-croydon/
├── client/                 # Frontend React application
│   ├── public/            # Static assets (images, fonts)
│   │   └── images/        # All website images
│   └── src/
│       ├── components/    # Reusable UI components
│       ├── pages/         # Page components (Home, About, Classes, etc.)
│       ├── lib/           # Utility functions
│       └── index.css      # Global styles and design tokens
├── server/                # Backend Express application
│   ├── routers.ts        # API routes and tRPC procedures
│   └── db.ts             # Database queries
├── drizzle/              # Database schema and migrations
└── shared/               # Shared types and constants
```

## Key Files to Edit

### Design & Styling
- `client/src/index.css` - Global styles, color palette, typography
- `client/index.html` - HTML head, fonts, meta tags

### Pages
- `client/src/pages/Home.tsx` - Homepage
- `client/src/pages/About.tsx` - About page
- `client/src/pages/Instructor.tsx` - Professora Areia page
- `client/src/pages/Classes.tsx` - Classes page with registration forms
- `client/src/pages/Events.tsx` - Events page
- `client/src/pages/Contact.tsx` - Contact page

### Components
- `client/src/components/Layout.tsx` - Header, footer, navigation
- `client/src/components/InstagramFeed.tsx` - Instagram feed section
- `client/src/components/RegisterInterestDialog.tsx` - Registration form

### Images
- All images are in `client/public/images/`
- User-uploaded photos are in `client/public/images/user_upload/`

## Design System

### Colors
- **Primary (Deep Charcoal):** `#1A1A1A`
- **Secondary (Vibrant Gold):** `#F4B942`
- **Accent (Crimson):** `#DC143C`

### Typography
- **Headings:** Fraunces (serif, bold)
- **Body:** Plus Jakarta Sans (sans-serif)

### Design Philosophy
"Roots & Rhythm" - Combining Afro-Brazilian cultural heritage with modern, professional design.

## Available Scripts

```bash
pnpm dev          # Start development server
pnpm build        # Build for production
pnpm test         # Run tests
pnpm db:push      # Push database schema changes
pnpm format       # Format code with Prettier
```

## Frontend-Only Development

If you want to work on the frontend UI without setting up the backend:

1. Comment out or remove the tRPC/backend calls in the components
2. Focus on styling, layout, and static content
3. All images and static assets will work normally

## Tips for VS Code

### Recommended Extensions
- ESLint
- Prettier - Code formatter
- Tailwind CSS IntelliSense
- TypeScript Vue Plugin (Volar)

### Keyboard Shortcuts
- `Ctrl/Cmd + P` - Quick file search
- `Ctrl/Cmd + Shift + F` - Search across all files
- `Ctrl/Cmd + B` - Toggle sidebar

## Common Tasks

### Add a New Image
1. Place image in `client/public/images/`
2. Reference it in your component: `<img src="/images/your-image.jpg" alt="Description" />`

### Update Colors
Edit the CSS variables in `client/src/index.css` under the `:root` section.

### Modify Navigation
Edit `client/src/components/Layout.tsx` to add/remove menu items.

### Add a New Page
1. Create new file in `client/src/pages/YourPage.tsx`
2. Add route in `client/src/App.tsx`
3. Add navigation link in `client/src/components/Layout.tsx`

## Need Help?

- Check the `todo.md` file for completed features and planned enhancements
- Review the `ideas.md` file for additional feature suggestions
- All components are well-documented with TypeScript types

## Deployment

When ready to deploy, you can:
1. Use the Manus platform's built-in hosting (recommended)
2. Build locally with `pnpm build` and deploy the `dist/` folder to any hosting service

---

**Happy coding! 🥋✨**
