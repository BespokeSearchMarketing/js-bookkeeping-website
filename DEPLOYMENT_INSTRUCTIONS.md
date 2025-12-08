# J&S Bookkeeping Services - cPanel Deployment Instructions

## Prerequisites

1. **cPanel hosting account** with:
   - PHP 7.4 or higher
   - Apache with mod_rewrite enabled
   - Email sending capability
   - File Manager or FTP access

2. **Domain name** configured to point to your cPanel hosting

## Step 1: Build the React Application

1. On your local machine or in the Emergent environment, run:
   ```bash
   cd /app/frontend
   yarn build
   ```

2. This creates a `/app/frontend/build` directory with static files

## Step 2: Upload Files to cPanel

### Option A: Using cPanel File Manager

1. Log in to your cPanel account
2. Open **File Manager**
3. Navigate to `public_html` directory
4. Delete any existing files (index.html, etc.)
5. Upload all contents from `/app/frontend/build/` to `public_html/`
6. Create a new folder called `api` in `public_html/`
7. Upload `/app/cpanel_files/api/contact.php` to `public_html/api/`
8. Upload `/app/cpanel_files/.htaccess` to `public_html/`

### Option B: Using FTP

1. Connect to your hosting via FTP client (FileZilla, etc.)
2. Upload all files from `/app/frontend/build/` to `public_html/`
3. Create `api` folder and upload `contact.php`
4. Upload `.htaccess` file

## Step 3: Configure Email

1. In cPanel, go to **Email Accounts**
2. Create an email account (e.g., noreply@yourdomain.com)
3. Edit `/api/contact.php` and update the "From" header:
   ```php
   $headers = "From: noreply@yourdomain.com\r\n";
   ```
4. Ensure your cPanel allows PHP mail() function (most do by default)

## Step 4: Test Your Website

1. Visit your domain in a browser
2. Navigate through all pages (Home, About, Services, FAQs, Contact, Terms)
3. Test the contact form:
   - Fill out the form
   - Submit it
   - Check jandsbookkeeping2020@gmail.com for the email

## File Structure on cPanel

```
public_html/
├── index.html
├── asset-manifest.json
├── favicon.ico
├── logo192.png
├── logo512.png
├── manifest.json
├── robots.txt
├── static/
│   ├── css/
│   │   └── main.*.css
│   ├── js/
│   │   ├── main.*.js
│   │   └── *.chunk.js
│   └── media/
│       └── *.png, *.jpg, etc.
├── .htaccess
└── api/
    └── contact.php
```

## Troubleshooting

### Contact Form Not Working

1. **Check PHP errors**: Edit `contact.php` and ensure error reporting is enabled
2. **Check email logs**: In cPanel, check mail logs for delivery issues
3. **Test PHP mail()**: Create a simple test.php file:
   ```php
   <?php
   mail('your@email.com', 'Test', 'This is a test');
   echo 'Email sent';
   ?>
   ```
4. **Check spam folder**: Test emails might go to spam
5. **Use PHPMailer**: If mail() doesn't work, you may need to use PHPMailer with SMTP

### Pages Not Loading (404 errors)

1. **Check .htaccess**: Ensure it's uploaded and mod_rewrite is enabled
2. **Check file permissions**: Files should be 644, directories 755
3. **Check Apache config**: Contact your hosting support if mod_rewrite isn't enabled

### Images Not Showing

1. **Check file paths**: Ensure all images from `/static/media/` are uploaded
2. **Check external URLs**: Logo and About page image use external URLs - ensure they're accessible

## Custom Domain Setup

If you haven't already:

1. Point your domain's nameservers to your hosting provider
2. Or add A record pointing to your hosting IP
3. Wait 24-48 hours for DNS propagation
4. Install SSL certificate (free Let's Encrypt available in most cPanel)

## Security Recommendations

1. **Install SSL certificate**: Use cPanel's AutoSSL or Let's Encrypt
2. **Remove error reporting**: In production, set `display_errors = 0` in contact.php
3. **Add rate limiting**: Consider adding protection against spam submissions
4. **Keep PHP updated**: Ensure your hosting uses latest PHP version
5. **Regular backups**: Use cPanel's backup feature regularly

## Support

If you encounter issues:

1. Check cPanel error logs
2. Contact your hosting provider's support
3. Verify all files are uploaded correctly
4. Test in different browsers

## Notes

- The website is fully static except for the contact form
- No database is required
- All content (testimonials, FAQs, services) is built into the JavaScript files
- To update content, you'll need to modify the source files and rebuild
