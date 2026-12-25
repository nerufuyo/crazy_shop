<img src=".github/banner.jpg" alt="Crazy Shop, in a pile of sale stickers: 50% off, ends in 00:02:14, 10 categories" width="100%">

# Crazy Shop

A marketplace app in the loud Indonesian style: flash sales, countdowns, "Segera Habis" (almost gone) and a category for everything. It's a Flutter UI with sample products and no backend.

**A walk through the shop**

Start at **Feed**. Ten categories from Electronics to Finance sit in tabs along the top, with the Crazy Discount flash sale below. The heart tab is the wishlist, product cards with a "+ Keranjang" (add to cart) button.

The search bar opens its own page, and a search leads to results split into Product and Mart. Behind the menu icon is the account page, with a Gold Member Pass, activity shortcuts and settings.

**Open the shop**

```sh
flutter pub get
flutter run
```

Pictures load from the web, so you need a connection.

**Good to know:** products, prices and the countdown are fixed text in the widgets, and search doesn't filter them. Home, Inbox and Transaction are placeholders, and there is no cart or checkout.
