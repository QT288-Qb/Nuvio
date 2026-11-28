# Nuvio on Netlify

Audius works with no setup. Jamendo needs a free client ID.

1. Get a Jamendo client ID at devportal.jamendo.com (free, non-commercial use).
2. Push this folder to a GitHub repo, then in Netlify choose Add new site > Import an existing project.
   Build command: leave empty. Publish directory: .
3. Site configuration > Environment variables > add JAMENDO_CLIENT_ID = your ID, then redeploy.

CLI alternative: npm i -g netlify-cli, then netlify env:set JAMENDO_CLIENT_ID YOUR_ID and netlify deploy --prod.
Without the key the app still plays Audius and your uploads.
