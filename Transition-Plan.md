
## Private
- [x] renumber version to "0" - package.json
- [x] remove CHANGELOG
- [x] update README info
- [x] update the documentation site landing page (invert the background color) or remove landing page to be consistent with other fundamental-* repos
- [ ] clean up build process by reducing file renames
    * remove `npm run style:rename`, rename those files at the `scss` directory level (ie: `all.scss` -> `fundamental-styles.scss`)
- [ ] Remove all references to fiori-fundamentals
    - [x] documentation site
    - [ ] postcss config banner step
    - [ ] testing suite
    - [x] wiki pages
- [ ] cleanup wiki in general - remove icon wiki page and any other irrelevant information
- [ ] Mirror branch protection configuration from Fundamental repo 


## Public
- [ ] Travis
  * Environmental variables needed from Deno: `AUTH_TOKEN` - npm, `GH_TOKEN`, `NPM_EMAIL`, `NPM_PASSWORD`, `NPM_USERNAME` 
  * Limit concurrent jobs to 2
  * AutoCancel branch builds for repeat builds
  * update travis config to send updates to correct slack room
- [ ] publish to github pages
  * create gh-pages branch
  * manually push first build
  * add branch protections
- [ ] publish to npm
- [ ] Netlify
    * follow config for other fundamental-repo
    * enable PR comments with build previews
- [ ] update the badges in readme - links
- [ ] Github slack hooks
    * bot already installed in workspace, use `/github subscribe [repo name] [config]`

## Followup

bring over work that has been completed in fiori fundamentals after we created this repo
- [ ] https://github.com/SAP/fundamental/pull/1464
- [ ] https://github.com/SAP/fundamental/pull/1458
- [ ] point the fundamentals libraries to this repo, and update their readmes.