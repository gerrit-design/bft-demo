# The Benefique Financial Times™ - Demo

A demonstration version of the Benefique Financial Times executive dashboard, showcasing financial reporting capabilities for fractional CFO services.

![The Benefique Financial Times](https://img.shields.io/badge/React-19.2.0-blue) ![Vite](https://img.shields.io/badge/Vite-7.2.4-646CFF) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.1.18-38B2AC)

## Overview

This is a sample financial dashboard demonstrating the reporting format used by Benefique Fractional CFO Services for client communications. It presents key financial metrics, trends, and actionable insights in an executive-friendly format.

**Note:** This version uses fictional data for demonstration purposes only. It is not connected to real QuickBooks or accounting data.

## Tech Stack

- **React 19.2.0** - Modern UI framework
- **Vite 7.2.4** - Lightning-fast build tool and dev server
- **Tailwind CSS 4.1.18** - Utility-first styling with @tailwindcss/vite plugin
- **Recharts 3.7.0** - Data visualization library for charts and graphs

## Features

### Financial Metrics Dashboard
- **Overall Business Health** - Traffic light status system (GREEN/YELLOW/RED)
- **Cash Flow Tracking** - Weekly cash trend visualization and runway calculation
- **Revenue & Profitability** - TTM performance with month-over-month projections
- **Debt Service Coverage Ratio (DSCR)** - Gauge visualization for debt health
- **Rule of 40** - Growth vs. profitability balance metric
- **Multi-Entity Support** - Separate tracking for business units (Diagnostics, Therapy)
- **Action Items** - Prioritized focus areas for business owners

### UI/UX Features
- Responsive design for desktop and mobile
- Interactive charts with hover tooltips
- Progress indicators (gauges, rings, bars)
- Educational explainer boxes for financial concepts
- Demo watermark to distinguish sample data
- Professional newspaper-style layout

## Project Structure

```
bft-demo/
├── src/
│   ├── App.jsx          # Main dashboard component (588 lines)
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
├── vercel.json          # Vercel deployment config
└── README.md           # This file
```

## Installation

```bash
# Clone the repository
git clone https://github.com/gerrit-design/bft-demo.git
cd bft-demo

# Install dependencies
npm install
```

## Development

```bash
# Start development server (default: http://localhost:5173)
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview
```

## Deployment

This project is configured for deployment on Vercel:

```bash
# Deploy to Vercel (requires Vercel CLI)
vercel
```

The `vercel.json` configuration ensures proper routing for the single-page application.

## Data Structure

The dashboard displays:
- **Cash metrics** - Current balance, runway days, 5-week trend
- **Revenue metrics** - TTM totals, monthly projections, 6-month trends
- **Profitability** - EBITDA margins, net income, gross margins
- **Entity breakdown** - Per-business-unit performance details
- **Debt coverage** - DSCR calculations and thresholds
- **Action items** - Prioritized focus areas with urgency levels

All data is currently hardcoded in `App.jsx` as demo values. For production use, this would connect to QuickBooks Online API or other accounting systems.

## Customization

To adapt this dashboard for your own use:

1. **Update CONFIG object** in `App.jsx` (lines 16-35) with client details
2. **Replace demo data** in the data section (lines 43-126)
3. **Adjust branding colors** in `primaryColor` and `secondaryColor` variables
4. **Modify entity names** to match actual business units

## Use Cases

- **Client onboarding demos** - Show prospective clients what reporting looks like
- **Service showcase** - Display on company website or portfolio
- **Template foundation** - Starting point for custom client dashboards
- **Educational tool** - Teach business owners about financial metrics

## Related Projects

- `bft-cfo-edition` - Advanced version with additional features
- `benefique-financial-times` - Full production implementation
- `cfo-eber-group` - Private client dashboard (3T Radiology)

## License

© 2026 Benefique Capital LLC - All Rights Reserved

## Contact

Interested in fractional CFO services or custom financial dashboards?

**Email:** hello@benefique.com
**GitHub:** [@gerrit-design](https://github.com/gerrit-design)
