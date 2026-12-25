---
permalink: /yolo/
---

<nav class="crumbs" aria-label="Breadcrumb"><a href="/">All GitHub achievements</a></nav>

<div align="center"><img src="/assets/site/assets-badges-yolo-png-18450bde.webp" alt="YOLO badge" width="296" height="296" fetchpriority="high"></div>

YOLO is the achievement for merging a pull request without a code review. One merged pull request is enough and there are no tiers.
{: .lede}

## How to get YOLO, step by step

1. Use a repository you own, where no rule demands a review before a merge.
2. Create a branch, change a file on it and push the branch.
3. Open a pull request from that branch to the default branch.
4. Ask a collaborator for a review under **Reviewers**. Reports differ on whether this step is needed, but it makes the case clear: a review was asked for and did not happen.
5. Merge the pull request before anybody reviews it.

The same with the [GitHub CLI](https://cli.github.com/):

```sh
git switch -c small-fix
git commit -am "Fix a typo"
git push -u origin small-fix
gh pr create --fill
gh pr merge --merge
```

## The badge does not show up

- GitHub awards achievements automatically and [does not publish the criteria](https://docs.github.com/en/account-and-profile/reference/profile-reference), so what stands here comes from what people observed.
- Give it time: the badge is not always there at once.
- Check that achievements are shown: **Settings**, **Public profile**, and the achievements switch there.
- Work in a private repository counts only if your settings let private contributions count.
- GitHub Support [cannot add an achievement by hand](https://docs.github.com/en/account-and-profile/reference/profile-reference).

## Questions

### Is it a good habit?

In a repository that other people depend on, no. Keep it to a project of your own, where nobody has to undo the merge.

### Does YOLO have tiers?

No. The badge has one level, however many pull requests you merge this way.

## Other GitHub achievements

- [Quickdraw](/quickdraw/): close an issue or a pull request within 5 minutes of opening it.
- [Pull Shark](/pull-shark/): have pull requests that you opened merged.
- [Galaxy Brain](/galaxy-brain/): have answers in GitHub Discussions marked as the answer.
- [Pair Extraordinaire](/pair-extraordinaire/): have a coauthored commit in a merged pull request.
- [Starstruck](/starstruck/): create a repository that reaches 16 stars.
- [Public Sponsor](/public-sponsor/): sponsor a developer or an organisation through GitHub Sponsors.

Badge artwork belongs to GitHub. This site is not affiliated with or endorsed by GitHub.
