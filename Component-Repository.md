The repository component can be found [here](https://github.com/aws/caws-blueprints/tree/main/packages/components/caws-source-repositories).

Repository component is used to create a new repository in a generated project:

```
import { SourceRepository } from '@caws-blueprint-component/caws-source-repositories';
...
const repository = new SourceRepository(this, { title: 'myRepo' });
```
