## Adding Dependencies

Often times you'll need to add packages to your blueprint, such as taking a dependency on `@caws-blueprint-component/caws-environments`. In this case, you'll need to update the `projenrc.ts` file with that package in the `deps` section and then run 
```
yarn projen && yarn
```

[Projen](https://github.com/projen/projen) acts as the project model for each blueprint codebase. This allows us to push backwards compatible tooling updates by changing the way that the model renders configuration files. The `package.json` file is one of those files that is owned by the the projen model. More accurately, it is partially owned by the projen model. Projen will respect dependency versions included in `package.json`, but most other options need to originate from the model.


## Using yarn and npm

Blueprints use yarn for their tooling. If you mix npm and yarn you'll run into tooling problems becuase the way that dependency trees are resolved is slightly different. For your sake, stick to yarn.

If you accidentally installed something with npm, just remove the generated `package-lock.json` file, make sure your `projenrc.ts` file is updated with the dependencies you need (run `yarn projen` to regenerate from model), and then run 
```
yarn
```