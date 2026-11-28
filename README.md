# Ray Nails Salon website

Static one-page site for **Ray Nails Salon** (1617795 B.C. LTD.), Suite A, 225 Canada Avenue, Duncan, BC.
Built for GitHub Pages at https://ray-nails-salon.github.io/

## Files
- `index.html` – the whole site (HTML, CSS, JS in one file)
- `images/logo.png` – Ray gold logo
- `images/salon/` – salon interior photos (`salon-00.jpg` is the hero background)
- `images/gallery/` – nail photos `nails-01.jpg` … `nails-23.jpg`

## Publish on GitHub Pages
1. Create a GitHub account/organization named `ray-nails-salon`.
2. Create a public repository named exactly `ray-nails-salon.github.io`.
3. Upload everything in this folder (keep the `images/` folder structure) and commit.
4. Settings → Pages → Source: "Deploy from a branch", Branch: `main` / root.
5. The site is live at https://ray-nails-salon.github.io/ within a few minutes.

## Things to edit
- **Phone, email, hours, closed days**: search `250-880-6979`, `raynailsalon.duncan@gmail.com`
  and `10:00 am – 6:00 pm` in `index.html`, and update the `SALON` settings at the top of the `<script>`.
- **Prices**: the menu cards (`id="tab-..."`) and the booking `<select id="bkService">`.
- **Automatic booking emails (optional)**: get a free key at https://web3forms.com using the salon
  email, and paste it into `const W3F_KEY = '';`. Without a key, the booking button opens the
  customer's email app with the request pre-filled.
- **Gallery**: add `nails-24.jpg` etc. to `images/gallery/` and change `i <= 23` in the script.
