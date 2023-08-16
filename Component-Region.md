# Region Component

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


### Annotations

JSDOC tags can be added to each field in the Options interface to customize how a field will appear and behave in the wizard. For the Region type, the following tags will be supported:

The `@displayName` annotation can be used by blueprint authors to change the field’s label in the wizard.

Example: `@displayName AWS Region`

The `@placeholder` annotation can be used by blueprint authors to change the Select/Multiselect component’s placeholder.

Example: `@placeholder Choose AWS Region`

