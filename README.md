# J&S Bookkeeping Services Website - cPanel Ready

## What's Included

This package contains everything you need to deploy your J&S Bookkeeping Services website to any cPanel hosting provider.

### Files Structure

```
cpanel_files/
├── index.html                      # Main HTML file
├── asset-manifest.json             # Build manifest
├── .htaccess                       # Apache configuration for React Router
├── static/                         # All CSS, JavaScript, and images
│   ├── css/                       # Compiled stylesheets
│   ├── js/                        # Compiled JavaScript bundles
│   └── media/                     # Images and assets
├── api/
│   └── contact.php                # Contact form handler
├── README.md                       # This file
└── DEPLOYMENT_INSTRUCTIONS.md      # Detailed deployment guide

```

## Quick Start (5 Steps)

### 1. Upload Files to cPanel

Log in to your cPanel hosting account and:

1. Open **File Manager**
2. Navigate to `public_html` directory
3. Upload ALL files from this package to `public_html/`
4. Ensure the `.htaccess` file is uploaded (it might be hidden)
5. Ensure the `api` folder is uploaded with `contact.php` inside

### 2. Configure Email

Edit `/public_html/api/contact.php` and update line 62:

```php
$headers = \"From: noreply@YOURDOMAIN.com\\r\\n\";
```

Replace `YOURDOMAIN.com` with your actual domain name.

### 3. Set File Permissions

In cPanel File Manager:
- Files should be: **644**
- Directories should be: **755**
- `contact.php` should be: **644**

### 4. Install SSL Certificate (Recommended)

In cPanel:
1. Go to **SSL/TLS Status**
2. Click **AutoSSL** or install Let's Encrypt certificate
3. This enables HTTPS for your site

### 5. Test Your Website

Visit your domain and test:
- ✅ All pages load (Home, About, Services, FAQs, Contact, Terms)
- ✅ Navigation works correctly
- ✅ Contact form sends email to jandsbookkeeping2020@gmail.com

## Website Features

✅ **Professional Design** - Modern, responsive, and mobile-friendly
✅ **6 Pages** - Home, About, Services, FAQs, Contact, Terms & Conditions
✅ **Contact Form** - Sends emails directly to your inbox
✅ **Fully Static** - Fast loading, no database required
✅ **SEO Friendly** - Proper HTML structure and meta tags
✅ **UK Spelling** - Throughout the entire website

## Hosting Requirements

- **PHP**: 7.4 or higher ✅
- **Apache**: with mod_rewrite enabled ✅
- **Email**: PHP mail() function or SMTP ✅
- **Storage**: Less than 5MB ✅

**Any standard UK cPanel shared hosting will work!**

## Troubleshooting

### Contact Form Not Sending Emails

1. Check your spam folder first
2. Verify `contact.php` has correct email address (line 54)
3. Ensure PHP mail() is enabled in cPanel
4. Check cPanel email logs for errors

### Pages Showing 404 Errors

1. Ensure `.htaccess` file is uploaded to `public_html/`
2. Verify mod_rewrite is enabled (contact hosting support)
3. Check that all files from `build/` are in `public_html/`

### Website Not Loading

1. Verify domain is pointing to hosting nameservers
2. Wait 24-48 hours for DNS propagation
3. Clear browser cache (Ctrl+F5)

## Updating Content

To update website content:

1. Content is built into the JavaScript files
2. You'll need to:
   - Modify source files in Emergent
   - Rebuild the website
   - Re-upload files to cPanel

Alternatively, if you want easy content updates, consider using Emergent's deployment (£7.50/month) where updates are instant.

## Support

For technical issues:
- Contact your hosting provider's support team
- Check `/DEPLOYMENT_INSTRUCTIONS.md` for detailed guidance
- Verify all files uploaded correctly

## Website Pages

1. **Home** - Hero section, services overview, testimonials, CTA
2. **About** - Julie's experience, values, and expertise
3. **Services** - Bookkeeping, Tax Returns, VAT, Making Tax Digital
4. **FAQs** - 8 common questions with answers
5. **Contact** - Contact form + phone/email details
6. **Terms & Conditions** - Legal terms for services

## Next Steps

1. ✅ Upload all files to cPanel
2. ✅ Configure email in contact.php
3. ✅ Test the website thoroughly
4. ✅ Install SSL certificate
5. ✅ Share your website with clients!

---

**Your website is ready to go live!** 🎉

For any questions during deployment, refer to `DEPLOYMENT_INSTRUCTIONS.md` for comprehensive step-by-step guidance.
