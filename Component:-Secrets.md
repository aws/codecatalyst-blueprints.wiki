Secrets are used in CodeCatalyst to store sensitive data that can be referenced in [workflows](https://github.com/aws/codecatalyst-blueprints/wiki/Component:-Workflows). You can add a secret to your blueprint and reference it in your [workflow](https://docs.aws.amazon.com/codecatalyst/latest/userguide/workflow-reference.html).


In your `blueprint.ts` file, add the following:

```
import { Secret, SecretDefinition } from '@amazon-codecatalyst/blueprint-component.secrets'
```

## Secrets component examples
 

### Example: Creating a secret

```
export interface Options extends ParentOptions {
    ...
    mySecret: SecretDefinition;
}


export class Blueprint extends ParentBlueprint {
  constructor(options_: Options) {
    new Secret(this, options.secret);
}

```

The minimal required default shape looks like:

```
{
    ...
    "secret": {
        "name": "secretName"
    },

}
```

The UI component will prompt the user to enter in a secret value and optional description.


### Example: Referencing a secret in a workflow

This example blueprint creates a secret and a workflow that references the secret value. For more info, see [Referencing a secret in a workflow](https://docs.aws.amazon.com/codecatalyst/latest/userguide/workflows-secrets.html#workflows-using-secrets.using-identifier).


```
export interface Options extends ParentOptions {
     /**
     * @validationRegex /^[-\w^&'@{}[\],$=!#().%+~ ]+$/
     */
     fileName: string;


     /**
     * @validationRegex /^\w+$/
     */
     username: string;


     password: SecretDefinition;
}


export class Blueprint extends ParentBlueprint {
  constructor(options_: Options) {
    const password = new Secret(this, options_.password);

    const workflowBuilder = new WorkflowBuilder(this, {
      Name: 'my_workflow',
    });


    workflowBuilder.addBuildAction({
      actionName: 'download_files',
      input: {
        Sources: ['WorkflowSource'],
      },
      output: {
        Artifacts: [{ Name: 'download', Files: [options_.fileName] }],
      },
      steps: [
        `curl -u ${options_.username}:${password.reference} -o ${options_.fileName} https://example.com`,
      ],
    });

    new Workflow(
      this,
      repo,
      workflowBuilder.getDefinition(),
    );

}

```



For more info on using Secrets in CodeCatalyst, See
[Working with secrets](https://docs.aws.amazon.com/codecatalyst/latest/userguide/workflows-secrets.html).
