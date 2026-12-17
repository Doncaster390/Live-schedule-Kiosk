# Live Schedule kiosk pages

This public repository hosts only the unattended display pages and their shared
schedule client. The application dashboard and its source repository remain
private.

The pages read schedules from the configured backend's public read endpoints.
Open the site homepage and enter the backend API base URL from the signed-in
dashboard to create live display links. You can also open links from the
dashboard directly; each link must include the backend API URL:

- `card_view.html?team=DC&api=<backend-api-base>`
- `card_view.html?team=CDC&api=<backend-api-base>`
- `index_display.html?api=<backend-api-base>`

The API base URL is not a credential. Schedule and safety-badge data returned
by the backend are public to anyone who can access these pages.
