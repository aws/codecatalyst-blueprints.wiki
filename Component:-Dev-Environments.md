Managed development environments (MDE) are used to create and stand up MDE Workspaces in CodeCatalyst. The component generates a devfile.yaml file. For more information, see [Introduction to Devfile](https://redhat-developer.github.io/devfile/) and [Moving a repository devfile for a Dev Environment](https://docs.aws.amazon.com/codecatalyst/latest/userguide/devenvironment-devfile.html#devenvironment-devfile-moving).

```
new Workspace(this, repository, SampleWorkspaces.default);
```

**To import Amazon CodeCatalyst blueprints workspaces components**
In your blueprint.ts file, add the following:
```
import {...} from '@amazon-codecatalyst/blueprint-component.dev-environments'
```