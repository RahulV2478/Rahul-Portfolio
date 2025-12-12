# Portfolio Website

A modern, clean, and responsive portfolio website built with React for a computer science student.

## Features

- 🎨 Modern and clean design
- 📱 Fully responsive layout
- ⚡ Smooth scrolling navigation
- 🎯 Interactive components with React hooks
- 🎭 Smooth animations and transitions
- 📧 Contact form with form handling
- 🔗 Social media integration ready

## Sections

- **Hero**: Eye-catching introduction with call-to-action buttons
- **About**: Personal information and statistics
- **Skills**: Showcase of technical skills organized by category
- **Projects**: Featured projects with descriptions and links
- **Contact**: Contact information and functional contact form
- **Footer**: Social links and copyright information

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone or navigate to the project directory:
```bash
cd rv_portfolio
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

The app will open in your browser at `http://localhost:3000`

### Build for Production

To create an optimized production build:

```bash
npm run build
```

This creates a `build` folder with optimized production files.

## Customization

### Personal Information

1. **Hero Section** (`src/components/Hero.js`):
   - Update name, subtitle, and description
   - Add your social media links

2. **About Section** (`src/components/About.js`):
   - Modify the about text
   - Update statistics (projects, technologies, years)

3. **Skills Section** (`src/components/Skills.js`):
   - Add or remove skill categories
   - Update skills with your own technologies

4. **Projects Section** (`src/components/Projects.js`):
   - Replace with your actual projects
   - Add project images, descriptions, and links

5. **Contact Section** (`src/components/Contact.js`):
   - Update email, phone, and location
   - Connect the form to a backend service or email service

6. **Footer** (`src/components/Footer.js`):
   - Update copyright year and name
   - Add your social media links

### Styling

- Main styles: `src/App.css`
- Global styles: `src/index.css`
- Color scheme: Modify CSS variables in `src/index.css`

### Colors

The color scheme uses CSS variables defined in `src/index.css`:
- Primary: `#6366f1` (Indigo)
- Secondary: `#8b5cf6` (Purple)
- You can easily change these to match your preferences

## Project Structure

```
rv_portfolio/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.js
│   │   ├── Hero.js
│   │   ├── About.js
│   │   ├── Skills.js
│   │   ├── Projects.js
│   │   ├── Contact.js
│   │   └── Footer.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Technologies Used

- React 18
- CSS3 (with CSS Variables)
- Font Awesome Icons
- Google Fonts (Inter)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is open source and available for personal use.

## Contributing

Feel free to fork this project and customize it for your own portfolio!

---

**Note**: Remember to update all placeholder content with your actual information before deploying!

