SPORT CLUB CHRISTMAS EVENT 2026 WEBSITE
Files: index.html (main menu), checkin.html (camera QR scan), participants.html (attendance/manual entry), exchange.html (gift draw), styles.css, app.js, data.js.

Upload ALL files to the root of your GitHub repository. Enable GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).

QR codes should contain IDs SC26-001 through SC26-031, matching the participant order in data.js. The camera scanner uses the html5-qrcode library from a CDN and requires internet, HTTPS, and camera permission.

IMPORTANT LIMITATION: Data is saved in localStorage in the browser on each device. It does not synchronize between phones/computers. For shared live check-in and draw results across devices, connect a hosted database/backend (e.g. Firebase or Supabase) before the event. Draw is a random derangement: each participant gives to one other participant, each recipient is unique, and nobody is assigned themselves.
