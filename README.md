# RustChain Network Status Page

Real-time monitoring dashboard for RustChain network health.

## Features

✅ **Must Have (Completed):**
- Single HTML page (GitHub Pages compatible)
- Status of 3 attestation nodes (green/red indicators)
- Active miner count with architecture breakdown
- Current epoch number + time until next settlement
- Auto-refresh every 60 seconds
- Mobile responsive design

## Quick Start

### Option 1: GitHub Pages (Recommended)

1. Enable GitHub Pages in your repository settings
2. Push `index.html` to `gh-pages` branch
3. Access at `https://yourusername.github.io/rustchain-status`

### Option 2: Local Testing

```bash
# Using Python
python3 -m http.server 8000

# Using Node.js
npx serve .

# Open in browser
http://localhost:8000
```

### Option 3: Netlify/Vercel

Drag and drop the `rustchain_status_page` folder to Netlify Drop or deploy to Vercel.

## API Endpoints

The status page fetches data from:

- `https://50.28.86.131/health` - Node health status
- `https://50.28.86.131/api/miners` - Active miners list
- `https://50.28.86.131/epoch` - Epoch information
- `https://50.28.86.131/api/blocks?limit=10` - Recent blocks

## Configuration

Edit the `CONFIG` object in `index.html`:

```javascript
const CONFIG = {
    nodeUrl: 'https://50.28.86.131',
    refreshInterval: 60000, // 60 seconds
    nodes: [
        { name: 'Node 1 (Primary)', url: 'https://50.28.86.131' },
        { name: 'Node 2', url: 'https://50.28.86.132' },
        { name: 'Node 3', url: 'https://50.28.86.133' }
    ]
};
```

## CORS Handling

If you encounter CORS issues when fetching from the node API:

### Solution 1: Proxy Server

Create a simple proxy (e.g., using Cloudflare Workers):

```javascript
export default {
  async fetch(request) {
    const url = new URL(request.url);
    const target = url.searchParams.get('url');
    return fetch(target);
  }
};
```

### Solution 2: Same Origin

Host the status page on the same domain as the node API.

### Solution 3: Configure Node

Add CORS headers to the RustChain node API responses.

## Screenshots

### Desktop View
![Desktop](screenshots/desktop.png)

### Mobile View
![Mobile](screenshots/mobile.png)

## Technologies

- **HTML5** - Semantic structure
- **Tailwind CSS** - Styling via CDN
- **Chart.js** - Architecture distribution chart
- **Vanilla JavaScript** - No framework dependencies
- **Fetch API** - HTTP requests

## File Structure

```
rustchain_status_page/
├── index.html          # Main status page (single file)
├── README.md           # This file
└── screenshots/        # Screenshots (optional)
```

## Auto-Refresh

The page automatically refreshes data every 60 seconds. Manual refresh button available in footer.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Troubleshooting

### All nodes showing offline

1. Check if node API is accessible: `curl -k https://50.28.86.131/health`
2. Verify CORS configuration
3. Check browser console for errors

### Chart not displaying

1. Ensure Chart.js CDN is loading
2. Check browser console for JavaScript errors
3. Verify miner data is being fetched

### Mobile layout issues

1. Clear browser cache
2. Try different mobile browser
3. Check viewport meta tag

## License

MIT License - Feel free to use and modify.

## Bounty

**Issue:** [#38 - Public RustChain Network Status Page](https://github.com/Scottcjn/rustchain-bounties/issues/38)  
**Reward:** 25 RTC  
**Status:** ✅ Completed

---

**Author:** @soongtv  
**Date:** 2026-03-15  
**Version:** 1.0.0
