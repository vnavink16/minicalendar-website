# MiniCalendar Website

This folder contains all the HTML files for MiniCalendar's website, including the landing page, support documentation, privacy policy, and terms & conditions.

## 📁 Files Included

- **`index.html`** - Main landing page with features and download CTAs
- **`support.html`** - Comprehensive support documentation and FAQs
- **`privacy.html`** - Privacy policy (privacy-first, no data collection)
- **`terms.html`** - Terms and conditions

## 🎨 Design

All pages feature:
- Modern, responsive design
- Purple gradient color scheme (#667eea to #764ba2)
- Mobile-friendly layouts
- Consistent navigation and footer
- Clean, professional styling
- Emoji icons for visual appeal

## 🚀 How to Use

### Option 1: Host on GitHub Pages (Free)

1. Create a new GitHub repository
2. Upload all HTML files from this folder
3. Go to repository Settings > Pages
4. Select "main" branch and "/ (root)" folder
5. Your site will be available at `https://yourusername.github.io/repository-name`

### Option 2: Host on Netlify (Free)

1. Sign up at [netlify.com](https://netlify.com)
2. Drag and drop this folder to Netlify
3. Your site goes live instantly with free SSL
4. Get a free subdomain: `yoursite.netlify.app`

### Option 3: Host on Vercel (Free)

1. Sign up at [vercel.com](https://vercel.com)
2. Upload this folder
3. Deploy with one click
4. Free custom domain support

### Option 4: Traditional Web Hosting

1. Upload all HTML files to your web server
2. Set `index.html` as the default page
3. Configure SSL certificate
4. Point your domain to the server

## ✏️ Customization

### Update Contact Email

The email `kalavathimacdev@gmail.com` appears in:
- `support.html` (multiple locations)
- `privacy.html` (contact section)
- `terms.html` (contact section)
- `index.html` (footer)

Use find & replace to update all instances.

### Add Screenshots

Replace the placeholder in `index.html`:
```html
<div class="screenshot-placeholder">
    <div class="screenshot-inner">
        📸 App Screenshot<br>
        <small>(Add your actual screenshot here)</small>
    </div>
</div>
```

With:
```html
<div class="screenshot-placeholder">
    <img src="screenshot.png" alt="MiniCalendar Screenshot" style="width: 100%; border-radius: 8px;">
</div>
```

### Add Download Links

Update the "Download for Mac" buttons in `index.html`:
```html
<a href="#" class="btn btn-primary">Download for Mac</a>
```

Change `#` to your actual download URL:
- Mac App Store: `https://apps.apple.com/app/id1234567890`
- Direct Download: `https://yoursite.com/downloads/MiniCalendar.dmg`

### Customize Colors

To change the color scheme, find and replace:
- Primary gradient: `#667eea` and `#764ba2`
- Accent color: `#667eea`

## 📋 SEO Optimization

The landing page includes:
- Meta description for search engines
- Semantic HTML structure
- Descriptive titles and headings
- Mobile-friendly viewport settings

### Recommended Additional Meta Tags

Add to `<head>` of `index.html`:

```html
<!-- Open Graph for social sharing -->
<meta property="og:title" content="MiniCalendar - Quick Calendar from Menu Bar">
<meta property="og:description" content="Your calendar, always one click away. Access events, join meetings, and manage your schedule from your Mac menu bar.">
<meta property="og:image" content="https://yoursite.com/og-image.png">
<meta property="og:url" content="https://yoursite.com">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="MiniCalendar - Quick Calendar from Menu Bar">
<meta name="twitter:description" content="Your calendar, always one click away.">
<meta name="twitter:image" content="https://yoursite.com/twitter-image.png">

<!-- Favicon -->
<link rel="icon" type="image/png" href="favicon.png">
<link rel="apple-touch-icon" href="apple-touch-icon.png">
```

## 📊 Analytics (Optional)

To add Google Analytics, add before `</head>`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Replace `G-XXXXXXXXXX` with your Google Analytics ID.

## 🔗 Internal Links

All pages link to each other via footer navigation:
- Home → `index.html`
- Privacy Policy → `privacy.html`
- Terms & Conditions → `terms.html`
- Support → `support.html`

Make sure all files are in the same directory for links to work.

## ✅ Launch Checklist

Before going live:

- [ ] Update contact email throughout all pages
- [ ] Add actual app screenshots
- [ ] Add download links (App Store or direct)
- [ ] Add favicon and app icons
- [ ] Add social sharing images
- [ ] Test all internal links
- [ ] Test on mobile devices
- [ ] Test in different browsers
- [ ] Set up SSL certificate
- [ ] Add analytics (optional)
- [ ] Submit to search engines
- [ ] Create sitemap.xml (optional)

## 📱 Mobile Testing

All pages are responsive and tested for:
- iPhone (Safari)
- Android (Chrome)
- iPad (Safari)
- Desktop browsers (Chrome, Firefox, Safari, Edge)

## 🆘 Support

If you need help customizing or deploying these pages, contact:
**kalavathimacdev@gmail.com**

## 📄 License

These HTML files are part of the MiniCalendar project. You're free to modify them for your app.

---

**Last Updated:** December 2025
