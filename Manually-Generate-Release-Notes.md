Currently we meet a problem with automatically generation of release notes, after releasing.
For unknown reasons our CI tools travis doesn't have access to github api.
Release Notes can be fetched from github api and applied to release note manually.
Steps:
1. Make a release (same as before)
2. Check on [release](https://github.com/SAP/fundamental-styles/releases) list if release notes are created. If it's not:
3. Go to local `fundamental-styles` project directory.
4. Call `npm run release:create -- --repo sap/fundamental-styles --tag v{{version}} --branch master` , where `{{version}}` should be replaced by version that has been released (ex. `0.5.0`, or `0.4.1`).
So for `0.5.0` it will look like that: 
`npm run release:create -- --repo sap/fundamental-styles --tag v0.5.0 --branch master`
5. Script is trying to fetch(GET) and transform the release notes and push(POST) it to repo. After fetching and transforming, prepared message is shown on console.
**Example Output:** ![image](https://user-images.githubusercontent.com/26483208/73845284-9559ce00-4822-11ea-9913-bc849b0beef6.png)


6. When POST method throws error, the only way to add release notes is to copy it and paste it manually to  [release](https://github.com/SAP/fundamental-styles/releases),
for 0.5.0, it will be [0.5.0](https://github.com/SAP/fundamental-styles/releases/edit/0.5.0)