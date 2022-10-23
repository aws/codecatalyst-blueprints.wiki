# MDE Workspace Component

```
import {...} from '@caws-blueprint-component/caws-workspaces'
```

MDE (managed development environments) are used to create and stand up MDE workspaces in caws. This component generates a 
[devfile.yaml](https://redhat-developer.github.io/devfile/). These can be used to define and bootstrap a cloud developer workspace.

```
new Workspace(this, repository, SampleWorkspaces.default);
```
