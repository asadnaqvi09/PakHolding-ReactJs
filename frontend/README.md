# Pakholding Frontend (React + Vite)

This folder contains a React + Vite frontend for a company portfolio and marketing site. It uses Tailwind CSS for utility-first styling and `react-router-dom` for client-side routing. The structure is clean and component-driven, making it straightforward to evolve into a full MERN stack project.

## Tech Stack

- React 19 with Vite 6 for fast builds and dev server
- Tailwind CSS v4 (`@tailwindcss/vite`) for styling (`src/index.css`)
- React Router DOM v7 for routing (`src/App.jsx`)
- Swiper for testimonials carousel
- Font Awesome and `react-icons` for icons
- EmailJS for sending contact form emails (to be replaced by backend API in MERN)

## Project Structure

```
frontend/
  public/
    CompanyLogo.png
  src/
    Home/                 # Landing page sections
    About/                # Company/about sections
    Service/              # Services page
    Contact/              # Contact page with form
    reUsedComponents/     # Shared components: Navbar, Footer, Portfolio, ProjectCard
    Styles/               # Component-scoped CSS
    assets/images/        # Static images
    App.jsx               # Routes and layout
    main.jsx              # App bootstrap
    index.css             # Tailwind setup + global styles
```

## Current Features

- Routing and layout
  - `src/App.jsx` defines routes for `Home`, `About`, `Services`, and `Contact` with a shared `Navbar` and `Footer`.
  - Responsive `Navbar` with mobile menu and quick actions (`src/reUsedComponents/Navbar.jsx`).

- Home page (marketing/portfolio)
  - Hero section with responsive layout (`src/Home/home-components/HeroSection.jsx`).
  - Portfolio grid of projects with cards and tags (`src/reUsedComponents/portfolio.jsx`, `src/reUsedComponents/ProjectCard.jsx`).
  - Value proposition cards (`src/Home/home-components/ValueProposition.jsx`).
  - Statistics and CTA block (`src/Home/home-components/Statistics.jsx`).
  - Testimonials carousel using Swiper (`src/Home/home-components/Testimonial.jsx`).
  - Join Us CTA (`src/Home/home-components/JoinUs.jsx`).

- Services page
  - Services hero with featured categories (`src/Service/servicesComponents/ServicesHero.jsx`).
  - Reused portfolio grid in light theme (`src/Service/services.jsx`).
  - Content section with paragraphs and table (`src/Service/servicesComponents/ContentSection.jsx`).

- About page
  - About hero and unique approach/recognitions sections.
  - Team section with member cards and social links (`src/About/About-Components/OurTeam.jsx`).

- Contact page
  - Contact hero, contact info, locations.
  - Validated contact form that currently sends emails via EmailJS (`src/Contact/contactComponents/ContactForm.jsx`).
    - Fields: name, email, phone, topic, referrer, message, terms.
    - Client-side validation before submit.

- Footer and site chrome
  - Newsletter input (currently client-only) and quick links (`src/reUsedComponents/Footer.jsx`).
  - Social icon placeholders.

## Getting Started

```
npm install
npm run dev
```

Useful scripts: `npm run build`, `npm run preview`, `npm run lint`.

## MERN Conversion Plan

The current component and routing structure maps naturally to a Node/Express + MongoDB backend. Below is a practical plan to evolve this frontend into a full MERN stack project suitable for a resume portfolio.

### Suggested Backend APIs

- Auth
  - `POST /api/auth/register` – create user account (bcrypt + JWT).
  - `POST /api/auth/login` – issue JWT for admin/editor.
  - `GET /api/auth/me` – fetch current user profile.

- Projects/Portfolio
  - `GET /api/projects` – list projects for portfolio grid.
  - `GET /api/projects/:id` – project detail.
  - `POST /api/projects` – create (admin).
  - `PUT /api/projects/:id` – update (admin).
  - `DELETE /api/projects/:id` – remove (admin).

- Services
  - `GET /api/services` – list services categories and descriptions.
  - CRUD endpoints for admin content management.

- Team
  - `GET /api/team` – list team members and social links.
  - CRUD endpoints for admin.

- Testimonials
  - `GET /api/testimonials` – list testimonials for carousel.
  - CRUD endpoints for admin.

- Contact
  - `POST /api/contact` – submit contact form.
    - Validate server-side, store in MongoDB, optional email via Nodemailer.
  - `GET /api/contact` – admin view of submissions.

- Newsletter
  - `POST /api/newsletter/subscribe` – capture email.
  - `GET /api/newsletter/subscribers` – admin list.

- Site Stats / CMS blocks
  - `GET /api/stats` – provide homepage statistics.
  - `GET /api/blocks/:key` – fetch editable text blocks (e.g., value proposition, hero copy).

### Data Models (MongoDB via Mongoose)

- `User`: name, email, passwordHash, role.
- `Project`: title, description, tags[], images[], status, featured.
- `Service`: name, summary, sections[].
- `TeamMember`: name, position, bio, avatarUrl, socialLinks.
- `Testimonial`: quote, authorName, authorRole, avatarUrl, isPublished.
- `ContactMessage`: firstName, lastName, email, phone, topic, hearAbout, message, createdAt, handled.
- `NewsletterSubscriber`: email, createdAt, source.

### Backend Folder Structure (example)

```
server/
  src/
    models/           # Mongoose schemas
    routes/           # Express routers (auth, projects, services, etc.)
    controllers/      # Request handlers
    middleware/       # auth, validation, error handling
    utils/            # email, logging
    index.ts|js       # Express app bootstrap
  .env                # DB_URI, JWT_SECRET, SMTP creds
```

### Frontend Integration Steps

- Replace EmailJS in `ContactForm.jsx` with `POST /api/contact` fetch.
- Fetch portfolio projects from `GET /api/projects` for `Portfolio` and `ProjectCard`.
- Fetch services, team, testimonials for their respective sections.
- Add protected admin routes/pages for content management (optional).
- Centralize API calls in a lightweight client (`/src/lib/api.ts`) and handle errors centrally.
- Store env values using Vite env variables (`VITE_API_BASE_URL`) and do not hardcode secrets.

## Future Improvements

- Content management
  - Admin dashboard to manage projects, services, team, testimonials.
  - Draft/publish workflow for testimonials and projects.

- User experience
  - Project detail pages with image galleries.
  - Search and filtering for portfolio.
  - Accessibility and keyboard navigation improvements.

- Performance and quality
  - Image optimization and lazy-loading.
  - SEO metadata per route and sitemap.
  - Analytics integration.

- Engineering
  - Unit and integration tests.
  - CI for lint/typecheck/build.
  - Dockerized dev environment (optional).

## Notes for Resume

- Clearly highlight the MERN conversion: list implemented models and endpoints, show admin capabilities, and demonstrate dynamic content replacing static placeholders.
- Include links/screenshots of the admin CMS and public pages.
- Emphasize best practices: JWT auth, validation, error handling, environment variables, and deployment.