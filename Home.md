Welcome to the AUREL wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>AUREL — Objects of Light.</span></h1><p><strong><span>A Cinematic Luxury Jewelry E-commerce Experience</span></strong></p><p><span>Welcome to the official documentation of </span><strong><span>AUREL</span></strong><span>, a fictional contemporary luxury jewelry house brought to life through immersive web design, cinematic visuals, sculptural compositions, and modern frontend technologies.</span></p><p><span>AUREL explores the intersection of luxury, digital craftsmanship, light, and motion. The project combines an editorial visual identity with a multi-page e-commerce interface designed to deliver a refined and engaging browsing experience.</span></p><p><strong><span>Live Website:</span></strong><span> </span><a href="https://aurel-z71t.onrender.com/"><span>https://aurel-z71t.onrender.com</span></a><br><strong><span>GitHub Repository:</span></strong><span> </span><a href="https://github.com/mhidusti/AUREL"><span>https://github.com/mhidusti/AUREL</span></a></p><div><hr></div><h2><span>1. Project Overview</span></h2><p><span>AUREL is a portfolio project focused on creating a sophisticated digital experience for a modern luxury jewelry brand.</span></p><p><span>Instead of relying on a conventional storefront layout, the interface emphasizes visual storytelling, carefully composed product presentations, expressive typography, and purposeful animation.</span></p><p><span>The project aims to demonstrate modern frontend development practices alongside a strong focus on visual identity, responsive design, and user experience.</span></p><h3><span>Core Principles</span></h3><ul><li><p><strong><span>Quiet Luxury:</span></strong><span> Restrained colors, elegant typography, and intentional negative space.</span></p></li><li><p><strong><span>Sculptural Design:</span></strong><span> Jewelry presented as a form of contemporary art.</span></p></li><li><p><strong><span>Cinematic Experience:</span></strong><span> Atmospheric imagery, dramatic lighting, and immersive compositions.</span></p></li><li><p><strong><span>Meaningful Motion:</span></strong><span> Animations and transitions that support the visual narrative.</span></p></li><li><p><strong><span>Modern Engineering:</span></strong><span> Reusable components, structured routes, and TypeScript-based development.</span></p></li></ul><h2><span>2. Technology Stack</span></h2>
Technology | Purpose
-- | --
Next.js | Application framework and routing
React | User interface development
TypeScript | Static typing and maintainability
Tailwind CSS | Utility-first styling
Framer Motion | Interface animation and transitions
GSAP | Advanced and scroll-driven animations
React Three Fiber | React-based 3D rendering
Drei | Utilities for React Three Fiber
Lucide React | Interface icons
ESLint | Code quality checks
Render | Application hosting and deployment

