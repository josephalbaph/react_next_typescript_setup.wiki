# React NextJS Typescript Setup wiki
## npm version

Reference:

[Next.js Typescript Project Setup with React Testing Library -- Part 1: Project Start](https://youtu.be/7Fcx8taSPEs)

[Github Reference](https://github.com/leoroese/blog-tube/tree/main/packages/next-ts-frontend)

## Prerequisites
### Install VS Code extensions
* ESLint by Dirk Baeumer
* Prettier - Code Formatter

## Set up project
### npx create-next-app
`npx create-next-app --ts next-ts-frontend`
### change directory
`cd next-ts-frontend`

_Never name a file in the public directory with the a filename found in the pages directory_
## Add node dependencies
`npm i --save-dev ts-node @types/node @types/react-dom`
### Add prettier dependency
`npm i --save-dev prettier`
### Additional eslint plug-ins
`npm i --save-dev eslint-plugin-prettier eslint-config-prettier`

### axe-core (optional) 
_axe-core is an accessibility test engine_

`npm i --save-dev axe-core`

## Finalize Eslint 

## ESLint 
### Initialize eslint
`npx eslint --init`

How would you like to use ESLint? ...
* To check syntax, find problems, and enforce code style

What type of modules does your project use?
* Javascript modules (import/export)

What framework does your project use? ...
* React

Does your project use Typescript?
* Yes

Where does your code run?
* Browser
* Node

How would you like to define a style for your project? ...\
* Use a popular style guide

Which style guide do you want to follow? ...
* Airbnb: https://github.com/airbnb/javascript

What format do you want your config file to be in? ...
* JSON

Would your like to install them now with npm? 
* Yes

### Additional ESlint dependencies
`npm i --save-dev eslint-config-airbnb-typescript eslint-plugin-eslint-comments eslint-plugin-promise eslint-plugin-unicorn`

Allow statements like this

import '@styles/globals.css'

`npm i --save-dev eslint-import-resolver-typescript`

### Add .eslintignore
[.eslintignore](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.eslintignore)

### Add .prettierrc
[.prettierrc](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.prettierrc)

### Overwrite tsconfig.json

[tsconfig.json](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/tsconfig.json)

### Overwrite .eslintrc.json
[.eslintrc.json](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.eslintrc.json)

### Overwrite to tsx 
[/src/pages/_app.tsx](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/_app.tsx)

[/src/pages/index.tsx](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/index.tsx)

[/src/pages/api/hello.ts](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/api/hello.ts)

## Open VSCode in app directory
`code .`

## cross-env
### Add cross-dev
`npm i cross-env`
### Change script line in package.json
`"dev": "cross-env NODE_OPTIONS='--inspect' next dev",`
## Setup Debug
Click on VSCode Debug button

Click on create a launch.json file

Click on Chrome

Click on Add Configuration

Click on Node.js: Attach

### Add .vscode to .gitignore
`.vscode`

## Install jest
### Add jest dependencies
`npm i --save-dev jest @types/jest @testing-library/react @testing-library/jest-dom @testing-library/user-event eslint-plugin-jest`
### Add .babelrc
[.babelrc](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.babelrc)
### Add jest setup file
[jest.setup.ts](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/jest.setup.ts)
### Add jest config file
[jest.config.js](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/jest.config.js)
### Add identity-obj-proxy (?)
`npm i --save-dev identity-obj-proxy`
### Add test to package.json
`    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"`
## Jest
### create src directory
`mkdir src`
### Add add.ts
[/src/pages/add.ts](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/add.ts)

[/src/pages/add.test.ts](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/add.test.ts)
### Run test
`npm run test`
## React Texting Components
### Add hello-world.tsx
[/src/components/hello-world.tsx](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/components/hello-world.tsx)

[/src/components/hello-world.test.tsx](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/components/hello-world.test.tsx)

