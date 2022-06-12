# Yarn Workspaces

How this project's workspaces were configured and how to work with them during development.

## Initialize Yarn

Switch to the latest Yarn version for the fastest way to configure workspaces:

```bash
$ yarn set version berry
```

Yarn installs on `.yarn/releases` and can be safely checked in the repo.

Add a `.yarnrc.yml`:

```yml
nodeLinker: pnp

# Currently the preferred way to install Yarn within a project as it ensures that your
# whole team will use the exact same Yarn version, without having to individually keep it up-to-date
yarnPath: .yarn/releases/yarn-3.2.1.cjs

# allows eslint to resolve "react-app" on the frontend: see https://github.com/facebook/create-react-app/issues/10463
# Documentation: https://yarnpkg.com/configuration/yarnrc#packageExtensions
packageExtensions:
  react-scripts@*:
    peerDependencies:
      eslint-config-react-app: "*"
```

## Package Architecture

Initialize workspaces. This creates the `packages` folder, `package.json`, and `yarn.lock`.

```bash
$ yarn init -w
```

Initialize two new packages, one for contract development and one for the frontend that links to it: 

```bash
# create a hardhat project
$ yarn packages/hardhat init
# create a frontend project using the react app template
$ yarn create react-app --template typescript packages/frontend
```

- Note: workspaces will be referenced by the `name` field set in their respective `package.json`, not their folder name. You can change the workspace names there manually.

## Development

To install dependencies for all packages

```bash
$ yarn install
```

To reference nested package scripts

```bash
$ yarn workspace <workspace-name> <command_name>
```

# Yarn Plug'n'Play

## TypeScript + PnP

Smart IDEs (such as VSCode or IntelliJ) require special configuration for TypeScript to work when using [Plug'n'Play installs](https://yarnpkg.com/features/pnp).

We need to install TypeScript and setup our IDE for PnP support.

```bash
$ yarn add -D typescript
# enable VSCode integration
$ yarn dlx @yarnpkg/sdks vscode
```

You can optionally enable [Yarn's TypeScript plugin](https://github.com/yarnpkg/berry/tree/master/packages/plugin-typescript), which helps manage `@types/*` dependencies automatically.

```bash
$ yarn plugin import typescript
```


