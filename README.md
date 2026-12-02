<div align="center">

# 📧 Disposable Email Blocklist

**A clean, daily-updated list of disposable (temporary) email domains.**
Stop fake signups, spam accounts and free-trial abuse before they reach your database.

[![Domains](https://img.shields.io/badge/domains-149%2C000%2B-orange)](disposable_email.txt)
[![Updated daily](https://img.shields.io/badge/updated-daily-brightgreen)](../../actions)
[![Last commit](https://img.shields.io/github/last-commit/eramitgupta/disposable-email)](../../commits/main)
[![Stars](https://img.shields.io/github/stars/eramitgupta/disposable-email?style=social)](../../stargazers)

</div>

---

## Contents

- [What is it?](#what-is-it)
- [Files](#files)
- [Quick start](#quick-start)
- [Ready-made packages](#ready-made-packages)
- [Use cases](#use-cases)
- [How the list is built](#how-the-list-is-built)
- [Contributing](#contributing)
- [Support](#support)

---

## What is it?

Disposable email services hand out throwaway inboxes that people use to:

- create spam or bot accounts
- abuse free trials, coupons and referral rewards
- get past email verification
- hide behind anonymous identities

This repository combines several trusted open-source lists into **one normalized, duplicate-free blocklist** with **<!-- domain-count -->149,000+<!-- /domain-count --> domains**. A GitHub Action rebuilds it **every day**, so you always get fresh data without maintaining anything yourself.

---

## Files

| File | Format | Use it for |
| --- | --- | --- |
| [`disposable_email.txt`](disposable_email.txt) | Plain text, one domain per line | The simplest option for almost any language |
| [`disposable_email.json`](disposable_email.json) | JSON | Apps and tools that prefer to parse JSON |
| [`manual_domains.txt`](manual_domains.txt) | Plain text, one domain per line | Hand-added domains that survive every daily rebuild |

Preview of `disposable_email.txt`:

```text
mailinator.com
tempmail.net
10minutemail.com
guerrillamail.com
```

Every domain is lowercase, trimmed and unique, with no comments or empty lines.

---

## Quick start

Always use the raw file, and cache it on your side instead of downloading it on every request.

```text
https://raw.githubusercontent.com/eramitgupta/disposable-email/main/disposable_email.txt
https://raw.githubusercontent.com/eramitgupta/disposable-email/main/disposable_email.json
```

**Download it**

```bash
curl -fsSL -o disposable_email.txt \
  https://raw.githubusercontent.com/eramitgupta/disposable-email/main/disposable_email.txt
```

**Check an email (Python)**

```python
blocked = set(open("disposable_email.txt").read().split())

def is_disposable(email: str) -> bool:
    domain = email.rsplit("@", 1)[-1].strip().lower()
    parts = domain.split(".")
    # Also catch subdomains such as inbox.mailinator.com
    return any(".".join(parts[i:]) in blocked for i in range(len(parts) - 1))
```

**Check an email (JavaScript)**

```js
const res = await fetch(
  "https://raw.githubusercontent.com/eramitgupta/disposable-email/main/disposable_email.txt"
);
const blocked = new Set((await res.text()).split("\n").filter(Boolean));

const isDisposable = (email) => {
  const parts = email.split("@").pop().trim().toLowerCase().split(".");
  return parts.some((_, i) => i < parts.length - 1 && blocked.has(parts.slice(i).join(".")));
};
```

> [!TIP]
> Refresh your local copy once a day, which matches how often the list changes.

---

## Ready-made packages

Prefer not to wire it up yourself? These packages are built on this blocklist and add validation rules, caching, syncing and more.

### Laravel (PHP): `erag/laravel-disposable-email`

For Laravel 10, 11, 12 and 13.

```bash
composer require erag/laravel-disposable-email
```

- ✅ Validation rule, helper, facade and Blade directives
- ✅ Custom blacklist and whitelist
- ✅ Automatic sync from this list, caching and domain statistics

📦 [GitHub](https://github.com/eramitgupta/laravel-disposable-email) · 📖 [Documentation](https://erag.in/laravel-disposable-email/) · 📦 [Packagist](https://packagist.org/packages/erag/laravel-disposable-email)

### Laravel Rust: `laravel-rust-disposable-email`

The same protection for [Laravel Rust](https://laravel.com/rust) applications.

```bash
cargo add laravel-rust-disposable-email
```

```rust
use erag_disposable::disposable_email;

#[validate(bail, required, email, disposable_email())]
pub email: String,
```

- ✅ Built-in list that works with no download
- ✅ Typed validation rule and the `Disposable` facade for runtime checks
- ✅ Daily sync from this list with `laravel erag:sync-disposable-email-list`
- ✅ Custom blacklist, whitelist, subdomain blocking and caching

📦 [GitHub](https://github.com/eramitgupta/laravel-rust-disposable-email) · 📖 [Documentation](https://erag.in/laravel-rust-disposable-email/) · 📦 [crates.io](https://crates.io/crates/laravel-rust-disposable-email) · 📚 [docs.rs](https://docs.rs/laravel-rust-disposable-email)

---

## Use cases

| Where | What it prevents |
| --- | --- |
| Web apps | Disposable emails at signup and account creation |
| APIs | Bad addresses before you process a request |
| SaaS | Free-trial abuse and fake registrations |
| E-commerce | Fraudulent and duplicate orders |
| Authentication | Weak email verification |
| Marketing | Bounces on mailing lists, improving deliverability |
| Fintech and banking | Low-trust emails during KYC |
| Gaming | Fake player accounts and reward abuse |
| Developer tools | Unchecked emails in CI/CD and validation libraries |

---

## How the list is built

Every day a GitHub Action:

1. 📥 downloads the latest domains from several trusted open-source sources
2. ➕ merges in [`manual_domains.txt`](manual_domains.txt)
3. 🧹 normalizes every entry (lowercase, trimmed, valid domain names only)
4. 🔍 removes duplicates and invalid entries
5. 📦 regenerates `disposable_email.txt` and `disposable_email.json`
6. 🚀 commits the result to `main`

No manual maintenance, and always fresh data.

---

## Contributing

Contributions are welcome. Please keep the list accurate.

**Add a domain**: add it to [`manual_domains.txt`](manual_domains.txt), one per line, and open a pull request. Edits made directly to `disposable_email.txt` are overwritten by the next daily rebuild.

**Report a false positive**: if a real email provider is on the list, [open an issue](../../issues/new) with the domain and a link that shows it's a genuine provider.

Before you submit, make sure every domain is:

- ✔️ a valid domain name
- ✔️ truly disposable or temporary
- ✔️ not a legitimate email provider

---

## Support

If this blocklist helps you cut spam or protect your product, please give the repository a ⭐. It helps others find it.

<div align="center">

Made with ❤️ by [Er Amit Gupta](https://github.com/eramitgupta)

</div>
