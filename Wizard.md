# Introduction

The frontend wizard on quokka.codes is populated by the `Options` interface exported from the blueprint. The frontend wizard supports modifications and
features of a blueprint's Options using [JSDOC style comments and tags](https://jsdoc.app/about-getting-started.html). The JSDOC style comments and
tags allow you to do things such as selecting the text displayed above an option and enable featues like input validation or making the option
collapsible.

### Example 1: Wizard using JSDOC comments and tags with blueprint's `Options`:

```
export interface Options {
  /**
   * What do you want to call your new blueprint?
   * @validationRegex /^[a-zA-Z0-9_]+$/
   * @validationMessage Must contain only upper and lowercase letters, numbers and underscores
   */
  blueprintName: string;

  /**
   * Add a description for your new blueprint.
   */
   description?: string;

   /**
    * Tags for your Blueprint:
    * @collapsed true
    */
  tags?: string[];
}
```

The display name of each option of the `Options` interface will appear in [camelCase](https://en.wikipedia.org/wiki/Camel_case) format by default. Plain
text in the JSDOC style comment will be displayed as text above the option in the wizard.

## Annotations

JSDOC tags can be added to each field in the Options interface to customize how a field will appear and behave in the wizard. For the Region type, the following tags will be supported:

The `@displayName` annotation can be used by blueprint authors to change the field’s label in the wizard.

Example: `@displayName AWS Region`

The `@placeholder` annotation can be used by blueprint authors to change the Select/Multiselect component’s placeholder.

Example: `@placeholder Choose AWS Region`


# Supported Tag Annotations

Here are the following JSDOC tags that a blueprint's Options will support in the frontend wizard.

## @inlinePolicy ./path/to/policy/file.json

- **Requires**: option to be a type 'Role'
- **Usage**: Allows authors to communicate which inline policies a role needs. The policy.json path is expected to be under src code somewhere. The recommendation is to use this whenever you need a custom policy for a role.
- **Dependencies**: blueprint-cli `0.1.12` and above
- **Example**: `@inlinePolicy ./deployment-policy.json`
```
environment: EnvironmentDefinition<{
    awsAccountConnection: AccountConnection<{
      /**
       * @inlinePolicy ./path/to/deployment-policy.json
       */
      cdkRole: Role<[]>;
    }>;
   }>;
```

## @trustPolicy ./path/to/policy/file.json

- **Requires**: option to be a type 'Role'
- **Usage**: Allows authors to communicate which trust policies a role needs. The policy.json path is expected to be under src code somewhere. The recommendation is to use this whenever you need a custom trust policy for a role.
- **Dependencies**: blueprint-cli `0.1.12` and above
- **Example**: `@trustPolicy ./trust-policy.json`
```
environment: EnvironmentDefinition<{
    awsAccountConnection: AccountConnection<{
      /**
       * @trustPolicy ./path/to/trust-policy.json
       */
      cdkRole: Role<[]>;
    }>;
   }>;
```

## @validationRegex _Regex Expression_

- **Requires**: option to be a string
- **Usage**: performs input validation on the option using the given regex expression and display @validationMessage
- **Example**: `@validationRegex /^[a-zA-Z0-9_]+$/`
- **Recommended**: to use with @validationMessage, validation message is empty by default

## @validationMessage _string_

- **Requires**: N/A
- **Usage**: displays validation message on @validation\* failure
- **Example**: `@validationMessage Must contain only upper and lowercase letters, numbers and underscores` requires: @validationRegex/ other errors to
  look into usage:

## @collapsed _boolean (Optional)_

- **Requires**: N/A
- **Usage**: Boolean. Allows a sub option to be collapsible. If the collapsed annotation is present, it is defaulted to true. Setting
  `@collapsed false` creates a collapsable section that is initally open.
- **Example**: `@collapsed true`

## @displayName _string_

- **Requires**: N/A
- **Usage**: Change option display name. Allows formats other than camelCase for the display name.
- **Example**: `@displayName Blueprint Name`

## @defaultEntropy _number_

- **Requires**: option to be a string
- **Usage**: Appends a randomized alphanumeric string of length X to the option.
- **Example**: `@defaultEntropy 5`

## @placeholder _string (Optional)_

- **Requires**: N/A
- **Usage**: Change text field default placeholder.
- **Example**: `@placeholder type project name here`

## @textArea _number (Optional)_

- **Requires**: N/A
- **Usage**: Converts string input into a text area component for larger bodies of text. Adding a number defines the number of rows. Default is 5 rows.
- **Example**: `@textArea 10`

## @hidden _boolean (Optional)_

- **Requires**: N/A
- **Usage**: Hide field from user unless validation check fails. Defaults to true.
- **Example**: `@hidden`

## @button _boolean (Optional)_

- **Requires**: N/A
- **Usage**: Annotation must be on a boolean property. Will add a button that will synthesize as 'true' when clicked. Not a toggle.
- **Example**: 
```
/**
  * @button
  */
buttonExample: boolean;
```

## @showName _boolean (Optional)_

- **Requires**: N/A
- **Usage**: Only works on an account connection type. Will show hidden name input. defaults to 'default_environment'.
- **Example**: 
```
/**
  * @showName true
  */
accountConnection: AccountConnection<{
    ...
}>;
```

## @showEnvironmentType _boolean (Optional)_

- **Requires**: N/A
- **Usage**: Only works on an account connection type. Will show hidden environment type dropdown. All connections default to production. Options are 'Non-production' or 'Production'.
- **Example**: 
```
/**
  * @showEnvironmentType true
  */
accountConnection: AccountConnection<{
    ...
}>;

```
## @forceDefault _boolean (Optional)_

- **Requires**: N/A
- **Usage**: This will use the default value provided by the blueprint author instead of the value that was used to previously by the user.
- **Example**: 
```
/**
  * @forceDefault
  */
forceDeafultExample: any;
```

# Communicating to the user mid-synthesis

Its fairly common to want to communicate back to the user mid synthesis. See here for more information:
See: https://github.com/aws/caws-blueprints/wiki#communicating-back-to-the-user


# Region Selector

The Region type can be added to the blueprint's Options interface to generate a component in the blueprint [wizard](https://github.com/aws/caws-blueprints/wiki/Wizard) that allows users to input one or more AWS regions. 

To use, import the Region type from the base blueprint in your `blueprint.ts` file:
```
import { Region } from '@caws-blueprint/blueprints.blueprint';
```

The Region type parameter is an array of AWS Region codes for users to choose from, or a `*` to include all supported [AWS regions](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/).

### Example 1: Choose a region from specified list

blueprint.ts:
```
export interface Options extends ParentOptions {
    ...
  /**
   * @displayName Region
   */
  region: Region<['us-east-1', 'us-east-2', 'us-west-1', 'us-west-2']>;
}
```
Wizard UI:

<img width="584" alt="Region select" src="https://github.com/aws/codecatalyst-blueprints/assets/131792194/03dc9181-cc52-4cb0-abf1-d3bfaeebe3c2">

### Example 2: Choose one or more regions from specified list

blueprint.ts:
```
export interface Options extends ParentOptions {
    ...
  /**
   * @displayName Regions
   */
  multiRegion: Region<['us-east-1', 'us-east-2', 'us-west-1', 'us-west-2']>[];
}
```

Wizard UI:

<img width="576" alt="Region multiselect" src="https://github.com/aws/codecatalyst-blueprints/assets/131792194/b996b473-1dec-431d-926a-6bc900f7edcb">

<img width="564" alt="Region multiselect expanded" src="https://github.com/aws/codecatalyst-blueprints/assets/131792194/eebb0c38-9ee6-4f36-ab17-c97d9721d52a">

### Example 3: Choose one of any AWS region

blueprint.ts:
```
export interface Options extends ParentOptions {
    ...
  /**
   * @displayName Region
   */
  region: Region<['*']>;
}
```

