# MedWiz Ops - SaaS Website

A modern, responsive multi-page website for MedWiz Ops - a digital operations system for healthcare clinics and small service businesses.

## 🌟 Features

- **7 Complete Pages**: Home, Features, Solutions, Pricing, About, Contact, and Dashboard
- **Modern SaaS Design**: Clean UI inspired by Stripe, Notion, and Linear
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Interactive Elements**: Smooth animations, hover effects, and dynamic components
- **Professional Dashboard Mockup**: Full-featured dashboard UI demonstration

## 📁 Project Structure

```
medwiz-ops/
├── index.html          # Home Page
├── features.html       # Features Page
├── solutions.html      # Solutions Page
├── pricing.html        # Pricing Page
├── about.html          # About Page
├── contact.html        # Contact Page
├── dashboard.html      # Dashboard Mockup
├── css/
│   └── styles.css      # Custom Styles
├── js/
│   └── main.js         # JavaScript Functionality
├── images/             # Image Assets
└── README.md           # This File
```

## 🚀 How to Run Locally

### Option 1: Direct File Open
1. Navigate to the `medwiz-ops` folder
2. Double-click `index.html` to open in your default browser

### Option 2: Using Python (Recommended)
```bash
# Navigate to the project folder
cd medwiz-ops

# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```
Then open `http://localhost:8000` in your browser.

### Option 3: Using Node.js (http-server)
```bash
# Install http-server globally
npm install -g http-server

# Navigate to project folder and start server
cd medwiz-ops
http-server -p 8000
```
Then open `http://localhost:8000` in your browser.

### Option 4: Using VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 🎨 Design System

### Colors
- **Primary**: `#0f766e` (Teal)
- **Primary Dark**: `#115e59`
- **Primary Light**: `#14b8a6`
- **Secondary**: `#6366f1` (Indigo)
- **Accent**: `#f59e0b` (Amber)

### Typography
- **Font Family**: Inter (Google Fonts)
- **Weights**: 400, 500, 600, 700, 800

### Components
- Cards with hover effects
- Gradient buttons
- Glass morphism navigation
- Animated counters
- Interactive pricing toggle

## 📱 Pages Overview

### 1. Home (index.html)
- Hero section with dashboard preview
- Feature highlights
- Statistics counter
- Testimonials
- Call-to-action sections

### 2. Features (features.html)
- Detailed feature explanations
- Visual mockups for each feature
- Appointment booking automation
- Client management
- SMS & WhatsApp reminders
- Analytics dashboard
- Revenue tracking

### 3. Solutions (solutions.html)
- Industry-specific solutions
- Small Clinics
- Private Practice
- Salons & Barbers
- Fitness Trainers

### 4. Pricing (pricing.html)
- Three pricing tiers (Starter, Professional, Business)
- Monthly/Yearly toggle
- Feature comparison table
- FAQ section

### 5. About (about.html)
- Company story
- Mission and values
- Team members
- Company milestones/timeline

### 6. Contact (contact.html)
- Contact form
- Office information
- Demo request
- Map placeholder

### 7. Dashboard (dashboard.html)
- Full dashboard UI mockup
- Sidebar navigation
- Stats cards
- Appointment list
- Revenue chart
- Client list
- Notifications panel

## 🔧 Technologies Used

- **HTML5**: Semantic markup
- **Tailwind CSS**: Utility-first CSS framework (via CDN)
- **JavaScript**: Vanilla JS for interactivity
- **Lucide Icons**: Modern icon library
- **Google Fonts**: Inter font family

## 📝 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🛠️ Customization

### Changing Colors
Edit the Tailwind config in each HTML file:
```javascript
tailwind.config = {
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: '#your-color',
          dark: '#your-dark-color',
          light: '#your-light-color',
        }
      }
    }
  }
}
```

### Adding New Pages
1. Create a new HTML file
2. Copy the navigation and footer from existing pages
3. Update the active state in navigation
4. Link to the new page from other pages

## 📄 License

This project is created for demonstration purposes.

## 🤝 Support

For questions or support, please contact:
- Email: hello@medwizops.com
- Phone: +1 (800) 123-4567
