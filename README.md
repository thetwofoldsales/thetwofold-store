# THE TWOFOLD — free static storefront starter

This is a custom, responsive storefront designed for GitHub Pages. It has category filters, product detail dialogs, size/colour selection, a bag, WhatsApp order message generation, optional per-product hosted payment links, optional product videos, and optional interactive GLB/GLTF model viewing.

## Brand details already configured

- Primary WhatsApp orders: +91 9510451637
- Additional contact: +91 9879945589
- Instagram: https://www.instagram.com/thetwofold.studio/
- Supplied logo: assets/thetwofold-logo.webp (used in the header and footer)

## Before publishing

1. Open `config.js` and the primary WhatsApp ordering number and Instagram account are already configured: +91 9510451637 and @thetwofold.studio. The additional contact +91 9879945589 is displayed in the footer. The supplied logo is included at assets/thetwofold-logo.webp.
2. Open `products.json`. The four included products are DEMO PLACEHOLDERS. Replace their names, prices, descriptions, categories, images, sizes and colours with real products before launch.
3. Product images should be publicly accessible HTTPS image URLs. For best results use square or 4:5 images, ideally 1200px or larger. You can also place image files in `assets/` and use paths such as `assets/your-product-front.jpg`.
4. For additional product images, add URLs to `gallery` as an array. For a product video, set `video` to a hosted MP4 URL. For an interactive 3D garment, set `model3d` to a hosted `.glb` or `.gltf` URL. A 3D model must be created/exported separately; this website displays it but does not create the model.
5. For online payment, create a hosted payment link for each item/variant with your payment provider (for example, Razorpay Payment Links, subject to account approval and fees) and paste it into that product's `paymentLink`. The Buy Now button will open that secure hosted checkout. The current bag checkout is WhatsApp-based; multi-item online checkout needs a secure server-side payment integration and must not use secret API keys in this public repository.

## Add or update products

Edit `products.json`. Copy an existing product object, give it a unique `id`, and update its fields. Valid categories are `Men`, `Women`, and `Unisex`. Set `isNew` to `true` to show it in New Arrivals. Commit the change to GitHub; GitHub Pages will redeploy the site automatically.

Product fields:
- `id`: unique short identifier
- `name`, `category`, `subcategory`, `price`, `description`
- `image`: main product image URL/path
- `gallery`: optional array of extra image URLs
- `colours`, `sizes`: arrays of selectable options
- `tag`: optional small product label
- `isNew`: true/false
- `video`: optional hosted MP4 URL
- `model3d`: optional hosted GLB/GLTF URL
- `paymentLink`: optional hosted payment URL

## Publish free with GitHub Pages

1. Create/sign in to a GitHub account.
2. Create a public repository named `thetwofold-store`.
3. Upload all files and the `assets` folder from this project (keep the folder structure).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for the Pages deployment. Your free site URL will look like `https://YOUR-USERNAME.github.io/thetwofold-store/`.

## Important limitations

- GitHub Pages is static hosting. It does not provide a secure private admin panel or database. The easiest no-cost daily update method is editing `products.json` in GitHub's browser editor and committing the change. Do not put passwords, private keys, customer data or payment secrets in this repository.
- GitHub Pages does not provide a custom `.com` domain for free; the default GitHub URL has no website-builder watermark.
- WhatsApp checkout sends an order request; it does not collect payment or guarantee stock.
- Hosted payment links are the easiest first online-payment option. For a true cart payment covering multiple products in one transaction, add a secure backend after launch.
- The interactive viewer needs a real 3D garment model in GLB/GLTF format. The product detail page shows it automatically when `model3d` is populated.

## Homepage refresh
The homepage now uses the supplied THE TWOFOLD logo, a locally stored generated studio campaign image (`assets/home-campaign.png`), updated hero copy, and three Men / Women / Unisex department tiles. Replace the campaign image with your own approved product photography when available.

## Mobile + laptop product management (Sveltia CMS)

A browser-based product editor is included in `/admin/`. It is designed for phone and laptop use and edits `products.json` in the connected GitHub repository. Product images, gallery images, product videos and GLB/GLTF model files are uploaded into `assets/uploads/`.

### Important setup still required

1. Create a GitHub repository named `thetwofold-store` and upload the full website folder to the `main` branch.
2. In `admin/config.yml`, replace `YOUR_GITHUB_USERNAME` in `backend.repo`, `site_url`, and `display_url` with the GitHub account/repository owner.
3. Publish the site using GitHub Pages.
4. Open `https://YOUR_GITHUB_USERNAME.github.io/thetwofold-store/admin/` on a phone or laptop. Sign in using the GitHub token option. Generate a fine-grained personal access token for this repository only, with Contents read/write permission. Do not paste the token into website files or share it with anyone. Keep it private and revoke it in GitHub if it is ever exposed.
5. Test by adding one draft product before replacing all sample products.

The admin editor is included, but it is not connected to your live GitHub repository until you complete the repository and sign-in setup. The CMS uses Sveltia CMS; its GitHub backend requires an account with write access to the repository. See https://sveltiacms.app/docs/backends/github and https://sveltiacms.app/docs/start .
