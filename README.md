# Rumble Video QA Tool (Blogger + Render)

This is a public, best-effort QA dashboard. It fetches video links visible in a public Rumble channel page and checks up to 10 isolated Chromium contexts for page/player availability.

## Important limitations
- Rumble does not provide a guaranteed public channel-listing API for every channel. The extractor reads the public HTML returned to the server; pagination, sign-in walls, dynamic content, or anti-bot controls can result in incomplete/empty results.
- The 10 checks are isolated browser contexts running Chromium, not 10 different physical devices or 10 different browser engines.
- Checks do not click Play, seek, loop, or attempt to create views. Loading public video pages may still be reflected in Rumble's normal analytics.
- Use this only for channels/videos you own or are authorized to test, and follow Rumble's terms.
- This ZIP is configured for Render Free and runs 2 isolated Chromium contexts per test to reduce memory pressure. Free instances have limited CPU/RAM, may spin down after inactivity, and are not reliable for sustained browser automation. The first request after sleeping may be slow or time out. Ten concurrent browser sessions are not practical on the Free tier.
- Public access is rate-limited (12 API requests/minute/IP), but a public deployment can still incur hosting costs. Add authentication or a stricter allowlist before sharing widely.

## Deploy to Render
1. Create a GitHub repository and upload all project files.
2. In Render, choose **New > Blueprint** and connect that repository. Render reads `render.yaml`.
3. The Free tier may sleep after inactivity and has limited RAM/CPU; this project therefore limits each test to 2 sessions. Browser startup or tests can still fail if the free instance runs out of memory.
4. Wait for the Docker build and deployment. Open `https://YOUR-SERVICE.onrender.com/`.
5. Test `/health`; it should return `{"ok":true,...}`.

You can also create a Render **Web Service** manually and select Docker. The Dockerfile installs Playwright's browser dependencies via the official Playwright base image.

## Add it to Blogger
1. Replace `YOUR-RENDER-SERVICE.onrender.com` in `BLOGGER-EMBED.html` with your actual Render hostname.
2. In Blogger, open **Layout > Add a Gadget > HTML/JavaScript** (or use an HTML view in a page).
3. Paste the embed snippet and save.
4. Increase/decrease the iframe height to fit your Blogger theme.

## Local run
Requires Node.js 20+ and a compatible Playwright browser environment:
```bash
npm install
npx playwright install chromium
npm start
```
Open `http://localhost:10000`.

## API
- `GET /health`
- `GET /api/videos?url=https%3A%2F%2Frumble.com%2Fc%2FChannel`
- `POST /api/test` JSON body: `{"urls":["https://rumble.com/v..."],"sessions":10}`

The backend validates Rumble hostnames, caps video inputs at 10, rate-limits API calls, and runs only headless Chromium checks.
