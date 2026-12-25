---
permalink: /pull-shark/
---

<nav class="crumbs" aria-label="Breadcrumb"><a href="/">All GitHub achievements</a></nav>

<div align="center"><img src="/assets/site/assets-badges-pullshark-png-ee0aa287.webp" alt="Pull Shark badge" width="296" height="296" fetchpriority="high"></div>

Pull Shark is the achievement for pull requests that you opened and that were merged. It starts at two and has three more tiers.
{: .lede}

## Pull Shark tiers

| Tier | Badge | What it takes |
| --- | :---: | --- |
| **Default** | <img src="/assets/site/file-achievements-pull-shark-default-png-ae1dbbcc.webp" alt="Pull Shark badge, default" width="96" height="96" loading="lazy" decoding="async"> | 2 merged pull requests |
| **Bronze** | <img src="/assets/site/ofile-achievements-pull-shark-bronze-png-ef298d19.webp" alt="Pull Shark badge, bronze" width="96" height="96" loading="lazy" decoding="async"> | 16 merged pull requests |
| **Silver** | <img src="/assets/site/ofile-achievements-pull-shark-silver-png-b8be32bb.webp" alt="Pull Shark badge, silver" width="96" height="96" loading="lazy" decoding="async"> | 128 merged pull requests |
| **Gold** | <img src="/assets/site/profile-achievements-pull-shark-gold-png-5ec0e3b0.webp" alt="Pull Shark badge, gold" width="96" height="96" loading="lazy" decoding="async"> | 1024 merged pull requests |

These numbers come from what people observed on their profiles. GitHub [does not publish the criteria](https://docs.github.com/en/account-and-profile/reference/profile-reference) and can change them.

## How to get Pull Shark, step by step

1. Find something you can really improve: a project you use, its documentation, or a repository of your own.
2. In a project of somebody else, choose **Fork** first. In your own, create a branch.
3. Make one small change, commit it and push it.
4. Open the pull request and say in two sentences what it changes and why.
5. Answer the review. The pull request counts when it is merged, not when it is opened.

The same with the [GitHub CLI](https://cli.github.com/):

```sh
gh repo fork owner/project --clone
cd project
git switch -c fix-typo
git commit -am "Fix a typo in the guide"
gh pr create --fill
```

## The badge does not show up

- Give it time: the badge is not always there at once.
- Check that achievements are shown: **Settings**, **Public profile**, and the achievements switch there.
- Work in a private repository counts only if your settings let private contributions count.
- GitHub Support [cannot add an achievement by hand](https://docs.github.com/en/account-and-profile/reference/profile-reference).

## Questions

### Do pull requests in my own repositories count?

Yes, people report that merged pull requests in their own repositories count. Working through pull requests in your own projects is also a good habit.

### Should I send many tiny pull requests to popular projects?

No. Maintainers close them, a closed pull request does not count, and it costs people their time.

## Other GitHub achievements

- [Quickdraw](/quickdraw/): close an issue or a pull request within 5 minutes of opening it.
- [YOLO](/yolo/): merge a pull request without a code review.
- [Galaxy Brain](/galaxy-brain/): have answers in GitHub Discussions marked as the answer.
- [Pair Extraordinaire](/pair-extraordinaire/): have a coauthored commit in a merged pull request.
- [Starstruck](/starstruck/): create a repository that reaches 16 stars.
- [Public Sponsor](/public-sponsor/): sponsor a developer or an organisation through GitHub Sponsors.

Badge artwork belongs to GitHub. This site is not affiliated with or endorsed by GitHub.
