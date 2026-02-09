# HerTech Platform - GitHub Pages Deployment Guide

A platform connecting women with female & female-friendly technicians (HVAC, electrical, plumbing, etc.)

## 🚀 Quick Deploy to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** button in top right → **New repository**
3. Name it whatever you want (e.g., `hertech-platform`)
4. Make it **Public** (required for free GitHub Pages)
5. Click **Create repository**

### Step 2: Upload Your Files

**Option A: Upload via GitHub Website (Easiest)**

1. On your new repo page, click **uploading an existing file**
2. Drag and drop the `index.html` file from this folder
3. Scroll down and click **Commit changes**

**Option B: Use Git Command Line**

```bash
# In your project folder
git init
git add index.html
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. In your repo, click **Settings** (top right)
2. In the left sidebar, click **Pages**
3. Under **Source**, select:
   - Branch: **main**
   - Folder: **/ (root)**
4. Click **Save**

### Step 4: Visit Your Live Site! 🎉

Your site will be live at:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

It might take 1-2 minutes to deploy. Refresh the Settings → Pages section to see the green checkmark and live URL.

## 📁 What's Included

- `index.html` - Complete standalone React app (no build step needed!)
  - Uses React via CDN
  - Tailwind CSS for styling
  - All icons embedded inline
  - Fully functional UI with mock data

## 🎨 Customization

The site is a single HTML file, so you can edit it easily:

### Change Colors
Find this section in `index.html`:
```javascript
// Search for "purple-600" and replace with your color
// Example: "blue-600", "green-600", "teal-600"
```

### Update Company Name
Find "HerTech" in the file and replace with your brand name

### Add Real Data
Replace the mock `technicians` array with real data from your database/API

## 🔄 Making Updates

1. Edit `index.html` locally
2. Commit and push to GitHub:
```bash
git add index.html
git commit -m "Updated design"
git push
```
3. Changes go live automatically in 1-2 minutes!

## 📱 Features

- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Search and filter technicians
- ✅ Detailed profile views
- ✅ Trust badges and verification indicators
- ✅ Clean, professional design
- ✅ No build step required
- ✅ Works offline after first load

## 🛠 Next Steps

This is an MVP frontend. To make it production-ready, you'll want to:

1. **Backend**: Add a database (Firebase, Supabase, PostgreSQL)
2. **Authentication**: User login/signup (Auth0, Firebase Auth)
3. **Booking System**: Calendar integration (Calendly API, custom)
4. **Payments**: Stripe or Square integration
5. **Reviews**: Real review system with moderation
6. **Messaging**: In-app chat between users and technicians
7. **Geolocation**: Map view and distance calculations
8. **Email Notifications**: SendGrid, Mailgun, etc.

## 💡 Pro Tips

- **Custom Domain**: You can add a custom domain in Settings → Pages
- **Analytics**: Add Google Analytics by inserting the script in `<head>`
- **SEO**: Update the `<title>` and add meta tags for better SEO
- **Performance**: The site is already optimized, but you can add service workers for PWA capabilities

## 🐛 Troubleshooting

**Site not showing up?**
- Make sure the repo is public
- Check that GitHub Pages is enabled in Settings
- Wait 2-3 minutes and clear your browser cache

**Changes not appearing?**
- Hard refresh: Cmd+Shift+R (Mac) or Ctrl+Shift+R (Windows)
- Check that your commit was pushed to the main branch

## 📞 Need Help?

Feel free to iterate and build on this! This is your foundation - now make it yours. ✨
