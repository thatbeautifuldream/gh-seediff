# gh-seediff

A [GitHub CLI](https://cli.github.com/) extension for [seediff](https://github.com/thatbeautifuldream/seediff): see your branch as a GitHub-style diff before you push.

```sh
gh extension install thatbeautifuldream/gh-seediff
gh seediff
```

It runs the latest [`seediff` from npm](https://www.npmjs.com/package/seediff), so it takes the same arguments: `gh seediff main`, `gh seediff --local`, `gh seediff --help`. See the [seediff README](https://github.com/thatbeautifuldream/seediff#readme) for every option. Needs Node.js 18.17 or later.

Without the GitHub CLI, run `npx seediff`.

Update with `gh extension upgrade seediff`.
