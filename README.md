# Robofrags checkout setup

The site is hosted on GitHub Pages. The bag saves selections in the visitor's browser. After a product has a live Payment Link, its page and its row in the bag show a Buy on Stripe button. Each button opens a separate hosted checkout.

## Turn on an item

1. In the owner's Stripe Dashboard, create the product and its one-time price. Create a Payment Link for that exact product, size, and price.
2. Set shipping destinations and rates, collect the shipping address, and configure taxes and receipts as appropriate. Enable quantity adjustment in Stripe if buyers can order multiples of the same fragrance.
3. Test in Stripe's sandbox. In a local copy of the site, use the generated test link to check the redirect and checkout. The public site ignores test links.
4. Send the public live Payment Link and the corresponding fragrance name to the site maintainer. The maintainer adds the URL to that product's entry in the paymentLinks map at the top of app.js. Keep Stripe credentials and secret keys out of the public repository.
5. After deployment, open the product page and bag and confirm the hosted checkout displays the expected product, size, price, quantity, and shipping options. Fulfill orders using the payment status in Stripe.

The choose-three discovery set stays in preview until checkout can pass the three selections to fulfillment. A single checkout for the entire bag would require a server or hosted cart that creates a Stripe Checkout Session from validated products and quantities.

[Stripe Payment Links documentation](https://docs.stripe.com/payment-links)
