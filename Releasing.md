1. Update version in package.json (vX.X.X)
1. `$ git commit -am"Bump vX.X.X."`
1. Create a release branch, create a PR out of it, wait for a green build
1. Merge the PR
1. From master, `$ git tag vX.X.X` and `$ git push origin vX.X.X`
1. `$ npm run publish-to-npm`
2. Ensure the cdn URL is updated appropriately: https://npmcdn.com/kinto-client/dist/kinto-client.min.js