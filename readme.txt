=== HDWebmobile Checkout Fields ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: checkout fields, checkout field editor, custom checkout, block checkout, extra fields
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add your own text, dropdown and checkbox fields to checkout. Works on both Classic and Block Checkout, saved to the order and shown in emails.

== Description ==

HDWebmobile Checkout Fields lets you add extra fields to WooCommerce checkout: a gift message, a delivery note, a "leave at the door" checkbox, a dropdown of preferences. Each field can be placed in the contact section, the address section, or the order-notes area, marked required or optional, and is validated on the server.

Fields are registered through WooCommerce's own native Checkout Fields API for the block-based Checkout, and through a traditional hook-based implementation for classic checkout. Both paths save to the same order data, so every value appears correctly in order emails and on the admin Edit Order screen no matter which checkout your store uses.

= Key Features =
* Text, dropdown, and checkbox field types — the exact set WooCommerce's block Checkout supports, so classic and block Checkout render an identical set of fields
* Place each field in the contact section, address section, or order-notes area
* Required or optional, with server-side validation on both checkout types
* Values appear automatically in order emails and on the admin Edit Order screen, using WooCommerce's own order-field display
* No custom JavaScript on the block-based Checkout
* Works for guests and logged-in shoppers alike

= Technical & Security Highlights =
* **Simple, safe field types.** Text, dropdown and checkbox only. There is no file-upload field and no public upload endpoint.
* **Values cleaned and escaped.** Every submitted value is cleaned on save and shown through WooCommerce's own order and email templates.
* **Only shop managers can change fields.**
* **Block and classic Checkout.** On the block-based Checkout it uses WooCommerce's own Checkout Fields API. On the classic checkout it uses the classic hooks. Both save to the same order data.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* No file-upload field type — by design (see above)
* No conditional logic (show field B only if field A is set) in this version
* No per-field pricing — a checkout field never changes the order total; use HDWebmobile Product Options & Add-ons for paid options
* Text fields are capped at 255 characters

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-checkout-fields/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-checkout-fields/) first so it can be fixed.

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-checkout-fields` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Checkout Fields** and add your fields.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. On the block-based Checkout it uses WooCommerce's own Checkout Fields API. On the classic checkout it uses the classic hooks. Both save to the same order data.

= Will it work with my theme? =
It extends WooCommerce's own cart and checkout, so it follows your theme's styling on both classic and block themes.

= Does it send data to external services? =
No. It makes no remote requests and includes no tracking. Everything stays on your site.

== How to Use ==

= 1. Add fields =
On the Checkout Fields tab, give each field a key (lowercase letters, numbers and hyphens), a label, a type (Text, Dropdown, or Checkbox), and a position. For a Dropdown, list the options separated by commas or new lines. Tick "Required" if the shopper must fill it in.

= 2. Customers fill them in at checkout =
The fields appear on both the classic and block-based Checkout in the position you chose. Every value is validated on the server; a required field left blank, or a dropdown value that wasn't one of your options, blocks checkout with a clear message.

= 3. See the values =
Saved values appear on the order confirmation page, in order emails, and on the admin Edit Order screen automatically, since they are stored as standard WooCommerce order fields.

== Screenshots ==

1. The Checkout Fields settings tab under WooCommerce > HDWebmobile.
2. Custom fields on the block-based Checkout.
3. The submitted values on the admin Edit Order screen.

== Changelog ==

= 1.0.0 =
* Initial release: text/dropdown/checkbox checkout fields for classic and block Checkout, capability- and nonce-gated configuration, no file-upload field type, server-side validation of every submission.
