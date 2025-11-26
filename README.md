# Gabe's On Time Plumbing Website

A modern, professional, and fully responsive website for Gabe's On Time Plumbing.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, professional design with plumbing-themed color scheme
- **Interactive Elements**: Smooth scrolling, mobile menu, form validation
- **Service Showcase**: Detailed service cards highlighting all plumbing offerings
- **Customer Testimonials**: Social proof section with customer reviews
- **Contact Form**: Fully functional contact form with validation
- **SEO Optimized**: Proper meta tags and semantic HTML structure

## Website Sections

1. **Navigation**: Fixed header with smooth scrolling navigation
2. **Hero Section**: Eye-catching hero with call-to-action buttons
3. **Services**: 8 key plumbing services with icons and descriptions
4. **About**: Company information with statistics and features
5. **Testimonials**: Customer reviews and ratings
6. **Contact**: Contact information and quote request form
7. **Footer**: Site links, service links, and contact details

## Technologies Used

- HTML5 (Semantic markup)
- CSS3 (Modern styling with flexbox and grid)
- JavaScript (ES6+)
- Font Awesome Icons

## How to Use

1. Open `index.html` in a web browser to view the website
2. Customize the content:
   - Update phone numbers in the HTML (replace `+1234567890` and display numbers)
   - Update email address (replace `info@gabesplumbing.com`)
   - Update service area and business hours
   - Add your actual business address
   - Replace placeholder testimonials with real reviews

3. Add images:
   - Add a logo image in the navigation
   - Add service-specific images
   - Add team photos in the about section
   - Replace the image placeholder with actual photos

## Customization Guide

### Colors
Edit the CSS variables in `css/styles.css`:
```css
:root {
    --primary-color: #0066cc;
    --secondary-color: #003d7a;
    --accent-color: #ff6b35;
}
```

### Contact Information
Update in multiple places in `index.html`:
- Navigation "Call Now" button
- Hero section phone button
- Contact section details
- Footer contact information

### Services
Edit the services section in `index.html` to add/remove/modify services.

### Form Submission
The contact form currently shows a success message without actually sending data. To make it functional:
1. Set up a backend API endpoint
2. Uncomment and configure the fetch code in `js/script.js`
3. Or integrate with a service like Formspree, EmailJS, or Netlify Forms

## Deployment Options

### Option 1: Static Hosting (Recommended for this site)
- **Netlify**: Drag and drop the folder to Netlify
- **Vercel**: Connect to a Git repository or use CLI
- **GitHub Pages**: Push to GitHub and enable Pages
- **AWS S3**: Upload files and configure static website hosting

### Option 2: Traditional Web Hosting
- Upload all files via FTP to your web hosting provider
- Ensure `index.html` is in the root directory

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Future Enhancements

Consider adding:
- Image gallery of completed projects
- Blog section for SEO
- Online booking system
- Live chat integration
- Customer portal
- Service area map
- Before/after project photos
- Video testimonials
- FAQ section
- Financing options page

## Contact Form Backend Setup

To make the contact form send real emails:

### Option 1: Formspree (Easiest)
1. Sign up at formspree.io
2. Replace the form action with your Formspree endpoint
3. Update the form submit handler in JavaScript

### Option 2: EmailJS
1. Sign up at emailjs.com
2. Add EmailJS SDK to your HTML
3. Configure the email template
4. Update the JavaScript to use EmailJS

### Option 3: Custom Backend
Create a backend API (Node.js, PHP, Python, etc.) to handle form submissions and send emails.

## License

This website template is provided as-is for Gabe's On Time Plumbing.

## Support

For questions or modifications, refer to standard HTML/CSS/JavaScript documentation or web development resources.

---

**Note**: Remember to update all placeholder content (phone numbers, email, address, testimonials, etc.) with your actual business information before going live!
