In CodeCatalyst, you can monitor features, tasks, bugs, and any other work involved in your project. Each piece of work is kept in a distinct recordcalled an issue. Each issue can have a description, assignee, status, and other properties, which you can search for, group and filter on. You can view your issues using the default views, or you can create your own views with custom filtering, sorting, or grouping. For more information about concepts related to issues, see [Issues concepts](https://docs.aws.amazon.com/codecatalyst/latest/userguide/issues-concepts.html) and [Quotas for issues in CodeCatalyst](https://docs.aws.amazon.com/codecatalyst/latest/userguide/issues-quotas.html).

The issue component generates a JSON representation of an issue. The component takes in an ID field and issue definition as input.

In your `blueprint.ts` file, add the following:
`import {...} from '@amazon-codecatalyst/blueprint-component.issues'`

## Issues components examples

### Creating an issue
```
import { Issue } from '@amazon-codecatalyst/blueprint-component.issues';
...
new Issue(this, 'myFirstIssue', {
  title: 'myFirstIssue',
  content: 'This is an example issue.',
});
```

### Creating a high-priority issue
```
import { Workflow } from '@amazon-codecatalyst/codecatalyst-workflows'
...
const repo = new SourceRepository
const blueprint = this;
const workflowDef = workflowBuilder.getDefinition()

// Creates a workflow.yaml at .aws/workflows/${workflowDef.name}.yaml
new Workflow(blueprint, repo, workflowDef);

// Can also pass in any object and have it rendered as a YAML. This is unsafe and may not produce a valid workflow
new Workflow(blueprint, repo, {... some object ...});
```
### Creating a low-priority issue with labels
```
import { Issue } from '@amazon-codecatalyst/blueprint-component.issues';
...
new Issue(this, 'myThirdIssue', {
  title: 'myThirdIssue',
  content: 'This is an example of a low priority issue with a label.',
  priority: 'LOW',
  labels: ['exampleLabel'],
});
```