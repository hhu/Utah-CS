# Utah CS Dashboard

This is the repo for the Utah CS Dashboard.

**This branch (`legacy_dashboard`) is the old dashboard (2019-20 to 2023-24), live at [cs4utah.org](https://cs4utah.org).** It gets small fixes only.
The new dashboard (adds 2024-25) is on the `main` branch, previewed at [hhu.github.io/Utah-CS](https://hhu.github.io/Utah-CS/).
Never merge the two branches into each other: their path settings differ. To apply a fix to both, use `git cherry-pick`.

For yearly data updates, server deployment and access, see the Utah CS Dashboard Maintainer Guide (ask Helen Hu for a copy).

## Tech Stack

This project is built with <b>React</b> in TypeScript. Besides React, some core libraries include:

- [D3](https://github.com/d3/d3) for some of the data visualizations, scales, axis
- [mobx](https://mobx.js.org/README.html) for state management
- [Material UI](https://mui.com/material-ui/getting-started/overview/) for UI framework.


## Getting Started

You need Node.js 18 and yarn. Use yarn on your own machine; the server builds with `npm run build`.

After cloning the project to local development environment, here are the commands to run the project:

### `yarn`

Install the packages required for the project. Normally, you only need to do this once.

### `yarn start`

Runs the app. Open [http://localhost:3000](http://localhost:3000) to view it in the browser. The page will reload if you make edits.

### `yarn deploy`

Build the project and deploy it to the Github Page.

**Do not run this on `legacy_dashboard`.** It publishes whichever branch is checked out, so it would replace the new dashboard preview. Run it only from `main`. This branch is deployed to the department server instead (see the Maintainer Guide).

## Change / Update Data

Currently, data is in `./public/updated_data`, and it is named `all_data.xlsx`. To update or change the data file:

1. Put the updated data in the same folder `./public/updated_data`
2. If the new data has a different name, go to `./src/Preset/Constants.ts`, update the variable `linkToData` accordingly.
3. Check that `linkToData` matches where the build will be served. The server serves at `/`; GitHub Pages serves under `/Utah-CS/`. A wrong prefix makes the page hang on "loading data", with 404 errors in the browser console.
4. If a new year is added, update the array in `./src/Preset/Constants.ts`, named `PossibleSchoolYears`, and add the new school year. It must match the sheet headings exactly. For example, if the new data include the 2023-24 academic year:
```tsx
<!-- the original variable might look like this -->
export const PossibleSchoolYears = ['2019-20', '2020-21', '2021-22', '2022-23'];

<!-- Change it to -->
export const PossibleSchoolYears = ['2019-20', '2020-21', '2021-22', '2022-23', '2023-24'];
```
5. Course description PDFs go in `./public/strands/`, named by course number. Add each number to `listOfCoursesWithDescriptionPDFs` in `./src/Preset/Constants.ts`.
6. Run locally with `yarn start` and check every tab and filter, then commit, push and deploy to the server.

## Project Structure

### Data Loading and Retrieving

The data is loaded in `App.tsx`, and stored in a `DataContext`. All data is stored in an object:
``` ts
{
    state: stateData,
    school: schoolData,
    district: districtData,
    course: courseData,
    courseList: courseCategorization
}
```
All the values are array of arrays. To use data in a component:

```ts
//You will need to import useContext and DataContext
const toUseData = useContext(DataContext);
//If you want to use a particular data
const courseData = toUseData.course;
 ```
Because the `DataContext` created in `App.tsx` wrapped over the entire project in the `return` statement of `App`, it can be used in any component, and will update across all components.

### State Management

State are used so that updating one selection in a particular component can have effect over the entire project. The State object is in `./src/Interface/Store.ts`.

To use the state variable in a component,
```ts
// import useContext and Store
// make sure the Store is imported from ./Interface/Store
    const store = useContext(Store);
```
For example, if the current school year is needed for the component:
```ts
console.log(store.schoolYearShowing)
```
this line will print the current school year selected in the browser console.

If the state variable is directly used as part of the `return` of the component, for example:

```tsx
const Example:FC = ()=>{
    // an example component that output a div that just shows the current school year showing
    return (
        <div>
        {store.schoolYearShowing}
        </div>
    )
}
export default observer (Example)
```
If the component is in the `observer` (from MobX) in the export, the `store.schoolYearShowing` in the component will automatically update whenever `schoolYearShowing` changes. This will ONLY happen IF `observer` is used in the `export` statement.

### Interface Structure

Each part of the dashboard is divided into its own component. Starting from the top, `App.tsx` has the state table and the tabs, and each tab is its own component.
