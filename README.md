# My Small Business Blog (mysmallbusinessblog.com)

A read-only archive of "My Small Business Blog", a WordPress blog Mitchell Meffert wrote from April 2011 to
October 2014 about home lab gear (pfSense, ZFS, FreeNAS, Cisco, Supermicro), Bitcoin, web hosting reviews and
small business tech. The 28 original posts were extracted from WordPress into Markdown in February 2026 and are
now served as a static site at <https://mysmallbusinessblog.com>. Nobody writes new posts; the site is kept online
and its dependencies kept current, nothing more.

- **Status:** active archive (no new content; dependency updates merge automatically).
- **Where it runs:** AWS account `241654197557`, region `us-east-1`: an S3 bucket behind CloudFront, with DNS in
  Route 53. Every push to `main` rebuilds and redeploys the site through GitHub Actions.
- **Repository:** GitHub `MMeffert/mysmallbusinessblog.com`.

## How it works

The site is built with [Astro](https://astro.build) (version in `package.json`) as plain static HTML. Posts are
Markdown files with YAML frontmatter, validated by a Zod schema when the site builds. After the build,
[Pagefind](https://pagefind.app) indexes the post pages so the search page works without a server. The AWS
resources are defined with the AWS CDK in TypeScript under `infrastructure/`.

```mermaid
flowchart LR
  posts["src/data/posts/*.md"] --> build["npm run build<br/>(Astro, then Pagefind)"]
  build --> dist["dist/"]
  dist -- "GitHub Actions: aws s3 sync" --> s3["S3 bucket<br/>mysmallbusinessblog-241654197557"]
  s3 --> cf["CloudFront<br/>+ URL rewrite function"]
  cf --> visitor["Visitor"]
  cdk["infrastructure/ (CDK)"] -. "creates" .-> s3
  cdk -. "creates" .-> cf
```

### Main folders and files

| Path | What it is |
|------|------------|
| `src/data/posts/` | The 28 posts, one Markdown file each, named `YYYY-MM-DD-slug.md`. |
| `src/content.config.ts` | Frontmatter schema for posts (title, date, slug, description, categories, tags, optional aliases). |
| `src/pages/index.astro` | Home page: all posts grouped by year. |
| `src/pages/blog/[...slug].astro` | One page per post at `/blog/<slug>/`, with previous/next links. |
| `src/pages/categories/`, `src/pages/category/` | Category list, and the posts in each category. |
| `src/pages/tags/`, `src/pages/tag/` | Tag list, and the posts with each tag. |
| `src/pages/rss.xml.ts` | RSS feed at `/rss.xml`. |
| `src/pages/search.astro` | Search page using the Pagefind UI. |
| `src/pages/404.astro` | Custom "not found" page (CloudFront serves it for missing pages). |
| `src/layouts/` | `BaseLayout.astro` (page shell, head, nav, footer) and `PostLayout.astro` (single post). |
| `src/components/` | Header, footer, post card, previous/next links, SEO head tags, search box, category and tag lists. |
| `src/styles/` | `global.css` (reset, design tokens, layout) and `prose.css` (article typography). |
| `public/images/` | The 17 original images from the WordPress posts. |
| `public/robots.txt` | Robots file, copied to the site root as-is. |
| `astro.config.mjs` | Site URL, trailing-slash rule, sitemap integration, code highlighting theme. |
| `infrastructure/` | AWS CDK app: `app.ts` (entry point, account, region, tags) and `lib/static-site-stack.ts` (all resources). |
| `.github/workflows/` | CI: deploy and Dependabot auto-merge (see below). |
| `.github/dependabot.yml` | Weekly dependency update settings. |
| `CLAUDE.md` | Notes for AI coding agents; overlaps with this README. |
| `config.toml`, `archetypes/`, `content/`, `themes/` | Leftovers from an earlier Hugo version of the site. Not used by the Astro build (see Gotchas). |

### Post format

```yaml
---
title: "Post Title"
date: 2011-04-14T13:44:27+00:00
slug: post-slug
description: "Short description..."
categories:
  - Reviews
tags:
  - TagName
aliases:
  - /2011/04/post-slug/
---
```

Categories in use: Bitcoin, Entrepreneurial, Home Lab, Programming, Reviews, Web Hosting. A post with a missing or
wrongly typed field fails the build.

### What the AWS stack creates

All in `infrastructure/lib/static-site-stack.ts`, stack name `mysmallbusinessblog-stack`:

- **S3 bucket** `mysmallbusinessblog-241654197557`: private, encrypted, versioned, kept if the stack is deleted.
- **CloudFront distribution**: reads the bucket through Origin Access Control, HTTP/2 and HTTP/3, price class 100, security headers (HSTS, X-Frame-Options DENY, and others), and a 403 from S3
  shown as the 404 page.
- **CloudFront Function** `mysmallbusinessblog-url-rewrite`: redirects `www.` to the bare domain, `/index.html`
  to `/`, and any URL with a query string to the same URL without it; then maps `/path/` to `/path/index.html`.
- **ACM certificate** for `mysmallbusinessblog.com` and `www.mysmallbusinessblog.com`, validated through DNS.
- **Route 53** A and AAAA alias records for both names. The hosted zone already exists and is looked up, not
  created.
- **IAM role** `mysmallbusinessblog-github-actions`, which GitHub Actions in this repo assumes through OIDC. It
  can read and write the bucket, invalidate the distribution and read the stack's outputs. The GitHub OIDC
  provider already exists in the account; the stack only refers to it.
- **Outputs:** `S3BucketName`, `CloudFrontDistributionId`, `CloudFrontDomainName`, `GitHubActionsRoleArn`,
  `WebsiteUrl`. The deploy workflow reads the first two.

## Setup

Prerequisites: Node.js and npm. CI builds with the latest Node 22; newer Node versions also build it.

```bash
npm ci
npm run dev        # dev server at http://localhost:4321
npm run build      # build to dist/, then Pagefind indexes dist/blog/**
npm run preview    # serve the built dist/ locally
```

Search only works after `npm run build` (Pagefind's index is created by the `postbuild` script), so use
`npm run preview` to try it, not `npm run dev`.

To work on the infrastructure (`diff` and `deploy` need AWS credentials for account `241654197557`; `synth`
does not, because the hosted zone lookup is cached in `cdk.context.json`):

```bash
cd infrastructure
npm ci
npm run synth      # type-check, then write the CloudFormation template to cdk.out/
npm run diff       # compare with what is deployed (needs AWS credentials)
npm run deploy     # apply changes (needs AWS credentials)
```

`cdk.json` runs the app as `npx tsc --noEmit && npx tsx app.ts`: TypeScript type-checks it, then `tsx` runs it.

## Config and secrets

There are no `.env` files and no runtime settings; the site is static.

| Setting | Where it lives |
|---------|----------------|
| Site URL (`https://mysmallbusinessblog.com`) | `site` in `astro.config.mjs`; used for the sitemap, RSS and canonical links. |
| AWS account and region | `infrastructure/app.ts` (`241654197557`, `us-east-1`); the region is repeated in `.github/workflows/deploy.yml`. |
| Domain, `www` alias, GitHub repo allowed to deploy | `infrastructure/app.ts` props passed to the stack. |
| Cached Route 53 hosted zone lookup | `infrastructure/cdk.context.json` (committed so synth does not need to look it up again). |
| `AWS_ROLE_ARN` | GitHub Actions repository secret. Holds the ARN of the `mysmallbusinessblog-github-actions` role (the `GitHubActionsRoleArn` stack output). |
| `GITHUB_TOKEN` | Provided by GitHub Actions automatically; used by the auto-merge workflow. |

No secret values are stored in this repo. Local CDK commands use whatever AWS credentials your shell is set up
with.

## Tests and CI

There is no test suite. The checks that exist are:

- `npm run build` fails if a post's frontmatter does not match the schema or a page fails to render.
- `npm run synth` in `infrastructure/` fails if the CDK code does not type-check.

Workflows in `.github/workflows/`:

- **`deploy.yml` (Deploy to AWS):** runs on every push to `main` and can be started by hand. It installs, builds,
  assumes the AWS role through OIDC, reads the bucket name and distribution ID from the stack outputs, syncs
  `dist/` to S3 with different cache lifetimes (hashed `_astro/` assets and images one year, HTML and the Pagefind
  index five minutes, XML one hour, everything else one day), then invalidates the whole CloudFront cache.
- **`dependabot-auto-merge.yml`:** on Dependabot pull requests, squash-merges minor and patch updates
  automatically. Major version updates are left open for a person to review.

`.github/dependabot.yml` opens update pull requests weekly for the site's npm packages, the `infrastructure/`
npm packages and the GitHub Actions versions.

## Deploy

- **Site content and code:** merge to `main`. `deploy.yml` builds and publishes it; check the Actions tab for the
  run.
- **AWS resources:** run `npm run diff`, then `npm run deploy` in `infrastructure/` with credentials for the
  account. Nothing deploys the stack automatically.

## Gotchas and history

- **2020-09-30 / 2026-01-09:** an earlier attempt to put the blog on Hugo (theme `hugo-geekblog`, a single
  placeholder post dated 2020-09-30) arrived with the initial commit on 2026-01-09. `config.toml`,
  `archetypes/`, `content/` and `themes/` are left from it. Astro ignores them, so they can be deleted.
- **2026-02-08:** the WordPress posts were extracted to Markdown and the Astro site and CDK stack were built. The
  same day, redirects from the old WordPress URLs (`/2011/04/slug/`) to `/blog/slug/` were removed on purpose:
  the blog had been dormant since 2014, so the old URLs were not worth keeping. The `aliases` field in each post
  still records the old URL but nothing reads it.
- **2026-10-14:** TypeScript 7 removed the compiler API that `ts-node` needs, so the CDK app now runs with
  `tsc --noEmit` plus `tsx` (the current `cdk init` layout). Do not reintroduce `ts-node`.
- **2026-10-28:** dead and plain-`http` external links in the archived posts were repaired. Old links still rot;
  expect to repeat this now and then.
- **2026-11-15:** the deploy workflow now asks `setup-node` for the latest Node 22 patch (`check-latest: true`),
  because the runner's cached Node 22 patch was older than Astro supports and deploys had stopped publishing
  (PR #180).
- The S3 sync steps in `deploy.yml` overlap on purpose, and the first step that uploads a file sets its cache
  header. `aws s3 sync` skips a file whose S3 copy is the same size and newer than the local file, so the last
  step ("Sync remaining files", all of `dist/`) leaves the files earlier steps uploaded alone and only gives the
  rest the one-day lifetime. The step order matters for that reason: move a step after "Sync remaining files"
  and its files get the one-day header instead of their own.
- The deploy invalidates `/*` on every run, so changes are visible within minutes, not hours.
- Pagefind indexes only `/blog/**` pages (`postbuild` in `package.json`), so the home, category and tag pages
  never appear in search results.

## Where to read more

- `CLAUDE.md`: a shorter summary of the same facts, written for AI coding agents.
- `infrastructure/lib/static-site-stack.ts`: the full AWS setup, with comments.
- `.github/workflows/deploy.yml`: the exact deploy steps.
