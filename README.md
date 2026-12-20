# Fits4Him Storefront

Static storefront for Fits4Him Christian streetwear.

## Included
- `index.html` - storefront page (product mockups are embedded in the HTML)
- `assets/fits4him-logo-white.svg` and `assets/fits4him-logo-black.svg` - scalable brand marks
- `favicon.svg` - browser tab icon
- `assets/hoodies/` - 15 individual hoodie mockup images from the supplied collection image

## Deploy to Cloudflare Pages
1. Push this repository to GitHub.
2. In Cloudflare, open **Workers & Pages** and choose **Create application** > **Pages** > **Connect to Git**.
3. Select the GitHub repository.
4. Choose **None** for the framework preset.
5. Leave the build command empty and set the build output directory to `/` (the repository root, shown as `.` in some interfaces).
6. Deploy. Future pushes to the production branch trigger new deployments.

This is a static storefront prototype. Checkout/payment processing, inventory, shipping, and order management are not connected yet.
