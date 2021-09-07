# react_next_typescript_setup wiki

Reference:

[Next.js Typescript Project Setup with React Testing Library -- Part 1: Project Start](https://youtu.be/7Fcx8taSPEs)

[Github Reference](https://github.com/leoroese/blog-tube/tree/main/packages/next-ts-frontend)

## Prerequisites
Install ESLint extansion by Dirk Baeumer in VS Code.
## Set up project
`yarn create next-app next-ts-frontend`
## Go to next-app folder
`cd next-app`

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