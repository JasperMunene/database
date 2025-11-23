# Database Landing Page

<div align="center">
  
  **A modern, beautifully designed database landing page**
  
  Built with Next.js 15, React 19, and Tailwind CSS
  
  [Demo](http://localhost:3000)

</div>

---

## 📋 Overview

A professional website designed for database and cloud infrastructure products. This project provides a complete landing page solution with modern UI components, smooth animations, and responsive design that works seamlessly across all devices.

Perfect for showcasing database solutions, cloud platforms, SaaS products, or any technical infrastructure service that needs a polished, professional web presence.

## ✨ Features

- **🎨 Modern Design** - Sleek, professional interface with smooth animations and transitions
- **🌗 Dark Mode** - Built-in theme switcher with seamless light/dark mode support
- **📱 Fully Responsive** - Mobile-first design that looks great on all screen sizes
- **⚡ High Performance** - Optimized with Next.js 15 App Router and React 19
- **♿ Accessible** - Built with accessibility best practices using Radix UI primitives
- **🎯 SEO Ready** - Optimized meta tags and semantic HTML structure
- **🔧 Highly Customizable** - Easy to customize with Tailwind CSS
- **📝 MDX Support** - Built-in MDX support for rich content pages (changelog, about, etc.)
- **💾 Type-Safe** - Full TypeScript support for better developer experience
- **🌍 Interactive Globe** - Beautiful 3D globe visualization with WebGL

## 🛠️ Tech Stack

This project is built with cutting-edge web technologies:

| Technology | Purpose | Version |
|------------|---------|---------|
| [Next.js](https://nextjs.org) | React framework with App Router | 15.1.4 |
| [React](https://react.dev) | UI library | 19.0.0 |
| [TypeScript](https://www.typescriptlang.org) | Type safety | 5.9.3 |
| [Tailwind CSS](https://tailwindcss.com) | Utility-first CSS framework | 3.4.18 |
| [Radix UI](https://www.radix-ui.com) | Headless UI primitives | Latest |
| [MDX](https://mdxjs.com) | Markdown for JSX | 3.1.1 |
| [Shiki](https://shiki.style) | Syntax highlighting | 1.29.2 |
| [Cobe](https://github.com/shuding/cobe) | Interactive 3D globe | 0.6.5 |
| [next-themes](https://github.com/pacocoursey/next-themes) | Theme management | 0.4.6 |

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18.17 or later
- **Package Manager**: pnpm (recommended), npm, or yarn

### Installation

1. **Install dependencies**

   We recommend using pnpm for faster installs and better disk space efficiency:

   ```bash
   pnpm install
   ```
   
   Or with npm:
   
   ```bash
   npm install
   ```

2. **Start the development server**

   ```bash
   pnpm run dev
   ```
   
   Or with npm:
   
   ```bash
   npm run dev
   ```

3. **Open your browser**

   Visit [http://localhost:3000](http://localhost:3000) to see the application in action.

### Available Scripts

```bash
pnpm dev          # Start development server
pnpm build        # Build for production
pnpm start        # Start production server
pnpm lint         # Run ESLint
```

## 📁 Project Structure

```
template-database-main/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── about/             # About page
│   │   ├── changelog/         # Changelog page
│   │   ├── pricing/           # Pricing page
│   │   ├── layout.tsx         # Root layout
│   │   └── page.tsx           # Home page
│   ├── components/            # React components
│   │   ├── ui/               # UI section components
│   │   │   ├── Hero.tsx      # Hero section
│   │   │   ├── Features.tsx  # Features section
│   │   │   ├── CodeExample.tsx
│   │   │   ├── GlobalDatabase.tsx
│   │   │   └── ...
│   │   ├── Accordion.tsx     # Reusable components
│   │   ├── Button.tsx
│   │   ├── Input.tsx
│   │   └── ...
│   └── lib/                   # Utility functions
├── public/                    # Static assets
├── tailwind.config.ts        # Tailwind CSS configuration
├── next.config.mjs           # Next.js configuration
└── package.json              # Dependencies and scripts
```

## 🎨 Customization

### Changing Colors & Branding

1. **Update Tailwind configuration** in `tailwind.config.ts`:
   ```typescript
   // Customize your color palette
   colors: {
     // Add your brand colors here
   }
   ```

2. **Modify hero content** in `src/components/ui/Hero.tsx`:
   ```typescript
   // Update title, description, and CTA buttons
   ```

3. **Update logo and favicons** in the `public/` directory

### Adding New Pages

Create a new directory in `src/app/` with a `page.tsx` file:

```typescript
// src/app/your-page/page.tsx
export default function YourPage() {
  return (
    <main>
      <h1>Your Page Content</h1>
    </main>
  )
}
```

### Customizing Components

All components are built with Tailwind CSS and are fully customizable:

```typescript
import { Button } from "@/components/Button"

<Button variant="primary" className="custom-class">
  Click me
</Button>
```

## 🌐 Deployment

### Deploy to Vercel (Recommended)

The easiest way to deploy your Next.js app is with [Vercel](https://vercel.com):

1. Push your code to GitHub/GitLab/Bitbucket
2. Import your repository to Vercel
3. Vercel will automatically detect Next.js and configure the build settings
4. Click "Deploy"

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

### Other Platforms

This application can be deployed to any platform that supports Next.js:

- **Netlify**: Use `next build` as the build command
- **AWS Amplify**: Configure with Next.js preset
- **Docker**: Use the official Next.js Docker example
- **Self-hosted**: Build with `pnpm build` and run `pnpm start`

## 📚 Key Features Explained

### Interactive 3D Globe

The application includes an interactive 3D globe component (`GlobalDatabase.tsx`) powered by [Cobe](https://github.com/shuding/cobe), which creates a beautiful WebGL globe visualization showing global connectivity.

### Theme Switching

Built-in dark mode support using `next-themes`. The theme switcher is available in the navigation bar and persists user preferences across sessions.

### MDX Pages

Content-rich pages (About, Changelog) use MDX, allowing you to write content in Markdown with embedded React components:

```mdx
# My Heading

<CustomComponent prop="value" />

Regular markdown content...
```

### Code Syntax Highlighting

Code blocks are automatically highlighted using [Shiki](https://shiki.style), supporting all major programming languages with beautiful, customizable themes.

### Font Optimization

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font, ensuring optimal performance and avoiding layout shifts.

## 📖 Learn More

### Documentation

- [Next.js Documentation](https://nextjs.org/docs) - Next.js features and API
- [React Documentation](https://react.dev) - Learn about React
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - Utility classes reference
- [Radix UI Documentation](https://www.radix-ui.com) - Accessible UI primitives
- [TypeScript Documentation](https://www.typescriptlang.org/docs) - TypeScript language reference

### Resources

- [Next.js Font Optimization](https://nextjs.org/docs/basic-features/font-optimization) - Automatic font optimization
- [MDX Documentation](https://mdxjs.com) - Writing content with MDX
- [Shiki Documentation](https://shiki.style) - Syntax highlighting configuration
- [Cobe Documentation](https://github.com/shuding/cobe) - 3D globe visualization

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE.md](LICENSE.md) file for details.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

<div align="center">
  Built with ❤️ using Next.js and React
</div>