<p><span>These colors establish a neutral foundation for the brand's visual language. Individual sections may introduce additional tones to support specific imagery and compositions.</span></p><h3><span>Art Direction</span></h3><p><span>The design system prioritizes:</span></p><ul><li><p><span>High-contrast typography and clear visual hierarchy.</span></p></li><li><p><span>Asymmetric editorial layouts.</span></p></li><li><p><span>Generous negative space.</span></p></li><li><p><span>Material-focused product imagery.</span></p></li><li><p><span>Carefully controlled transitions and motion.</span></p></li><li><p><span>Responsive layouts across desktop, tablet, and mobile screens.</span></p></li></ul><h2><span>5. Project Structure</span></h2><p><span>The application follows a component-based structure using the Next.js App Router.</span></p><pre><code><span>AUREL/
├── public/
│   └── images/
│       ├── about/
│       └── products/
├── src/
│   ├── app/
│   │   ├── about/
│   │   ├── account/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── collection/
│   │   ├── contact/
│   │   ├── login/
│   │   ├── product/
│   │   ├── signup/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   └── data/
├── package.json
├── tsconfig.json
└── README.md</span></code></pre><p><span>This is a high-level overview. The exact structure may vary as the project evolves.</span></p><h2><span>6. Installation and Local Development</span></h2><h3><span>Prerequisites</span></h3><ul><li><p><span>Node.js compatible with the project's Next.js version.</span></p></li><li><p><span>npm.</span></p></li><li><p><span>Git.</span></p></li></ul><h3><span>Clone the Repository</span></h3><pre><code><span>git clone https://github.com/mhidusti/AUREL.git
cd AUREL</span></code></pre><h3><span>Install Dependencies</span></h3><pre><code><span>npm install</span></code></pre><h3><span>Start the Development Server</span></h3><pre><code><span>npm run dev</span></code></pre><p><span>Open </span><a href="http://localhost:3000/"><span>http://localhost:3000</span></a><span> in your browser.</span></p><h3><span>Create a Production Build</span></h3><pre><code><span>npm run build</span></code></pre><h3><span>Start the Production Server</span></h3><pre><code><span>npm run start</span></code></pre><p><span>Run the production build before starting the production server.</span></p><h2><span>7. Deployment</span></h2><p><span>AUREL is deployed as a Next.js web service on Render.</span></p><p><strong><span>Production URL:</span></strong><span> </span><a href="https://aurel-z71t.onrender.com/"><span>https://aurel-z71t.onrender.com</span></a></p><p><span>Typical deployment configuration:</span></p><ul><li><p><strong><span>Build command:</span></strong><span> </span><code><span>npm install &amp;&amp; npm run build</span></code></p></li><li><p><strong><span>Start command:</span></strong><span> </span><code><span>npm run start</span></code></p></li></ul><p><span>For reliable deployments, keep dependency declarations and lockfiles synchronized, use supported and security-patched dependencies, and verify production behavior after each deployment.</span></p><h2><span>8. Development Guidelines</span></h2><p><span>When contributing to or extending the project:</span></p><ol start="1"><li><p><span>Keep components focused and reusable.</span></p></li><li><p><span>Use TypeScript to describe component props and application data.</span></p></li><li><p><span>Preserve the established AUREL design system.</span></p></li><li><p><span>Test responsive behavior at multiple viewport sizes.</span></p></li><li><p><span>Review animation performance and accessibility.</span></p></li><li><p><span>Validate production builds before submitting changes.</span></p></li><li><p><span>Avoid introducing unnecessary dependencies.</span></p></li><li><p><span>Document new routes and significant architectural decisions.</span></p></li></ol><h2><span>9. Roadmap</span></h2><p><span>Potential areas for future development include:</span></p><ul><li><p><span>Further accessibility and keyboard-navigation improvements.</span></p></li><li><p><span>Optimized image delivery and loading performance.</span></p></li><li><p><span>Enhanced product search, filtering, and sorting.</span></p></li><li><p><span>Persistent shopping cart and wishlist functionality.</span></p></li><li><p><span>Secure backend integration for customer accounts.</span></p></li><li><p><span>Payment processing and order management.</span></p></li><li><p><span>Expanded automated testing.</span></p></li><li><p><span>Improved SEO metadata and structured product information.</span></p></li></ul><p><span>These items represent potential improvements and should not be interpreted as currently implemented features.</span></p><h2><span>10. Contributing</span></h2><p><span>AUREL is primarily a personal portfolio project. Feedback, suggestions, and contributions are welcome.</span></p><p><span>To propose a change:</span></p><ol start="1"><li><p><span>Fork the repository.</span></p></li><li><p><span>Create a feature branch.</span></p></li><li><p><span>Implement and test your changes.</span></p></li><li><p><span>Verify that the production build succeeds.</span></p></li><li><p><span>Submit a pull request describing your contribution.</span></p></li></ol><p><span>Please preserve the project's visual identity and document significant changes.</span></p><h2><span>11. License and Usage</span></h2><p><span>Unless a license is explicitly included in the repository, the project's code and assets should not be assumed to be available for unrestricted redistribution or commercial reuse.</span></p><p><span>Please contact the repository owner for permission before reusing project assets.</span></p><h2><span>12. Author</span></h2><p><strong><span>Mohadese Doosti</span></strong><br><span>IT Developer · Full-Stack &amp; Web Development</span></p><ul><li><p><span>GitHub: </span><a href="https://github.com/mhidusti"><span>https://github.com/mhidusti</span></a></p></li><li><p><span>Repository: </span><a href="https://github.com/mhidusti/AUREL"><span>https://github.com/mhidusti/AUREL</span></a></p></li><li><p><span>Live Project: </span><a href="https://aurel-z71t.onrender.com/"><span>https://aurel-z71t.onrender.com</span></a></p></li></ul><div><hr></div><p><span>&lt;p align="center"&gt;
  &lt;strong&gt;AUREL&lt;/strong&gt;&lt;br&gt;
  &lt;em&gt;OBJECTS OF LIGHT.&lt;/em&gt;&lt;br&gt;&lt;br&gt;
  Designed to be seen. Crafted to be remembered.
