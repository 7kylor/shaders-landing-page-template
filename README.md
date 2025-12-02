# Shaders Landing Page Template

A modern, interactive landing page template built with Next.js and WebGL shaders. Features smooth horizontal scrolling, dynamic shader effects, and a custom cursor experience.

## Features

- **WebGL Shaders**: Real-time animated shader effects using the `shaders` package
- **Horizontal Scrolling**: Smooth horizontal section navigation with wheel and touch support
- **Custom Cursor**: Interactive magnetic cursor effects
- **Grain Overlay**: Subtle texture overlay for visual depth
- **Magnetic Buttons**: Interactive buttons with magnetic hover effects
- **Responsive Design**: Mobile-first approach with touch gesture support
- **Modern UI Components**: Built with shadcn/ui and Radix UI primitives
- **TypeScript**: Full type safety with strict mode

## Tech Stack

- **Next.js 15**: React framework with App Router
- **React 19**: Latest React features
- **TypeScript**: Type-safe development
- **Tailwind CSS v4**: Utility-first CSS framework
- **shadcn/ui**: High-quality component library
- **shaders**: WebGL shader effects

## Getting Started

### Prerequisites

- Node.js 18+ 
- pnpm (recommended) or npm/yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd shaders-landing-page
```

2. Install dependencies:
```bash
pnpm install
```

3. Run the development server:
```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run ESLint

## Project Structure

```
├── app/                    # Next.js app directory
│   ├── layout.tsx         # Root layout
│   ├── page.tsx           # Home page
│   └── globals.css        # Global styles
├── components/            # React components
│   ├── sections/         # Page sections
│   ├── ui/               # UI components
│   └── ...               # Custom components
├── hooks/                # Custom React hooks
└── lib/                  # Utility functions
```

## Sections

The template includes five main sections:

1. **Home** - Hero section with shader background
2. **Work** - Portfolio showcase
3. **Services** - Services overview
4. **About** - About section
5. **Contact** - Contact form

## Customization

- Update shader colors and parameters in `app/page.tsx`
- Modify section content in `components/sections/`
- Customize styles in `app/globals.css` and Tailwind config
- Replace placeholder content with your own

## License

MIT

