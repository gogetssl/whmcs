<p align="center">
  <a href="https://www.gogetssl.com"><img src="assets/gogetssl-logo.png" alt="GoGetSSL" width="270"></a>
</p>

<h1 align="center">GoGetSSL Module for WHMCS</h1>

<p align="center">
  Sell SSL certificates from your own WHMCS, under your own brand, at your own prices.<br>
  Free for GoGetSSL resellers.
</p>

<p align="center">
  <a href="https://ggssl.com/cdn/releases/ggsmodule/GoGetSSL_Module_2.15.1.zip"><b>Download 2.15.1</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/gogetssl/whmcs/wiki/Quick-Start">Quick Start</a> &nbsp;·&nbsp;
  <a href="https://github.com/gogetssl/whmcs/wiki">Documentation</a> &nbsp;·&nbsp;
  <a href="https://github.com/gogetssl/whmcs/releases">Releases</a> &nbsp;·&nbsp;
  <a href="https://github.com/gogetssl/whmcs/issues/new">Report an issue</a>
</p>

***
**Requires:** PHP 8.1+ and WHMCS 8.6+, fully compatible with WHMCS 9.x. Using the older SSLCENTERWHMCS addon? The module [migrates it for you](https://github.com/gogetssl/whmcs/wiki/Migration-from-the-Legacy-Module).
***

![GoGetSSL Module dashboard](assets/dashboard.png)

The GoGetSSL Module connects WHMCS to your GoGetSSL reseller account. Your clients order and pay in WHMCS like for any other product. The module buys the certificate from GoGetSSL, guides your client through setup and domain validation, and delivers the certificate. After that it takes care of reissues, renewals and reminders, so you don't have to do them by hand.

## Best features

### Get started in minutes
- **Setup wizard**: checks your server, connects your GoGetSSL account and imports your first products with prices, step by step.
- **One-click migration** from the legacy SSLCENTERWHMCS addon: products, orders, subscriptions and settings move over with backups, and can be rolled back for 14 days, until the first new order or renewal.
- **Import existing orders** placed directly at GoGetSSL, so they are managed from WHMCS too.

### Prices that protect your margin
- **Catalogue sync**: new GoGetSSL products and price changes reach WHMCS automatically.
- **Automatic pricing** with a margin, a minimum profit per sale, price rounding and alerts when a price falls below your cost.
- **Client markups**: discounts or premiums for chosen clients, chosen products, or both, without touching your base prices.
- One-time and recurring billing, multi-year orders, SAN / UCC / wildcard support.

### The whole certificate lifecycle, automated
- **Guided client setup**: built-in CSR generator, all validation methods (e-mail, DNS, HTTP / HTTPS file) and a live validation status page.
- **Automatic delivery** in every format the client needs, plus self-service reissue and validation method changes.
- **Renewals and reminders**: renewal invoices, renewal into the existing order and expiry e-mails at the times you choose.
- **AutoInstall SSL for cPanel**: creates the key and CSR, validates, installs, and later reissues and renews the certificate on the client's cPanel account by itself.

### More than SSL
- **ACME and Plan + Automate** subscriptions for automated certificate management.
- **S/MIME** e-mail certificates, **Code Signing** (including hardware tokens), **LEI codes** and **Public IP SSL**.
- **CodeGuard** website backup through an optional TheSSLStore connection.

### Visibility and control
- **Dashboard** with certificates in progress, sales, margin and cron health.
- **Reports and statistics**, a **certificate log** for every order and e-mail alerts when something needs your attention.
- **Send report**: e-mails the module log and system details to GoGetSSL support in one click, for faster help.

### Your brand, your language
- Fully white-labelled: your clients see your company, not ours.
- Editable **e-mail templates** with per-language texts.
- Client area in **English, German, French, Spanish, Czech and Danish**; add your own translations without losing them on update.

### Safe updates
- **One-click updates** from the admin area. Every release is **signed** and verified file by file; if the new version does not start, the previous one is restored automatically.

## Get started

1. **Have a GoGetSSL reseller account.** [Sign up at GoGetSSL](https://www.gogetssl.com) if you don't have one yet.
2. **Get your API credentials.** You need the **Partner Code** and **Auth Token** from the API section of your GoGetSSL account ([Settings: API](https://github.com/gogetssl/whmcs/wiki/Settings-API)).
3. **Download and install.** Get the [latest ZIP](https://ggssl.com/cdn/releases/ggsmodule/GoGetSSL_Module_2.15.1.zip), upload the `modules` folder to your WHMCS root and activate **GoGetSSL Module** under *System Settings > Addon Modules* ([Installation](https://github.com/gogetssl/whmcs/wiki/Installation)).
4. **Follow the setup wizard.** It connects your account and imports products. Then add the [cron line](https://github.com/gogetssl/whmcs/wiki/CRON-Jobs) and place one test order ([Quick Start](https://github.com/gogetssl/whmcs/wiki/Quick-Start)).

## Documentation

The [Wiki](https://github.com/gogetssl/whmcs/wiki) covers everything, from a 5-minute [How It Works](https://github.com/gogetssl/whmcs/wiki/How-It-Works) and [Best Practices](https://github.com/gogetssl/whmcs/wiki/Best-Practices) to every setting and a [Troubleshooting](https://github.com/gogetssl/whmcs/wiki/Troubleshooting) guide.

Release notes for every version are on the [Releases](https://github.com/gogetssl/whmcs/releases) page.

## Suggestions, bugs, new features

We welcome feature requests, suggestions and bug reports. [Open an issue](https://github.com/gogetssl/whmcs/issues/new) and tell us what you need, or contact GoGetSSL support from the **Help** panel on the module dashboard.

## License

This project is licensed under the [MIT License](LICENSE).
