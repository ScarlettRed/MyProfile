# 🎨 Quick Customization Guide

This guide will help you quickly personalize your portfolio website with your own information.

## 📝 Step-by-Step Customization Checklist

### 1️⃣ Personal Information (index.html)

#### Hero Section
- [ ] **Line 32**: Change "Your Name" to your actual name
- [ ] **Line 36-38**: Write your personal bio/description
- [ ] **Line 44-47**: Update social media links:
  - GitHub: `https://github.com/yourusername`
  - LinkedIn: `https://linkedin.com/in/yourusername`
  - Twitter: `https://twitter.com/yourusername`
  - Email: `mailto:your.email@example.com`

#### About Section
- [ ] **Lines 61-67**: Write your about me text
- [ ] **Lines 70-80**: Update your statistics:
  - Years of experience
  - Number of projects
  - Technologies mastered

### 2️⃣ Skills (index.html, lines 88-127)

Replace with your actual skills:

**Frontend:**
```html
<span class="skill-tag">Your Skill</span>
```

**Backend:**
```html
<span class="skill-tag">Your Skill</span>
```

**Database:**
```html
<span class="skill-tag">Your Skill</span>
```

**Tools:**
```html
<span class="skill-tag">Your Skill</span>
```

### 3️⃣ Projects (index.html, lines 133-217)

For each project, update:

```html
<div class="project-card">
    <div class="project-image">
        <!-- Replace icon with: <img src="project-image.jpg" alt="Project"> -->
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Your project description</p>
        <div class="project-tags">
            <span>Tech1</span>
            <span>Tech2</span>
        </div>
        <div class="project-links">
            <a href="your-demo-link">Live Demo</a>
            <a href="your-github-link">Code</a>
        </div>
    </div>
</div>
```

**To add more projects:** Copy a project-card div and paste it in the projects-grid.

### 4️⃣ Experience (index.html, lines 223-271)

Update each timeline item:

```html
<div class="timeline-item">
    <div class="timeline-dot"></div>
    <div class="timeline-content">
        <h3>Your Job Title</h3>
        <p class="company">Company Name</p>
        <p class="duration">Start - End Date</p>
        <ul>
            <li>Achievement 1</li>
            <li>Achievement 2</li>
            <li>Achievement 3</li>
        </ul>
    </div>
</div>
```

**To add more experience:** Copy a timeline-item div and paste it in the timeline.

### 5️⃣ Contact Information (index.html, lines 283-305)

- [ ] **Line 291**: Update email address
- [ ] **Line 297**: Update location
- [ ] **Line 303**: Update phone number
- [ ] **Lines 313-315**: Update footer social links

### 6️⃣ Typing Animation (script.js, lines 95-100)

Customize the rotating text in the hero section:

```javascript
const texts = [
    'Your Title 1',
    'Your Title 2',
    'Your Title 3',
    'Your Title 4'
];
```

### 7️⃣ Color Scheme (styles.css, lines 2-20)

#### Option 1: Use Preset Color Schemes

**Blue/Purple (Default):**
```css
--accent-primary: #3b82f6;
--accent-secondary: #60a5fa;
--accent-gradient: linear-gradient(135deg, #3b82f6 0%, #8b5cf6 100%);
```

**Green/Teal:**
```css
--accent-primary: #10b981;
--accent-secondary: #14b8a6;
--accent-gradient: linear-gradient(135deg, #10b981 0%, #14b8a6 100%);
```

**Orange/Red:**
```css
--accent-primary: #f59e0b;
--accent-secondary: #ef4444;
--accent-gradient: linear-gradient(135deg, #f59e0b 0%, #ef4444 100%);
```

**Pink/Purple:**
```css
--accent-primary: #ec4899;
--accent-secondary: #8b5cf6;
--accent-gradient: linear-gradient(135deg, #ec4899 0%, #8b5cf6 100%);
```