&lt;/p&gt;</span></p></body></html><!--EndFragment-->
</body>
</html># AUREL — Objects of Light.

**A Cinematic Luxury Jewelry E-commerce Experience**

Welcome to the official documentation of **AUREL**, a fictional contemporary luxury jewelry house brought to life through immersive web design, cinematic visuals, sculptural compositions, and modern frontend technologies.

AUREL explores the intersection of luxury, digital craftsmanship, light, and motion. The project combines an editorial visual identity with a multi-page e-commerce interface designed to deliver a refined and engaging browsing experience.

**Live Website:** https://aurel-z71t.onrender.com/  
**GitHub Repository:** https://github.com/mhidusti/AUREL

---

## 1. Project Overview

AUREL is a portfolio project focused on creating a sophisticated digital experience for a modern luxury jewelry brand.

Instead of relying on a conventional storefront layout, the interface emphasizes visual storytelling, carefully composed product presentations, expressive typography, and purposeful animation.

The project aims to demonstrate modern frontend development practices alongside a strong focus on visual identity, responsive design, and user experience.

### Core Principles

- **Quiet Luxury:** Restrained colors, elegant typography, and intentional negative space.
- **Sculptural Design:** Jewelry presented as a form of contemporary art.
- **Cinematic Experience:** Atmospheric imagery, dramatic lighting, and immersive compositions.
- **Meaningful Motion:** Animations and transitions that support the visual narrative.
- **Modern Engineering:** Reusable components, structured routes, and TypeScript-based development.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Application framework and routing |
| React | User interface development |
| TypeScript | Static typing and maintainability |
| Tailwind CSS | Utility-first styling |
| Framer Motion | Interface animation and transitions |
| GSAP | Advanced and scroll-driven animations |
| React Three Fiber | React-based 3D rendering |
| Drei | Utilities for React Three Fiber |
| Lucide React | Interface icons |
| ESLint | Code quality checks |
| Render | Application hosting and deployment |

## 3. Application Pages

The application includes the following primary routes:

| Route | Purpose |
|---|---|
| `/` | Homepage and brand introduction |
| `/about` | Brand philosophy and editorial storytelling |
| `/collection` | Collection discovery |
| `/product` | Product browsing |
| `/product/[slug]` | Individual product details |
| `/cart` | Shopping cart interface |
| `/checkout` | Checkout interface |
| `/account` | Customer account interface |
| `/account/orders/[id]` | Order detail interface |
| `/contact` | Contact and inquiry page |
| `/login` | Sign-in interface |
| `/signup` | Registration interface |

The availability of individual features depends on their current implementation. Interfaces for shopping, accounts, and checkout do not necessarily imply a connected backend, persistent data storage, or live payment processing.

## 4. Design System

### Brand Identity

- **Brand:** AUREL
- **Tagline:** OBJECTS OF LIGHT.
- **Visual Direction:** Contemporary luxury, architectural minimalism, and editorial design.

