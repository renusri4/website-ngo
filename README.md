# NexHope Foundation - NGO/Charity Website

A modern, responsive website for NexHope Foundation showcasing their mission, impact, and ways to support their causes.

## Features

### Pages
- **Home** - Compelling hero section with impact statistics, featured causes, and CTAs
- **About Us** - Organization story, mission, values, financial transparency, and leadership team
- **Causes** - Six detailed causes with animated progress bars and impact metrics
- **Impact** - Animated statistics, growth charts, and impact stories with category filtering
- **Donate** - Multi-step donation form with amount selection, cause allocation, and impact calculator
- **Volunteer** - Volunteer registration form with interests, skills, and availability options
- **Contact** - Dual-form interface for contact inquiries and volunteer applications

### Components
- **Navigation** - Sticky header with responsive mobile menu
- **Footer** - Comprehensive footer with links, contact info, and newsletter signup
- **Testimonials Carousel** - Auto-playing carousel with manual navigation controls
- **Donation Progress Bars** - Visual progress indicators for fundraising goals
- **Animated Statistics** - Counter animations for impact metrics
- **Forms** - Contact, volunteer registration, and donation forms with validation

## Design System

### Color Palette
- **Primary** - Rose/Pink (#E83D66) - Main brand color
- **Secondary** - Warm Orange (#FDD35B) - Accent and highlights
- **Accent** - Teal (#30D9C4) - Supporting color
- **Neutral** - Browns/Grays - Text and backgrounds

### Typography
- Headings: Bold, larger sizes for hierarchy
- Body: Clear, readable fonts at 14px+
- Line-height: 1.4-1.6 for comfortable reading

### Layout
- Mobile-first responsive design
- Flexbox for most layouts
- Max-width: 1440px (6xl container)
- Consistent padding and spacing using Tailwind scale

## Key Features

### User Engagement
- Sticky navigation for easy access to key pages
- Clear CTAs (Call-to-Action) buttons throughout
- Smooth animations and transitions
- Interactive form elements with validation feedback

### Ethical Design
- Transparent impact metrics and financial information
- Accessible color contrasts and readable typography
- Inclusive imagery and language
- Clear explanation of how donations are used
- Privacy-respecting forms without unnecessary data collection

### Storytelling
- Hero sections with compelling narratives
- Impact stories with real-world examples
- Statistics that tell the story of change
- Testimonials from beneficiaries and volunteers
- Detailed cause descriptions with context

### Interactive Elements
- Animated counters for statistics
- Progress bars for donation goals
- Testimonials carousel with autoplay
- Form validation and success feedback
- Hover effects and visual feedback

## Technical Stack

- **Framework**: Next.js 16 (App Router)
- **Styling**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Icons**: Lucide React
- **Form Handling**: React Form API
- **Carousel**: Embla Carousel

## Installation

```bash
# Install dependencies
npm install
# or
pnpm install

# Run development server
npm run dev

# Build for production
npm run build
```

## Folder Structure

```
├── app/
│   ├── layout.tsx          # Root layout
│   ├── page.tsx            # Home page
│   ├── about/page.tsx      # About Us
│   ├── causes/page.tsx     # Causes listing
│   ├── contact/page.tsx    # Contact form
│   ├── donate/page.tsx     # Donation page
│   ├── impact/page.tsx     # Impact statistics
│   ├── volunteer/page.tsx  # Volunteer registration
│   └── globals.css         # Global styles
├── components/
│   ├── navigation.tsx      # Main navigation
│   ├── footer.tsx          # Footer component
│   ├── testimonials-carousel.tsx
│   └── ui/                 # shadcn components
└── public/                 # Static assets
```

## Customization

### Colors
Edit design tokens in `app/globals.css` to change the color scheme.

### Content
Update text, causes, and statistics in respective page files.

### Forms
Modify form fields and validation in contact, donate, and volunteer pages.

## Performance
- Optimized images and lazy loading
- CSS animations for smooth interactions
- Responsive design for all devices
- Fast page loads with Next.js optimization

## Accessibility
- Semantic HTML structure
- ARIA labels for interactive elements
- Keyboard navigation support
- High color contrast for readability
- Screen reader friendly content

## License
This website is built for NexHope Foundation and follows ethical design principles prioritizing transparency, inclusivity, and user trust.
