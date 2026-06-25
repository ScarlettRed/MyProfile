# 🚀 Modern Portfolio Website

A sleek, modern, and fully responsive portfolio website for software developers. Features a minimalist dark theme with light mode toggle, smooth animations, and interactive elements.

## ✨ Features

- **🌓 Dark/Light Mode Toggle** - Seamless theme switching with persistent preference
- **📱 Fully Responsive** - Optimized for desktop, tablet, and mobile devices
- **🎨 Modern Design** - Clean, minimalist interface with gradient accents
- **⚡ Smooth Animations** - Scroll-triggered animations and interactive elements
- **📧 Contact Form** - Functional contact form with validation
- **🎯 Active Navigation** - Highlights current section while scrolling
- **💫 Interactive Elements** - Hover effects, typing animation, and more
- **🎭 Project Showcase** - Beautiful project cards with tilt effects
- **📊 Skills Display** - Organized skill categories with tags
- **📅 Timeline Experience** - Visual timeline for work experience

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS variables and animations
- **JavaScript (Vanilla)** - No frameworks, pure JS for interactivity
- **Font Awesome** - Icon library

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # All styles and responsive design
├── script.js           # JavaScript for interactivity
└── README.md          # Documentation
```

## 🚀 Getting Started

### 1. Clone or Download

Download the files to your local machine.

### 2. Customize Your Content

#### **Personal Information** (index.html)

Replace the following placeholders with your information:

- **Line 8**: Update the page title
- **Line 32**: Replace `Your Name` with your actual name
- **Line 34**: Update the typing text or modify in script.js (lines 95-100)
- **Line 36-38**: Write your personal description
- **Line 44-47**: Update social media links
- **Line 61-67**: Write your about section
- **Line 70-80**: Update statistics (years, projects, technologies)

#### **Skills Section** (index.html, lines 88-127)

Update the skill tags with your actual skills:
- Frontend technologies
- Backend technologies
- Databases
- Tools and other skills

#### **Projects Section** (index.html, lines 133-217)

For each project card, update:
- Project title
- Description
- Technology tags
- Live demo link
- GitHub repository link

You can add or remove project cards as needed.

#### **Experience Section** (index.html, lines 223-271)

Update your work experience:
- Job title
- Company name
- Duration
- Responsibilities and achievements

Add or remove timeline items as needed.

#### **Contact Information** (index.html, lines 283-305)

Update:
- Email address (multiple locations)
- Location
- Phone number
- Social media links in footer

### 3. Customize Colors and Styling

#### **Color Scheme** (styles.css, lines 2-20)

Modify CSS variables in `:root`:

```css
--accent-primary: #3b82f6;        /* Primary accent color */
--accent-secondary: #60a5fa;      /* Secondary accent color */
--accent-gradient: linear-gradient(135deg, #3b82f6 0%, #8b5cf6 100%);
```

Popular color schemes:
- **Blue/Purple** (default): `#3b82f6` to `#8b5cf6`
- **Green/Teal**: `#10b981` to `#14b8a6`
- **Orange/Red**: `#f59e0b` to `#ef4444`
- **Pink/Purple**: `#ec4899` to `#8b5cf6`

#### **Typography** (styles.css, line 16)

Change fonts by updating:
```css
--font-primary: 'Your Font', sans-serif;
```

Don't forget to import the font in index.html if using Google Fonts.

### 4. Add Your Images

Replace the placeholder icons with your actual images:

#### **Hero Section Image** (index.html, lines 50-54)

Replace the icon placeholder with an image:
```html
<div class="hero-image">
    <img src="your-photo.jpg" alt="Your Name">
</div>
```

Update CSS for the image:
```css
.hero-image img {
    width: 400px;
    height: 400px;
    border-radius: 50%;
    object-fit: cover;
}
```

#### **Project Images** (index.html)

Replace project card icons with actual screenshots:
```html
<div class="project-image">
    <img src="project-screenshot.jpg" alt="Project Name">
</div>
```

### 5. Configure Contact Form

The contact form currently simulates submission. To make it functional:

#### **Option 1: Use a Form Service**

Services like Formspree, Netlify Forms, or EmailJS:

```html
<!-- Example with Formspree -->
<form action="https://formspree.io/f/your-form-id" method="POST">
```

#### **Option 2: Backend API**

Update script.js (line 165) with your API endpoint:
```javascript
await fetch('/api/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
});
```

### 6. Deploy Your Website

#### **GitHub Pages**
1. Create a GitHub repository
2. Push your files
3. Go to Settings > Pages
4. Select main branch
5. Your site will be live at `username.github.io/repository-name`

#### **Netlify**
1. Drag and drop your folder to Netlify
2. Your site is live instantly
3. Get a custom domain if desired

#### **Vercel**
1. Import your GitHub repository
2. Deploy with one click
3. Automatic deployments on push

## 🎨 Customization Tips

### Add More Sections

To add a new section:

1. Add HTML in index.html:
```html
<section id="blog" class="blog">
    <div class="container">
        <h2 class="section-title">Blog</h2>
        <!-- Your content -->
    </div>
</section>
```

2. Add navigation link:
```html
<li><a href="#blog" class="nav-link">Blog</a></li>
```

3. Style in styles.css

### Modify Animations

Adjust animation speeds in styles.css:
```css
--transition-fast: 0.2s ease;
--transition-normal: 0.3s ease;
--transition-slow: 0.5s ease;
```

### Change Typing Effect Text

Edit script.js (lines 95-100):
```javascript
const texts = [
    'Your Title 1',
    'Your Title 2',
    'Your Title 3'
];
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🐛 Troubleshooting

### Icons not showing?
- Check internet connection (Font Awesome loads from CDN)
- Or download Font Awesome locally

### Animations not working?
- Check browser console for JavaScript errors
- Ensure script.js is properly linked

### Form not submitting?
- Configure a form service or backend API
- Check browser console for errors

## 📄 License

Free to use for personal and commercial projects. Attribution appreciated but not required.

## 🤝 Contributing

Feel free to fork, modify, and use this template for your own portfolio!

## 📞 Support

If you need help customizing your portfolio, feel free to reach out!

---

**Made with ❤️ for developers by developers**

Happy coding! 🚀