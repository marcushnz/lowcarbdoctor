LOW CARB DOCTOR WEBSITE - HOW TO PUT IT LIVE ON lowcarbdoctor.net
=================================================================

Files in this folder (upload ALL of them):
  index.html   - the website
  marcus.jpg   - your portrait
  cover.jpg    - The Food Fix cover
  CNAME        - tells GitHub to use lowcarbdoctor.net
  .nojekyll    - tells GitHub to serve the files as they are (hidden file on Mac)

STEP 1 - Create the repository on GitHub
  1. Sign in at github.com (same account as booklaunch.co.nz is fine).
  2. Click "+" (top right) > "New repository".
  3. Name it: lowcarbdoctor   - set it to Public - click "Create repository".
  4. Click "uploading an existing file", drag in all the files above,
     then click "Commit changes".
     (On a Mac, press Cmd+Shift+. in Finder to see the hidden .nojekyll file.)

STEP 2 - Turn on GitHub Pages
  1. In the repository: Settings > Pages.
  2. Source: "Deploy from a branch". Branch: main, folder: / (root). Save.
  3. Under "Custom domain" enter: lowcarbdoctor.net   - Save.

STEP 3 - Point the domain at GitHub (at your registrar or in Cloudflare DNS)
  Add these records for lowcarbdoctor.net:
    Type A      Name @     Value 185.199.108.153
    Type A      Name @     Value 185.199.109.153
    Type A      Name @     Value 185.199.110.153
    Type A      Name @     Value 185.199.111.153
    Type CNAME  Name www   Value YOUR-GITHUB-USERNAME.github.io
  If you use Cloudflare, set these records to "DNS only" (grey cloud) at first.

STEP 4 - Switch on HTTPS
  Back in Settings > Pages, wait until the domain check shows a green tick
  (can take from a few minutes up to 24 hours), then tick "Enforce HTTPS".

STEP 5 - Check it
  Open https://lowcarbdoctor.net on your computer, phone and iPad.

STILL TO DO
  - Newsletter box: send Claude your Brevo form link; you'll get an updated
    index.html to upload over the old one (Add file > Upload files).
  - hello@lowcarbdoctor.net (footer): set up free email forwarding to your
    Outlook, e.g. Cloudflare Email Routing, or the forwarding at your registrar.

TO UPDATE THE SITE LATER
  Upload the changed file(s) to the same repository; the live site updates
  within a minute or two.
