# 🧶 Yarn Workspaces Configuration

How this project's workspaces were configured and how to work with them during development.

## Package Architecture

1. Initialize yarn

    ```bash
    yarn init --yes
    ```

2. Add workspaces

    ```bash
    mkdir packages
    cd packages
    mkdir hardhat
    yarn init --yes
    npx create-react-app frontend --template typescript
    ```

    - Note: workspaces are referenced by the `name` field set in their respective `package.json`, not their folder name.

3. In the root `package.json` add a `private: true` field and `workspaces` field onto the end

    ```json
    "private": true,
    "workspaces": {
      "packages": [
        "packages/*"
      ]
    }
    ```

## Development

- Run `$ yarn install` from the workspace root to install dependencies for all packages

- Reference nested package scripts from the workspace root with `yarn workspace <workspace-name> <command_name>`
