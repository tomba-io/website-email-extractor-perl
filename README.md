# Perl Website Email Extractor

> Extract **every public email address** behind any website, domain, or company in **Perl** — name, job title, department, verification status, and the organization's metadata. Powered by the [Tomba Domain Search API](https://tomba.io/domain-search).

<p align="center">
  <img src="docs/social-preview.png" alt="Perl Website Email Extractor — powered by Tomba Domain Search" width="760" />
</p>

A single, dependency-light **Perl** file that turns a domain into a full contact list: every person behind the company, with their position, department, seniority, LinkedIn, country, and a verification status — plus the organization's industry, size, location, and email pattern. One domain in, a clean list out.

```bash
perl website_email_extractor.pl stripe.com
```

## Why this one

Most "email extractors" scrape a single page and give you unverified guesses. This Perl tool queries Tomba's **domain search** index, so you get the *whole* company — already de-duplicated, scored, and verified.

- **Three ways in** — by **website** (`stripe.com`, full URLs are normalized), by bare **domain**, or by **company name** (`--company "Stripe"`).
- **Full detail** — name, position, department, seniority, type (personal/generic), 0–100 score, verification status, LinkedIn, Twitter, phone presence, country.
- **Org metadata** — industry, size, founding year, location, social links, revenue band, detected email pattern.
- **Filters** — `--type personal|generic`, `--department executive|sales|it|finance|…`, `--country US`.
- **Pagination** — `--limit 5|10|50|100`, `--page N`.
- **Pipe-friendly** — positional args or stdin; **JSON** (default) or **CSV** to stdout, logs to stderr.
- **`.env` autoload** — walks up to the nearest `.env`; an exported `TOMBA_KEY` always wins.

HTTP uses core `HTTP::Tiny` + `JSON::PP` (no CPAN modules) — so there's nothing extra to install beyond Perl 5.14+.

## Quickstart

```bash
git clone https://github.com/tomba-io/website-email-extractor-perl.git
cd website-email-extractor-perl
cp .env.example .env      # paste your Tomba key + secret
```

Get a **free key** (50 searches/month, no card) at **[app.tomba.io](https://app.tomba.io/auth/register)**.

## Run it

```bash
# by website / domain
perl website_email_extractor.pl stripe.com

# by company name when you don't have the domain
perl website_email_extractor.pl --company "Stripe"

# only decision-makers, as CSV
perl website_email_extractor.pl stripe.com --type personal --department executive --csv

# a whole list on stdin
cat examples/domains.txt | perl website_email_extractor.pl
```

## Output

A top-level JSON array, one object per target — `{ query, organization, emails[], meta }`.
Use `--csv` for one row per email. See [`sample_output.json`](./sample_output.json) for a real response.

## The one API call, raw

```bash
curl -sG 'https://api.tomba.io/v1/domain-search' \
     --data-urlencode 'domain=stripe.com' \
     --data-urlencode 'limit=10' \
     -H "X-Tomba-Key: $TOMBA_KEY" \
     -H "X-Tomba-Secret: $TOMBA_SECRET" | jq .
```

The [`examples/curl/`](examples/curl/) directory has one runnable script per feature
(search by domain, by company, filter by type/department, paginate) with a real
captured response next to each.

## More languages

Same extractor, one repo per language —
[Python](https://github.com/tomba-io/website-email-extractor-python) ·
[Node.js](https://github.com/tomba-io/website-email-extractor-nodejs) ·
[TypeScript](https://github.com/tomba-io/website-email-extractor-typescript) ·
[Go](https://github.com/tomba-io/website-email-extractor-golang) ·
[PHP](https://github.com/tomba-io/website-email-extractor-php) ·
[Ruby](https://github.com/tomba-io/website-email-extractor-ruby) ·
[Java](https://github.com/tomba-io/website-email-extractor-java) ·
[Rust](https://github.com/tomba-io/website-email-extractor-rust) ·
[C](https://github.com/tomba-io/website-email-extractor-c) ·
[C++](https://github.com/tomba-io/website-email-extractor-cpp) ·
[Bash](https://github.com/tomba-io/website-email-extractor-bash)

## License

MIT — see [LICENSE](./LICENSE). Use it for consented, lawful outreach and research.
