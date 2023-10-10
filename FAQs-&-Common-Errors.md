## Adding Dependencies

Often times you'll need to add packages to your blueprint, such as taking a dependency on `@caws-blueprint-component/caws-environments`. In this case, you'll need to update the `projenrc.ts` file with that package in the `deps` section and then run 
```
yarn projen && yarn
```

[Projen](https://github.com/projen/projen) acts as the project model for each blueprint codebase. This allows us to push backwards compatible tooling updates by changing the way that the model renders configuration files. The `package.json` file is one of those files that is owned by the the projen model. More accurately, it is partially owned by the projen model. Projen will respect dependency versions included in `package.json`, but most other options need to originate from the model.

## Dependency type mismatches
Getting this error after a yarn upgrade: It’s complaining about the repo parameter.
```
Type 'SourceRepository' is missing the following properties from type 'SourceRepository': synthesisSteps, addSynthesisStep
```

This is called a dependency mismatch, typically this happens when one component relies on a newer version of another component, but you've pinned that component to some older version. The fix here is to make all your components rely on the same version. The version between them is sync'd

The recommendation is to keep all blueprint vended packages under the same latest version. ` "0.0.x",` unless you're sure you know what you're doing.

e.g. `package.json`
```
...
"@caws-blueprint-component/caws-environments": "^0.1.12345",
"@caws-blueprint-component/caws-source-repositories": "^0.1.12345",
"@caws-blueprint-component/caws-workflows": "^0.1.12345",
"@caws-blueprint-component/caws-workspaces": "^0.1.12345",
"@caws-blueprint-util/blueprint-utils": "^0.1.12345",
...
"@caws-blueprint/blueprints.blueprint": "*",
```
and then run
```
yarn install
```

## Using yarn and npm

Blueprints use yarn for their tooling. If you mix npm and yarn you'll run into tooling problems becuase the way that dependency trees are resolved is slightly different. For your sake, stick to yarn.

If you accidentally installed something with npm, just remove the generated `package-lock.json` file, make sure your `projenrc.ts` file is updated with the dependencies you need (run `yarn projen` to regenerate from model), and then run 
```
yarn
```

## Upgrading tooling and components

You might occasionally want to upgrade your tooling and your components to bring in new features built by the blueprints team. The recommendation is to keep all the components on the same version unless you know what you're doing. Versions are sync'd between components. Versions of the same number will always play nice with each other.

### If you're using yarn workspaces mono-repo
Upgrade utils and components from the `root` of the repository:
```
yarn up '@amazon-codecatalyst/*'
```

or (if not using a mono-repo)
```
yarn upgrade --pattern @amazon-codecatalyst/*
```

### Another option
1. `npm view @caws-blueprint-component/<<some-component>>` to get the latest version. 
1. Manually increase to the latest version by setting the version in your package.json and running yarn. All components and utils should have the same version.