# Table of contents

 1. [TypeScript Styles](#typescript-styles)
 2. [Filenames](#filenames)
 3. [Module export](#module-export)
 4. [Tools](#tools)
    1. [VS Code Plugins](#vs-code-plugins)
    2. [TypeScript Formatter](#typescript-formatter)


# TypeScript Styles

 * Refer to `tsconfig.json` and `tslint.json`

# Filenames

 * Use snake_case for non-class component file (e.g. `client/components/BlockDetails.tsx`)
 * Use the class name for class component file (e.g. `client/index.ts`)

# Tools

## VS Code Plugins
 * EditorConfig for VS Code
 * TSLint

## TypeScript Formatter

 1. install tsfmt
    > `yarn global add typescript-formatter tslint`
 2. run tsfmt on the root directory
    > `tsfmt -r`