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
`npx create-next-app --ts next-ts-frontend`
## Go to next-app folder
`cd next-ts-frontend`

_Never name a file in the public directory with the a filename found in the pages directory_
## Add dependencies
`yarn add -D typescript ts-node @types/node @types/react`
### axe-core 
_axe-core is an accessibility test engine_

`yarn add -D axe-core`

### typescript dependencies
`yarn add -D typescript ts-node @types/node @types/react @types/react-dom`

## Create ts.config file
`npx tsc init`

### overwrite tsconfig.json

[tsconfig.json](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/tsconfig.json)
## ESLint Dependency
### Add eslint dependency
`yarn add -D eslint`
### Initialize eslint
`npx eslint --init`

How would you like to use ELLint? ...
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
* Javascript

Would your like to install them now with npm? 
* Yes

### Delete package.json.lock
`rm package.json.lock`

### Add .eslintignore
[.eslintignore](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.eslintignore)

## Prettier Dependency
### Add prettier dependency
`yarn add -D prettier`
### Add .prettierrc
[.prettierrc](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.prettierrc)
## Finalize Eslint 
### Additional eslint plug-ins
`yarn add -D eslint-plugin-prettier eslint-config-prettier`

Allow statements like this

import '@styles/globals.css'

`yarn add -D eslint-import-resolver-typescript`

## Convert to tsx 
[/src/pages/_app.tsx](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/_app.tsx)

[/src/pages/index.tsx](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/index.tsx)

[/src/pages/api/hello.ts](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/src/pages/api/hello.ts)
### .eslintrc.json
[.eslintrc.json](https://raw.githubusercontent.com/josephalbaph/react_next_typescript_setup/main/.eslintrc.json)

