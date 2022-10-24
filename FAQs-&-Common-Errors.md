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

This is called a dependency mismatch, typically this happens when one component relies on a newer version of another component, but you've pinned that component to some older version. 

The recommendation is to keep all blueprint vended packages under a latest version. ` "0.0.x",` unless you're sure you know what you're doing.

e.g. `package.json`
```
...
"@caws-blueprint-component/caws-environments": "*",
"@caws-blueprint-component/caws-source-repositories": "*",
"@caws-blueprint-component/caws-workflows": "*",
"@caws-blueprint-component/caws-workspaces": "*",
"@caws-blueprint-util/blueprint-utils": "*",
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