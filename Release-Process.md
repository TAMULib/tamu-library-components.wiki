* Ensure the sprint branch has all the checks passing.
* Update `ChangeLog.md` file.
* Ensure proper version in `./package.json` and `./projects/tl-elements/package.json`.
* Ensure proper dependency of @wvr/elements.
* Merge sprint into `master` branch.
* Close all issues from the sprint.
* Cut new release from `master` branch on Github.
* Run npm run `build:docker`.
* Run npm run `publish:docker`.
* Make sure you're logged in to npm and have write access to the repo. `npm login`
* Run npm run `publish:npm`.
* Request deployment of the new docker tag from application deployment.