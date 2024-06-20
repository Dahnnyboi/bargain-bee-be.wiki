# Here are the documentation process of what are the needed for starting up the project for developers

## TLDR: Here are breakdown of needed requirements to have the development startup needed
1. Node
2. Package Manager
3. Typescript
4. Setting up development server
5. Linters & Prettier
6. Vscode settings (Optional)


## Long read
### 1. Node
First install the necessary node version for this project. To control node version, please use `nvm`.

Using `nvm` this will allow us to create a consistent usage of node version on our project. Create a `.nvmrc` file, that contains this

> 20.12.0

by using the this node version you can use the command `nvm use` or `nvm use 20.12.0`. If you still don't have the version please run `nvm install 20.12.0`

### 2. Package manager
The node has default package manager called `npm` however we are going to use the most updated package manager for node called `pnpm`.

Please refer to this document for migrating `npm` to `pnpm`: [Migrate npm to pnpm](https://gist.github.com/mmyoji/ea01398a1cbeded5bf1a701711593759#package-lockjson-to-pnpm-lockyaml)

### 3. Typescript
For compiling a node project using a typescript codebase you need a `ts-node` and `typescript`

> ts-node is a TypeScript execution engine and REPL for Node.js.
> It JIT transforms TypeScript into JavaScript, enabling you to directly execute TypeScript on Node.js without precompiling. 

To allow project to all `.ts` file to be turn into javascript we needed `tsconfig.json` to allow what are the output of the typescript file looks like. Here are notable needed to be added:

```
// tsconfig.json
{
 "ts-node": {
    "files": true,
    "require": ["tsconfig-paths/register"]
  },
  "compilerOptions": {
     "target": "ES5",
     "module": "CommonJS",
     "outputDir": "build",
     ...
  }
  ...
}
```

`tsconfig-paths/register` allows you to traverse folder without using relative paths such as this `import {IMAGE_URL} from ../../../constants/environments` this allows us to use this format `import {IMAGE_URL} from constants/environments`. and also on the output folder it can still be imported and can be still find by its folder

On the `package.json`, the script commands looks like this to execute the build and running the ouput

```
// package.json
{
   "scripts": {
      "build": "tsc",
      "run": "node -r ts-node/register -r tsconfig-paths/register build/index.js",
      "build:run": "tsc && node -r ts-node/register -r tsconfig-paths/register build/index.js",
      ...
   },
   ...
}
```

### 4. Development server
To allow reload upon changes, we need `nodemon` to load all the changes upon save. You needed to create a `nodemon.json` and it should contain this.

```
{
  "restartable": "rs",
  "ignore": [".git", "node_modules/**/node_modules"],
  "exec": "ts-node ./index.ts",
  "watch": ["./src", "./index.ts"]
}
```
This watches the `src` folder and `index.ts` file, if there are changes on this it will automatically rerun the project to its latest changes

on the `package.json` the only use this command to run the created `nodemon.json`

```
// package.json
{
   "scripts": {
     ...
     "dev": "nodemon",
   },
   ...
}
```

### 5. Linters & Prettier
Linters allows the project to have set of coding rules to be followed and discover problems with their JavaScript code without executing it

Here is the documentation, [Eslint setup](https://typescript-eslint.io/getting-started/legacy-eslint-setup). I am using a legacy eslint setup for this project

```pnpm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint typescript```

Create a `.eslintrc.cjs`

```
/* eslint-env node */
module.exports = {
  extends: ['eslint:recommended', 'plugin:@typescript-eslint/recommended'],
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint'],
  root: true,
};
```

Next is installing prettier, however there are always conflicts when running both linters and prettier, however there is a way to configure to disable linters rule when installing with prettier. Using this link [Integrating with Linters](https://prettier.io/docs/en/integrating-with-linters.html)

Here are the basics

```npm install --save-dev eslint-config-prettier```

```
// .eslintrc.cjs
{
  "extends": [
    "some-other-config-you-use",
    "prettier"
  ]
}
```

> This plugin works best if you disable all other ESLint rules relating to code formatting, and only enable rules that detect potential bugs. If another active ESLint rule disagrees with prettier about how code should be formatted, it will be impossible to avoid lint errors. Our recommended configuration automatically enables [eslint-config-prettier](https://github.com/prettier/eslint-config-prettier) to disable all formatting-related ESLint rules.

```
npm install --save-dev eslint-plugin-prettier eslint-config-prettier
npm install --save-dev --save-exact prettier
```

To apply the plugin and config of prettier on eslint use this following code

```
// .eslintrc.cjs
{
  "extends": ["plugin:prettier/recommended"]
}
```

and on the `.prettierrc` as a prettier config you will add this

```
{
  "trailingComma": "es5",
  "tabWidth": 2,
  "semi": true,
  "singleQuote": false,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "crlf"
}
```

6. Vscode settings (Optional)
If you are using VsCode as your IDE you needed to create a a folder called `.vscode` and a `settings.json` file that contains

```
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "files.eol": "\r\n"
}
```

This will allow the other developer to have consistent settings for the IDE