### Color Palette

| Color | Hex |
|---|---|
| Pearl | `#F7F5F0` |
| Soft Stone | `#E4E1DA` |
| Silver | `#B8B6B0` |
| Graphite | `#272727` |
| Black | `#111111` |

These colors establish a neutral foundation for the brand's visual language. Individual sections may introduce additional tones to support specific imagery and compositions.

### Art Direction

The design system prioritizes:

- High-contrast typography and clear visual hierarchy.
- Asymmetric editorial layouts.
- Generous negative space.
- Material-focused product imagery.
- Carefully controlled transitions and motion.
- Responsive layouts across desktop, tablet, and mobile screens.

## 5. Project Structure

The application follows a component-based structure using the Next.js App Router.

```text
AUREL/
├── public/
│   └── images/
│       ├── about/
│       └── products/
├── src/
│   ├── app/
│   │   ├── about/
│   │   ├── account/
│   │   ├── cart/
│   │   ├── checkout/
│   │   ├── collection/
│   │   ├── contact/
│   │   ├── login/
│   │   ├── product/
│   │   ├── signup/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   └── data/
├── package.json
├── tsconfig.json
└── README.md
```

This is a high-level overview. The exact structure may vary as the project evolves.

## 6. Installation and Local Development

### Prerequisites

- Node.js compatible with the project's Next.js version.
- npm.
- Git.

### Clone the Repository

```bash
git clone https://github.com/mhidusti/AUREL.git
cd AUREL
```

### Install Dependencies

```bash
npm install
```

### Start the Development Server

```bash
npm run dev
```

Open http://localhost:3000/ in your browser.

### Create a Production Build

```bash
npm run build
```

### Start the Production Server

```bash
npm run start
```

Run the production build before starting the production server.

## 7. Deployment

AUREL is deployed as a Next.js web service on Render.

**Production URL:** https://aurel-z71t.onrender.com/

Typical deployment configuration:

- **Build command:** `npm install && npm run build`
- **Start command:** `npm run start`

For reliable deployments, keep dependency declarations and lockfiles synchronized, use supported and security-patched dependencies, and verify production behavior after each deployment.

## 8. Development Guidelines

When contributing to or extending the project:

1. Keep components focused and reusable.
2. Use TypeScript to describe component props and application data.
3. Preserve the established AUREL design system.
4. Test responsive behavior at multiple viewport sizes.
5. Review animation performance and accessibility.
6. Validate production builds before submitting changes.
7. Avoid introducing unnecessary dependencies.
8. Document new routes and significant architectural decisions.

## 9. Roadmap

Potential areas for future development include:

- Further accessibility and keyboard-navigation improvements.
- Optimized image delivery and loading performance.
- Enhanced product search, filtering, and sorting.
- Persistent shopping cart and wishlist functionality.
- Secure backend integration for customer accounts.
- Payment processing and order management.
- Expanded automated testing.
- Improved SEO metadata and structured product information.

These items represent potential improvements and should not be interpreted as currently implemented features.

## 10. Contributing

AUREL is primarily a personal portfolio project. Feedback, suggestions, and contributions are welcome.

To propose a change:

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Verify that the production build succeeds.
5. Submit a pull request describing your contribution.

Please preserve the project's visual identity and document significant changes.

## 11. License and Usage

Unless a license is explicitly included in the repository, the project's code and assets should not be assumed to be available for unrestricted redistribution or commercial reuse.

Please contact the repository owner for permission before reusing project assets.

## 12. Author

**Mohadese Doosti**  
IT Developer · Full-Stack & Web Development

- GitHub: https://github.com/mhidusti
- Repository: https://github.com/mhidusti/AUREL
- Live Project: https://aurel-z71t.onrender.com/

---

<p align="center">
  <strong>AUREL</strong><br>
  <em>OBJECTS OF LIGHT.</em><br><br>
  Designed to be seen. Crafted to be remembered.
</p>