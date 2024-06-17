# Here are the documentation process of what are the needed for starting up the project for developers

### TLDR: Here are breakdown of needed requirements to have the development startup needed
1. Node
2. Package Manager
3. Typescript
4. Linters & Prettier
5. Vscode settings (Optional)


***


### Long read
1. Node
First install the necessary node version for this project. To control node version, please use `nvm`.

Using `nvm` this will allow us to create a consistent usage of node version on our project. Create a `.nvmrc` file, that contains this

> 20.12.0

by using the this node version you can use the command `nvm use` or `nvm use 20.12.0`. If you still don't have the version please run `nvm install 20.12.0`

2. Package manager
The node has default package manager called `npm` however we are going to use the most updated package manager for node called `pnpm`.

Please refer to this document for migrating `npm` to `pnpm`: [Migrate npm to pnpm](https://gist.github.com/mmyoji/ea01398a1cbeded5bf1a701711593759#package-lockjson-to-pnpm-lockyaml)

3. Typescript

