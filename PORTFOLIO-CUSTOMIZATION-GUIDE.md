# Portfolio Website Customization Guide

Your professional developer portfolio website is ready! Here's how to customize it with your personal information and make it uniquely yours.

## File Location
**Main file**: `portfolio.html`

## Quick Customization Checklist

### 1. Personal Information (Lines 8-10)
```html
<title>Professional Developer & Consultant | Your Name</title>
```
**Replace**: "Your Name" with your actual name

### 2. Navigation Logo (Line 101)
```html
<a href="#" class="logo">YourName</a>
```
**Replace**: "YourName" with your name or brand

### 3. Hero Section (Lines 115-124)
```html
<div class="hero-subtitle">Full-Stack Developer & Consultant</div>
<h1>Building Digital Solutions That Drive Results</h1>
<p class="hero-description">
    I create interactive web applications, digital publishing platforms...
</p>
```
**Customize**:
- Change subtitle to your professional title
- Update headline to your unique value proposition
- Rewrite description to reflect your specialties

### 4. About Section (Lines 134-154)
```html
<p>I'm a full-stack developer with a passion for...</p>
```
**Replace**: All three paragraphs with your personal story and background

### 5. Statistics (Lines 158-173)
```html
<span class="stat-number">500+</span>
<span class="stat-label">Projects Delivered</span>
```
**Update**: Replace with your actual numbers:
- Projects/Titles delivered
- Happy clients/Authors
- Countries reached
- Active users/Readers

### 6. Services (Lines 188-233)
Currently includes 6 services. **Customize**:
- Keep services that match your offerings
- Update descriptions to be specific to your approach
- Change icons (emoji) to match each service
- Add/remove service cards as needed

### 7. Portfolio Projects (Lines 253-313)

**MacKnight Publications Project**:
```html
<h3>MacKnight Publications</h3>
<p>Full-featured digital publishing platform...</p>
<a href="#" class="portfolio-link">View Live →</a>
```
**Update**:
- Add actual link to MacKnight site: `href="index.htm"` or `href="https://yoursite.com"`
- Update description if needed

**MP E-Reader Project**:
```html
<h3>MP E-Reader Application</h3>
```
**Update**:
- Add actual links to app stores or demo
- Update description with specific features you built

**KMAC Radio Project**:
- Same as above - add real links and details

**To Add More Projects**:
Copy the entire `portfolio-item` block and paste it below the existing ones. Update the content, tags, and links.

### 8. Skills Section (Lines 328-378)
Update skill items to reflect your actual tech stack:
```html
<span class="skill-item">HTML5/CSS3</span>
```
- Remove skills you don't have
- Add skills you do have
- Organize into relevant categories

### 9. Contact Information (Lines 427-458)

**Email** (Line 432):
```html
<p><a href="mailto:your.email@example.com">your.email@example.com</a></p>
```
**Replace**: with your actual email address

**Phone** (Line 438):
```html
<p><a href="tel:+1234567890">+1 (234) 567-890</a></p>
```
**Replace**: with your actual phone number (or remove this section)

**Location** (Line 444):
```html
<p>Available for remote work worldwide</p>
```
**Update**: with your location or availability preference

**Availability** (Line 450):
```html
<p>Currently accepting new projects</p>
```
**Update**: based on your current status

### 10. Social Links (Lines 480-485)
```html
<a href="#" class="social-link" aria-label="LinkedIn">in</a>
<a href="#" class="social-link" aria-label="GitHub">gh</a>
<a href="#" class="social-link" aria-label="Twitter">tw</a>
<a href="#" class="social-link" aria-label="Email">@</a>
```
**Replace**: `#` with your actual social media URLs:
- LinkedIn: `https://linkedin.com/in/yourprofile`
- GitHub: `https://github.com/yourusername`
- Twitter/X: `https://twitter.com/yourusername`
- Or remove links you don't want

### 11. Footer Copyright (Line 478)
```html
<p>&copy; 2025 Your Name. All rights reserved.</p>
```
**Replace**: "Your Name" with your actual name

## Design Customization

### Colors
The color scheme is defined in CSS variables (Lines 19-27):
```css
:root {
    --primary-color: #1e3a8a;      /* Navy blue */
    --secondary-color: #059669;     /* Emerald green */
    --accent-color: #0ea5e9;        /* Sky blue */
    --dark: #1f2937;
    --light: #f9fafb;
    --gray: #6b7280;
    --white: #ffffff;
}
```

**To change colors**: Replace the hex codes with your preferred colors.

**Recommended corporate palettes**:
- **Tech Blue**: Primary `#2563eb`, Secondary `#059669`, Accent `#8b5cf6`
- **Corporate Gray**: Primary `#374151`, Secondary `#0891b2`, Accent `#f59e0b`
- **Professional Navy**: Primary `#1e3a8a`, Secondary `#dc2626`, Accent `#eab308`

### Fonts
Currently using:
- **Inter**: Body text (professional, clean)
- **Playfair Display**: Headings (elegant, classic)

