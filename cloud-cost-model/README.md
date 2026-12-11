# WordPress hosting: cloud cost model

**Type:** cloud architecture and cost analysis · **Date:** October 2026 · **Author:** BlackWolfy
**Providers:** AWS (EU Stockholm), Google Cloud (europe-north1, Finland), Cloudflare
**File:** [wordpress-hosting-cost-model.ods](wordpress-hosting-cost-model.ods) (LibreOffice Calc / Excel)

> A spreadsheet model that compares eight ways to host a WordPress site across AWS, Google Cloud and Cloudflare, and calculates the cost month by month for the first year. All prices come from the providers' official pricing pages, and every input is a yellow cell you can change.

## The question

How much does it cost to run a WordPress site with **110 GB of traffic a month** (a visit is about 33 MB), and which combination of providers is the cheapest?

## The eight combinations

| # | Combination | WordPress server | Media files | DNS / SSL / CDN |
|---|---|---|---|---|
| 1 | Only AWS | EC2 | S3 | Route 53 + CloudFront |
| 2 | Only Google Cloud | Compute Engine | Cloud Storage | Cloud DNS + HTTPS load balancer + Cloud CDN |
| 3 | Only Cloudflare | none: static site on Cloudflare Pages | R2 | Cloudflare |
| 4 | AWS + Cloudflare | EC2 | S3 | Cloudflare |
| 5 | Google Cloud + Cloudflare | Compute Engine | Cloud Storage | Cloudflare |
| 6 | AWS + Google Cloud | Compute Engine | S3 | Route 53 + CloudFront |
| 7 | AWS + Cloudflare + R2 | EC2 | R2 | Cloudflare |
| 8 | AWS + Google Cloud + Cloudflare | Compute Engine | S3 | Cloudflare |

## Results (first year, USD)

| Combination | Year total | Average / month |
|---|---:|---:|
| **AWS + Cloudflare + R2** | **$167.05** | **$13.92** |
| AWS + Cloudflare | $192.01 | $16.00 |
| AWS + Google Cloud + Cloudflare | $200.07 | $16.67 |
| Google Cloud + Cloudflare | $208.38 | $17.37 |
| Only AWS | $260.31 | $21.69 |
| AWS + Google Cloud | $293.32 | $24.44 |
| Only Google Cloud | $443.90 | $36.99 |
| Only Cloudflare (static site, not WordPress) | $10.93 | $0.91 |

Month 1 is higher in every scenario because the domain (first year) is paid then.

## What I learned

- **Egress is the hidden cost.** Compute is cheap; paying for every GB sent to visitors is what makes the difference. Cloudflare in front of the server caches most of the traffic, and **R2 has no egress fees**, which is why AWS + Cloudflare + R2 wins.
- **Google Cloud alone is the most expensive** here, because Cloud CDN only works behind an external HTTPS load balancer, and the forwarding rule is billed every hour (about $18 a month on its own).
- **Only Cloudflare is cheapest but is not WordPress.** Cloudflare Pages cannot run PHP and MySQL, so it only works for a static export of the site; comments and the admin panel would need a server somewhere else.
- **Cache hit rate matters.** The model splits traffic into site files (HTML/CSS/JS, 30% cache hits) and media (70% of traffic, 70% cache hits). Changing these two inputs moves the totals a lot.

## How the model works

- **Inputs** sheet: traffic, visit size, media share, cache hit rates, exchange rate, domain price and every unit price, each with a link to the official pricing page. A counter shows if any required yellow cell is still empty.
- **Traffic** sheet: month-by-month traffic with an optional growth rate.
- One sheet per combination, then a **Summary** sheet that picks the cheapest and the most expensive option automatically.

*Prices were collected in October 2026 and will change. Re-check the linked pricing pages before using the numbers.*