**Cyan/Blue:**
```css
--accent-primary: #06b6d4;
--accent-secondary: #3b82f6;
--accent-gradient: linear-gradient(135deg, #06b6d4 0%, #3b82f6 100%);
```

#### Option 2: Create Your Own

Use a color picker or tool like [coolors.co](https://coolors.co) to generate your palette.

### 8️⃣ Add Your Photo

Replace the icon placeholder in the hero section:

**In index.html (lines 50-54):**
```html
<div class="hero-image">
    <img src="your-photo.jpg" alt="Your Name" class="hero-photo">
</div>
```

**Add to styles.css:**
```css
.hero-photo {
    width: 400px;
    height: 400px;
    border-radius: 50%;
    object-fit: cover;
    border: 5px solid var(--accent-primary);
    box-shadow: 0 20px 60px var(--shadow);
}
```

### 9️⃣ Add Project Screenshots

Replace project icons with actual images:

**In index.html:**
```html
<div class="project-image">
    <img src="project-screenshot.jpg" alt="Project Name">
</div>
```

**Add to styles.css:**
```css
.project-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

### 🔟 Setup Contact Form

#### Option A: Formspree (Easiest)

1. Go to [formspree.io](https://formspree.io)
2. Sign up and create a form
3. Get your form endpoint
4. Update index.html (line 308):

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="contact-form">
```

5. Remove or comment out the JavaScript form handler in script.js (lines 153-180)

#### Option B: EmailJS

1. Sign up at [emailjs.com](https://www.emailjs.com)
2. Create an email service
3. Get your credentials
4. Update script.js with EmailJS code

#### Option C: Custom Backend

Update script.js (line 165) with your API endpoint:
```javascript
await fetch('https://your-api.com/contact', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(formData)
});
```

## 🎯 Quick Wins

### Change Font
Add to index.html `<head>`:
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
```

Update styles.css:
```css
--font-primary: 'Inter', sans-serif;
```

### Add Favicon
Add to index.html `<head>`:
```html
<link rel="icon" type="image/png" href="favicon.png">
```

### Add Google Analytics
Add before closing `</head>` tag:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=YOUR_GA_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'YOUR_GA_ID');
</script>
```

### Add Meta Tags for SEO
Add to index.html `<head>`:
```html
<meta property="og:title" content="Your Name - Software Developer">
<meta property="og:description" content="Your description">
<meta property="og:image" content="your-image.jpg">
<meta property="og:url" content="https://yourwebsite.com">
<meta name="twitter:card" content="summary_large_image">
```

## 🚀 Deployment Checklist

Before deploying:

- [ ] All personal information updated
- [ ] All placeholder links replaced
- [ ] Contact form configured
- [ ] Images optimized and added
- [ ] Tested on different browsers
- [ ] Tested on mobile devices
- [ ] SEO meta tags added
- [ ] Favicon added
- [ ] Analytics setup (optional)

## 📱 Testing Checklist

- [ ] Dark mode toggle works
- [ ] Light mode toggle works
- [ ] Mobile menu works
- [ ] All navigation links work
- [ ] Smooth scrolling works
- [ ] Contact form submits
- [ ] All external links open in new tab
- [ ] Responsive on mobile
- [ ] Responsive on tablet
- [ ] No console errors

## 💡 Pro Tips

1. **Keep it Simple**: Don't overcomplicate. Less is more.
2. **Use Real Content**: Replace all placeholder text with real information.
3. **Optimize Images**: Compress images before uploading (use tinypng.com).
4. **Test Thoroughly**: Check on different devices and browsers.
5. **Update Regularly**: Keep your projects and experience current.
6. **Get Feedback**: Ask friends or colleagues to review.
7. **Monitor Performance**: Use Google PageSpeed Insights.

## 🆘 Need Help?

If you get stuck:
1. Check the browser console for errors (F12)
2. Review the README.md for detailed instructions
3. Compare your changes with the original files
4. Search for the error message online

---

**Remember**: This is YOUR portfolio. Make it reflect your personality and style! 🎨

Good luck! 🚀