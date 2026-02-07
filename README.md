# Valentine's Day Proposal PWA 💝

A beautiful, premium Progressive Web App to ask your special someone to be your Valentine!

## ✨ Features

- **Premium Tiffany-style typography** with elegant Playfair Display font
- **Animated gradient background** (pink, blue, purple) with dark frosted glass overlay
- **Floating SVG doodles** that drift across the screen
- **Glowing Yes button** with radial pulse animation
- **Trick No button** that jumps to random positions when clicked and occasionally vanishes
- **Background music support** with fade-in and auto-pause when tab is hidden
- **"Now playing" indicator** with animated music bars
- **Sweet appreciation message** with floating hearts after clicking Yes
- **Mobile-first, PWA-ready** for installation on home screen

## 📁 Files

- `valentines-proposal.html` - Main HTML file
- `manifest.json` - PWA manifest
- `sw.js` - Service worker for offline support
- `music.mp3` - Your background music (YOU NEED TO ADD THIS)

## 🎵 Adding Your Music

1. Choose a romantic song (MP3 format)
2. Name it `music.mp3`
3. Place it in the same folder as `valentines-proposal.html`

## 🚀 Deploying to Vercel

### Method 1: Vercel CLI (Recommended)

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Navigate to your project folder:
```bash
cd path/to/your/project
```

3. Deploy:
```bash
vercel
```

4. Follow the prompts:
   - Set up and deploy? **Y**
   - Which scope? Choose your account
   - Link to existing project? **N**
   - Project name? (enter a name or press enter)
   - In which directory is your code located? **.**
   - Want to modify settings? **N**

5. Your site will be live! Vercel will give you a URL.

### Method 2: Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Sign up/login with GitHub, GitLab, or email
3. Click "Add New" → "Project"
4. If using Git:
   - Import your repository
   - Vercel will auto-detect settings
   - Click "Deploy"
5. If uploading directly:
   - Drag and drop your folder
   - Click "Deploy"

## 📱 Installing as PWA

After deployment, your girlfriend can install it on her phone:

### iPhone:
1. Open the URL in Safari
2. Tap the Share button (square with arrow)
3. Scroll down and tap "Add to Home Screen"
4. Tap "Add"

### Android:
1. Open the URL in Chrome
2. Tap the three dots menu
3. Tap "Add to Home Screen" or "Install App"
4. Tap "Add"

## 🎨 Customization Tips

### Change the question:
Edit line 220 in `valentines-proposal.html`:
```html
<h1 class="headline">Will You Be My Valentine?</h1>
```

### Change the appreciation message:
Edit line 239:
```html
<p>Your custom message here...</p>
```

### Adjust colors:
The gradient colors are defined around line 23. You can modify the gradient:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 25%, #f093fb 50%, #4facfe 75%, #00f2fe 100%);
```

## 💡 Pro Tips

- Test on your phone before sending to make sure music works
- Keep the MP3 file under 5MB for faster loading
- Consider using a romantic, non-copyrighted song
- Share the link through a messaging app for best effect
- The site works offline after first visit (thanks to PWA)

## 🎯 How It Works

1. She opens the link
2. Music fades in on first tap
3. "Yes" button shows appreciation message with hearts
4. "No" button runs away from her cursor (she has no choice! 😄)
5. Music auto-pauses if she switches tabs
6. Can be installed to home screen like a real app

Good luck! 💖
