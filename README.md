<!-- markdownlint-disable MD041 -->

# ⛪ Holy Samuel Church Ministry Website

A beautiful, responsive website for Holy Samuel Church - an evangelism mission ministry dedicated to spreading the Gospel, building faith, and serving the community.

## 🌟 Features

### Pages Included
- **Homepage (index.html)** - Welcome page with hero section and quick links
- **About Us (about.html)** - Church history, beliefs, team, and upcoming events
- **Sermons (sermons.html)** - Sermon archive with latest teachings and transcripts
- **Contact (contact.html)** - Contact form, church location, hours, and prayer requests

### Key Features
✅ Fully Responsive Design - Works perfectly on desktop, tablet, and mobile
✅ Modern & Clean UI - Professional church website design
✅ Prayer Request System - Easy submission for prayer requests
✅ Sermon Archive - Browse and listen to past sermons
✅ Event Calendar - Display upcoming services and events
✅ Newsletter Subscription - Allow visitors to subscribe to updates
✅ Contact Form - Easy way for visitors to reach the church
✅ Social Media Links - Connect with followers on various platforms
✅ Smooth Navigation - Intuitive menu and smooth scrolling

## 📁 File Structure

```
Holy-Samuel/
├── index.html          # Homepage
├── about.html          # About Us page
├── sermons.html        # Sermons page
├── contact.html        # Contact & Prayer page
├── styles.css          # All styling
├── script.js           # JavaScript functionality
└── README.md           # Documentation
```

## 🎨 Design Elements

- **Color Scheme**:
  - Primary Green: `#1a472a` (Deep forest green)
  - Accent Green: `#4caf50` (Vibrant green)
  - Light Background: `#f8f9fa`
  - Text: `#333` (Dark gray)

- **Typography**: Clean, modern fonts using system fonts for fast loading

- **Responsive Breakpoints**:
  - Desktop: 1200px+
  - Tablet: 768px - 1199px
  - Mobile: Below 768px
  - Small Mobile: Below 480px

## 🚀 Getting Started

### Option 1: Local Development
1. Clone the repository
2. Open `index.html` in your web browser
3. Start editing the HTML files to customize

### Option 2: Deploy to GitHub Pages
1. Go to your repository settings
2. Enable GitHub Pages
3. Select the `main` branch as the source
4. Your website will be live at `https://yourusername.github.io/Holy-Samuel`

## 📝 Customization Guide

### Update Church Information
Edit the following files to add your church details:

**contact.html** - Update:
- Church name and address
- Phone numbers and email
- Service times
- Social media links

**about.html** - Update:
- Church history and mission
- Team member names and roles
- Events and schedule

**sermons.html** - Update:
- Add your actual sermon information
- Update speaker names
- Add sermon links and transcripts

### Add Content
1. **Sermons**: Duplicate sermon card HTML and update with your content
2. **Events**: Add more events to the events list in about.html
3. **Team**: Add more team members to the team section
4. **Gallery**: Add image sections (requires image files)

### Colors & Styling
To change the color scheme, update these values in `styles.css`:
- `#1a472a` → Change primary green color
- `#4caf50` → Change accent green color
- `#f8f9fa` → Change background color

## 🔧 Customization Features

### Contact Form
The contact form stores submissions in browser's localStorage. To use a backend:
1. Replace `handleContactFormSubmission()` in `script.js`
2. Send data to your backend service
3. Update to use your email service API

### Newsletter Subscription
Currently stores in localStorage. To connect a real newsletter service:
1. Use services like Mailchimp, ConvertKit, or SendGrid
2. Update `handleSubscribeFormSubmission()` function
3. Add API integration

## 📱 Mobile Optimization

- Fully responsive layout
- Touch-friendly buttons and links
- Optimized images for all screen sizes
- Mobile-first design approach

## ♿ Accessibility

- Semantic HTML structure
- Proper heading hierarchy
- Form labels for all inputs
- Color contrast meets WCAG standards
- Keyboard navigation support

## 🔐 Security & Performance

- No external dependencies (except fonts)
- Fast loading times
- Secure form handling (client-side validation)
- SEO-friendly structure

## 📧 Contact Form Integration

To send actual emails, consider using:
- **Formspree** - Easy form handling
- **Netlify Forms** - Built-in form handling
- **AWS SES** - Email service
- **SendGrid** - Email API

## 🎯 Future Enhancements

Consider adding:
- 🎥 Video player for sermon recordings
- 🗓️ Interactive event calendar
- 💰 Online donation system
- 👥 Member login area
- 📸 Photo gallery
- 🔍 Sermon search functionality
- 📱 Mobile app integration
- 🌐 Multi-language support

## 📄 License

This website template is free to use for your church ministry.

## 🙏 Support

For help customizing your website, you can:
1. Edit HTML files directly
2. Modify styles.css for design changes
3. Update script.js for functionality
4. Consult HTML/CSS/JavaScript documentation

---

**May this website help spread the Gospel and strengthen your community! ✝️**

For questions or support, contact: info@holysamuel.church
