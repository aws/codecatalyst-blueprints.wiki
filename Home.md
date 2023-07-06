# Introduction

Blueprints are reusable code packages that generate CodeCatalyst projects. They combine user input with authored code to generate a customized project in codecatalyst. Blueprint authors develop and publish blueprints so others can use them to quickly setup projects. 

Blueprints can generate environments, source code, workflows and more. Blueprints utilize a 'synthesis' step where they execute authored blueprint code with user defaults to generate a project. They allow CodeCatalyst users to get started with pre-built projects for common use cases.  

## Why Blueprints (the problem)
[todo]

# What are Blueprints?
[todo]

## Blueprint Synthesis
Blueprint projects are projects that generate other projects. They do this by combining user input with author written code to write out the contents of a project during a `synthesis` step. Normally this done by the [[wizard|https://github.com/aws/caws-blueprints/wiki/Wizard]] as part of creating a new codecatalyst project. However, authors can test this
process locally in any blueprint by running:

```
yarn blueprint:synth
```

Authors will see the blueprint execute itself by calling the main blueprint.ts class with whatever is in the `defaults.json`. It’ll generate a new project
bundle under the `synth/` folder. Whatever ends up here is the project that a blueprint generates. This is exactly what the wizard does when it
generates a new project too! Except the wizard will overwrite some sections of the `defaults.json` with user input (if it's entered).

## Blueprint ReSynthesis
[todo]

## What can be generated with a Blueprint?

Blueprints can ask users for a variety of inputs and generate almost any code.aws resource. Blueprints can ask users for many different types of
input, like aws account connections and can generate most code.aws resources such as environments, source code, issues, etc. They are fully capable of
generating code in any language too. By combining these components, blueprints can, for example, set up a web application project that contains a
CDK stack and code.aws workflows that auto-deploy it into a customer aws account.

## Development Flow

Typically blueprint authors have a specific type of project in mind they’d like their blueprint to generate. The typical development flow is
progressively making updates to the `blueprint.ts` class, running `yarn blueprint:synth` to see the output under `synth/` and then doing that again as
the output gets closer to they project they have in mind. Eventually, authors might want to test their blueprint fully end-to-end in the wizard too.
This can be done by publishing a `preview` version by running the below command:

### Publishing a Blueprint Preview

```
yarn blueprint:preview
```

In the process of development authors should use components to help them build blueprints quickly. Consult the other wiki pages (e.g., [[Component Environment|https://github.com/aws/caws-blueprints/wiki/Component-Environment]], [[Component Workflow |https://github.com/aws/caws-blueprints/wiki/Component-Workflow]], [[Component Repository|https://github.com/aws/caws-blueprints/wiki/Component-Repository]]) for a full API spec,
these components can be found in the [[current codebase|https://github.com/aws/caws-blueprints/tree/main/packages/components]].

### Publishing your blueprint

You must have write access to `blueprints` space in CodeCatalyst in order to publish. Ask the blueprints team for access.

You'll also need to grab `CAWS_COOKIE` and set in in your environment. Steps to get `CAWS_COOKIE`:

1. Navigate to the space you want to publish your blueprint to
1. Open Developer Tools by right clicking the webpage and select 'Inspect'
1. Navigate to Network tab
1. Click 'Create Project' button -> Select any blueprint
1. There will be multiple graphql calls show up in Network tab, go through their headers and look for `Cookie` field
1. Copy only the value of `Cookie` field
1. Paste the cookie into your terminal like so:
```
export CAWS_COOKIE='code-aws-sso-session=blahblahblahblah'
// run from the root
```
This publishes a preview version of the blueprint designed development.
```
yarn blueprint:preview
```

This publishes a release version of the blueprint designed for wide consumption.
```
yarn blueprint:release
```

By default the blueprint will only show up in your space. Contact the blueprint space to flag your blueprints as public access.

### Repository component creating a new repository in a generated project

```
import { SourceRepository } from '@caws-blueprint-component/caws-source-repositories';
...
const repository = new SourceRepository(this, { title: 'myRepo' });
```

### Adding a file and a workflow to a repo

Workflows and source files live in a repository.

```
import { SourceFile } from '@caws-blueprint-component/caws-source-repositories';
import { Workflow } from '@caws-blueprint-component/caws-workflows';
...
new SourceFile(repository, 'README.md', 'This is the contents of my readme');
new Workflow(this, repository, {/**...workflowDefinition...**/});
```

This code would generate a single repository `myRepo` with a source file `README.md` at the root as well as the code.aws workflow.

## Asking for user input in the wizard

Many times authors will want to ask users for some input. The wizard is smart enough to dynamically generate itself from the blueprint's `options`
interface found at the top of the `blueprint.ts`. For example, adding a string field to this interface will prompt the user for a text input field.
Adding a enum field will create a radio selection. See [[Wizard|https://github.com/aws/caws-blueprints/wiki/Wizard]]  for more information. Just remember to add a corresponding entry in the
`defaults.json`.

Authors can (and should!) use this user input to change how and what code they generate.

## What is a preview bundle?

Blueprints write out 'preview bundles' as the result of a successful synthesis. A 'bundle' is really just folders to help code.aws determine which resources go where. For example,
under `src/` you might find stuff that gets deployed as source code or under `environments` you might find yaml representations of environments.
Authors generally don’t have to know this format if they are using blueprint components - each component will write to the proper place in the bundle.
Under the hood, the bundle is used by the code.aws deployment system to create and seed various code.aws resources from the blueprint. This bundle is also used by the preview flow to "preview" the generated code.

## What is Projen?

Projen is an open-source tool that blueprints use to keep themselves updated and all 'looking the same'. This tool allows us to keep blueprints
updated at scale, even after they’ve been created. Projen owns the configuration for a project and for the most part, it shouldn't impact most
authors from their day-to-day work. Occasionally, authors will need to run `yarn projen` to regenerate the configuration of their project, when they add dependencies
or otherwise change options in the `projenrc.ts`. Projen is also the underlying generation tool for blueprints to synthesize projects.
See [projen GitHub page](https://github.com/projen/projen) for more details.

## Communicating back to the user
Many times authors will want to communicate back to users in a rich way that goes beyond validation messages. For example, if a combination of options might produce a blueprint that doesn't make a lot of sense. Blueprints support communicating error messages back to the users invoking the synthesis. The base blueprint implements `throwSynthesisError(...)` function that expects a well typed error message. You can invoke this in your blueprint like this:

```
//blueprint.ts
this.throwSynthesisError({
   name: BlueprintSynthesisErrorTypes.BlueprintSynthesisError,
   message: 'hello from the blueprint! This is a custom error communicated to the user.'
})
```

This can be used to do complex validation via code.