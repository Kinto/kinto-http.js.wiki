1. Update version in package.json (vX.X.X)
1. Use `git changelog` to get the body of the commit below.
1. `$ git commit -am"Bump vX.X.X."`
1. Create a release branch, create a PR out of it, wait for a green build
1. Merge the PR
1. From master, `$ git tag vX.X.X` and `$ git push origin vX.X.X`
1. `$ npm run publish-to-npm`
2. Ensure the cdn URL is updated appropriately: https://npmcdn.com/kinto-client/dist/kinto-client.min.js


The git changelog alias is:

```
changelog = "!f() { r=${1:-`git describe --tags --abbrev=0`..HEAD    }; echo Changelog for $r; git log --reverse --no-merges --format='* %s' $r; }; f"
```

Or, in fish:

```fish
function changelog --description 'Generate a changelog since the last tag'
    set -l last_tag (git describe --tags --abbrev=0)
    git log --reverse --no-merges --format='* %s' {$last_tag}..HEAD
end
```