**To change fonts**:
1. Visit [Google Fonts](https://fonts.google.com)
2. Select your fonts
3. Replace the font link in Line 7
4. Update font-family in CSS

## Adding a Professional Photo

Replace the gradient placeholder in the About section (Lines 156-161):

**Current**:
```html
<div class="about-image">
    <!-- Gradient placeholder -->
</div>
```

**Replace with**:
```html
<div class="about-image" style="background-image: url('your-photo.jpg'); background-size: cover; background-position: center;">
</div>
```

Or upload a professional headshot and reference it.

## Contact Form Backend

The form currently logs to console (Line 526). **To make it functional**:

### Option 1: FormSpree (Easiest)
1. Sign up at [FormSpree.io](https://formspree.io)
2. Get your form endpoint
3. Update form tag:
```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option 2: Email Service (Netlify)
If hosting on Netlify, their form handling is automatic:
```html
<form class="contact-form" name="contact" method="POST" data-netlify="true">
```

### Option 3: Custom Backend
Build your own backend handler with Node.js/PHP and update the JavaScript.

## Adding Real Project Images

Replace emoji placeholders with actual screenshots:

**Current**:
```html
<div class="portfolio-image">📚</div>
```

**Replace with**:
```html
<div class="portfolio-image" style="background-image: url('images/macknight-screenshot.jpg'); background-size: cover; background-position: center;">
</div>
```

**Recommended**: Take high-quality screenshots of your projects (1200x800px minimum).

## SEO Optimization

### Meta Description (Line 9)
Update with keywords relevant to your services:
```html
<meta name="description" content="Your optimized description with keywords">
```

### Add More Meta Tags
Insert after Line 9:
```html
<meta name="keywords" content="web developer, app development, consulting, your city">
<meta name="author" content="Your Name">
<meta property="og:title" content="Your Name - Developer & Consultant">
<meta property="og:description" content="Your description">
<meta property="og:image" content="url-to-your-image.jpg">
```

## Deployment Options

### 1. GitHub Pages (Free)
1. Create GitHub repository
2. Upload `portfolio.html` (rename to `index.html`)
3. Enable GitHub Pages in settings
4. Your site: `https://username.github.io`

### 2. Netlify (Free)
1. Sign up at [Netlify](https://netlify.com)
2. Drag & drop your `portfolio.html` file
3. Get instant free hosting with HTTPS
4. Custom domain support

### 3. Traditional Hosting
Upload to your existing hosting via FTP alongside MacKnight site.

## Performance Tips

1. **Optimize images**: Compress screenshots with [TinyPNG](https://tinypng.com)
2. **Lazy loading**: Add `loading="lazy"` to images
3. **Minify**: Use [HTML Minifier](https://www.willpeavy.com/tools/minifier/) before deployment
4. **Analytics**: Add Google Analytics to track visitors

## Testing Checklist

Before going live:
- [ ] All personal information updated
- [ ] All links work (test every button and link)
- [ ] Contact form submits successfully
- [ ] Mobile responsive (test on phone)
- [ ] All social links go to correct profiles
- [ ] Stats/numbers are accurate
- [ ] Projects have live links or "Coming Soon" noted
- [ ] Email address is correct
- [ ] Phone number is correct (if included)
- [ ] Spelling and grammar checked
- [ ] Cross-browser testing (Chrome, Firefox, Safari)

## Advanced Customizations

### Add Testimonials Section
Insert after the Portfolio section:
```html
<section class="testimonials">
    <div class="container">
        <div class="section-header">
            <div class="section-tag">Client Feedback</div>
            <h2 class="section-title">What Clients Say</h2>
        </div>
        <!-- Add testimonial cards here -->
    </div>
</section>
```

### Add Blog Section
If you plan to write articles about development:
```html
<section class="blog">
    <!-- Blog posts grid -->
</section>
```

### Add Resume/CV Download
In the About or Contact section:
```html
<a href="your-resume.pdf" download class="btn btn-primary">Download Resume</a>
```

## Maintenance

### Regular Updates
- Update portfolio with new projects every 2-3 months
- Keep skills section current
- Update availability status
- Refresh statistics as you grow
- Add new testimonials

### Content Tips
- Use action verbs (Built, Created, Developed, Launched)
- Quantify results (Increased by X%, Served X users)
- Show impact, not just features
- Keep descriptions concise (2-3 sentences max)

## Need Help?

Common questions:

**Q: How do I change the color scheme?**
A: Update the CSS variables in `:root{}` section (Lines 19-27)

**Q: Can I add more portfolio items?**
A: Yes! Copy any `.portfolio-item` block and paste below. Update content.

**Q: The form doesn't send emails**
A: Set up FormSpree or another backend service (see Contact Form Backend section)

**Q: How do I add my logo?**
A: Replace the text logo with `<img src="your-logo.png" alt="Your Name">` in the nav

**Q: Can I remove sections I don't need?**
A: Yes! Delete entire `<section>` blocks and their corresponding nav links

## Quick Start Summary

1. **Search & Replace**: "Your Name" → Your actual name (4 instances)
2. **Update Hero**: Change headline and description
3. **Write About section**: Your story in 2-3 paragraphs
4. **Update Contact**: Email, phone, location
5. **Add Links**: Portfolio project links, social media
6. **Test Everything**: Click every link, test on mobile
7. **Deploy**: Upload to GitHub Pages or Netlify

---

**You now have a professional, modern portfolio website!** Take your time customizing each section to truly reflect your skills and personality. This site showcases both your technical abilities (through the MacKnight project) and your professional presentation.

Good luck with your freelance and consulting journey!
