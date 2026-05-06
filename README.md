# Delivery Alerts Online

This folder is ready for free hosting on Vercel.

## Deploy

1. Create a free account at Vercel.
2. Create a new project.
3. Upload or connect this `online` folder.
4. Add environment variables if you want live tracking:

```bash
AFTERSHIP_API_KEY=your-aftership-key
AFTERSHIP_API_VERSION=2026-01
LIVE_LOOKUP_LIMIT=25
```

or:

```bash
EASYPOST_API_KEY=your-easypost-key
TRACKING_PROVIDER=easypost
```

5. Open the Vercel website URL.

## Notes

- CSV and TSV files are analyzed in the browser.
- Delivered orders are excluded.
- Stale update alerts default to 10 days.
- Product name and variation filters are included.
- `/api/track` protects your courier API key on the server side.
