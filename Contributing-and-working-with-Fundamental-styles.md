- Download, Installation and Project Dependencies - [link](https://github.com/SAP/fundamental-styles#working-with-the-project)

- Fundamental-styles GitHub issues - [link](https://github.com/SAP/fundamental-styles/issues)
  
Fiori 3 refactoring related issues have `Fiori 3 refactoring` label. Don't forget to assign the issue to yourself once you start working on it to avoid multiple people working on the same issue.

- Naming of the branches and the PRs - [link](https://github.com/SAP/fundamental-styles/wiki/Contribution-Guidelines#make-a-pull-request)

- Running the documentation - [link](https://github.com/SAP/fundamental-styles/wiki/Contribution-Guidelines#run-the-documentation-site)

- UI5 Controls (Fiori 3) - [link](https://wiki.wdf.sap.corp/wiki/pages/viewpage.action?pageId=2020615073)

- Color mapping - [link](https://wiki.wdf.sap.corp/wiki/pages/viewpage.action?pageId=2017196009)

- CSS variables in the project coming from @sap-theming: `node_modules/@sap-theming/theming-base-content/content/Base/baseLib/sap_fiori_3/css_variables.css`

- “darken” and “lighten” functions do not work with css variables!!! Use the base color and create an issue for each case so we contact the team maintain the @sap-theming lib

- Running the project [Playground](https://github.com/SAP/fundamental-styles/wiki/Contribution-Guidelines#run-the-test-frameworkplayground)
 You need Docker installed and running!

- Test the theme, normalize, un-normalize, and RTL in the playground
For theming you might want to add colors to the “test/resources/theme-ugly.css” file

- [Visual testing](https://github.com/SAP/fundamental-styles/wiki/Visual-Testing)
- [Runing the tests](https://github.com/SAP/fundamental-styles/wiki/Visual-Testing)

- [Updating the tests](https://github.com/SAP/fundamental-styles/wiki/Visual-Testing#updating-automated-tests)
!!!!! npm run update may update more tests than necessary. Commit only the tests that concern your changes !!!!!

- Update the [Breaking Changes](https://github.com/SAP/fundamental-styles/wiki/Breaking-Changes)

- Open [Pull Request](https://github.com/SAP/fundamental-styles/pulls)
Follow the template, provide Before and After screenshots, reference to the relevant issue number using “closes #issueNumber”

- Add the fundamental-team as reviewers: InnaAtanasova, mikerodonnell89, JKMarkowski, jbadan, stefanoScalzo



