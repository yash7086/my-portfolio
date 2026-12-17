# STRAVIK® — Independent Creator Portfolio

A responsive, four-page creator portfolio for Yash Richhiya. Built with semantic HTML, CSS and vanilla JavaScript. The positioning is intentionally category-flexible: the work can grow across lifestyle, products, food, style, wellness, travel, technology and other creative fields. It is not positioned as a tech-only UGC portfolio.

## Run locally
1. Extract the ZIP.
2. Open the `stravik` folder in VS Code.
3. Open `index.html` with Live Server (or any static local server).

## Pages
- `index.html` — creator-led homepage and selected vertical work
- `work.html` — filterable portfolio with 9:16 video preview modal
- `about.html` — creator story and creative approach
- `enquiry.html` — broad project enquiry form

## Add your portrait
Place a real portrait at `assets/images/yash-portrait.jpg`. The current portrait artwork is a designed placeholder, not a photograph. Replace the `.portrait-art` element on the homepage and about page with an image, e.g. `<img src="assets/images/yash-portrait.jpg" alt="Yash Richhiya, creator behind STRAVIK">`.

## Add your vertical videos
1. Add MP4 files to `assets/videos/`.
2. Open `js/portfolio.js` and replace each project's `video` path with the matching file.
3. Replace the designed placeholder artwork on the work cards with poster images or video thumbnails as your real work is ready.
4. Keep videos vertical (9:16). The preview modal uses a vertical frame and `object-fit: contain`.

The six projects are independent concept placeholders. They are not client campaigns and must be replaced/updated with real work as it becomes available.

## Configure contact details
Replace `hello@stravik.com` and the Instagram URL/handle with your actual contact details.

## Connect the enquiry form
Create a form at https://formspree.io/ and replace `https://formspree.io/f/YOUR_FORM_ID` in `enquiry.html` with your real endpoint. Test a submission before publishing. The form intentionally does not show a false success message when it is unconfigured.

## Design direction
- Creator-led, not tied to one industry or category.
- Editorial typography, warm mineral palette, restrained motion and strong whitespace.
- 9:16 vertical video is the primary portfolio format.
- One clear navigation CTA: Enquiry.
- No invented clients, testimonials, campaign results or brand partnerships.

## Before publishing
- Add real portrait and finished videos.
- Replace placeholder email/social links.
- Configure and test Formspree.
- Check mobile layout and video playback on your phone.
- Add real poster images and meaningful alt text.
- Deploy to Netlify, Vercel or GitHub Pages and connect your domain.
