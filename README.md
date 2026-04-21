# BrightClean Website

A professional cleaning service website for Lagos, Nigeria.

## Files
```
brightclean/
├── index.html       ← main page
├── css/
│   └── style.css    ← all styles
├── js/
│   └── main.js      ← interactions & animations
├── vercel.json      ← Vercel config
└── README.md
```

## How to deploy on Vercel

### Option A – Drag & drop (easiest, no account needed)
1. Go to https://vercel.com/new
2. Sign up / log in (free)
3. Click **"Deploy without a Git repository"** → drag the entire `brightclean` folder
4. Click **Deploy** → your site is live in ~30 seconds!

### Option B – GitHub (recommended for updates)
1. Create a free GitHub account at https://github.com
2. Create a new repository called `brightclean`
3. Upload all these files to the repo
4. Go to https://vercel.com → **Add New Project** → Import from GitHub
5. Select your repo → click **Deploy**
6. Any time you push changes to GitHub, Vercel auto-redeploys

## Customising the site

### Change business details
Open `index.html` and search for:
- `BrightClean` → your business name
- `0801 234 5678` → your real phone number
- `hello@brightclean.ng` → your real email
- `https://wa.me/2348012345678` → your real WhatsApp number (international format)
- Prices in ₦ → your real prices

### Connect the booking form
The form currently simulates a submission. To get real emails:
1. Go to https://formspree.io → create a free account
2. Create a form → copy your form endpoint (looks like `https://formspree.io/f/xxxxxx`)
3. In `js/main.js`, replace the `setTimeout` block with a real fetch:

```js
const data = new FormData(form);
await fetch('https://formspree.io/f/YOUR_ID', {
  method: 'POST',
  body: data,
  headers: { Accept: 'application/json' }
});
```

### Change colours
Open `css/style.css` and edit the `:root` variables at the top.

## Custom domain
In Vercel dashboard → your project → **Settings → Domains** → add your `.ng` domain.
