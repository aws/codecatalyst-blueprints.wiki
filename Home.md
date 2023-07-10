# Introduction

Blueprints are code packages that generate projects. Authors publish blueprints into codecatalyst. Blueprints take user input options and based on the options, the blueprint creates (or modifies) a project. The codecatalyst team publishes several official blueprints (contained here), but anyone can make their own using the blueprint builder and blueprint components. 

## The problem we're solving

Traditionally, teams use templates to get started in the 'right way'. However, projects created from traditional templates become outdated as soon as the template standards change, requiring tedious manual updates to all prior projects just to adopt the latest changes. In practice this makes templates useless for defining, enforcing, or evolving best practices.

Thats why we built blueprints. Blueprints make standards a living, evolving concept rather than a static or point-in-time reference. 
Blueprints are living documents that can automatically (and safely) update all projects built from them as standards change over time. This means you can define and iterate on best practices in your blueprint, and then safely push those updates to all associated projects, creating multiple pull requests along the way. How does this work? [See blueprint resynthesis](todo-link)

## What can be generated with a Blueprint?

Blueprints can generate code in any language and create almost any CodeCatalyst resource. Blueprints can, for example, set up a web application project that contains a CDK stack and CodeCatalyst workflows that auto-deploys into an aws account.

# What are Blueprints?
Blueprints are bits of code published as NPM packages which are used to generate projects in codecatalyst. Blueprints can ask the user for input, then combine that with the blueprint's logic to output a project bundle, which Codecatalyst uses to make new resources. Blueprints often generate common files, configurations and workflows for a project 'type'.

## Blueprint Synthesis
Synthesis is the process of generating a CodeCatalyst project bundle that represents all the source code, configuration, and resources in a project. This bundle is then handed over to CodeCatalyst deployment APIs to deploy into a project.

This process can be run locally while developing a blueprint to emulate project creation without actually having to create a project in codecatalyst.
```
yarn blueprint:synth             # fast mode
yarn blueprint:synth --cache     # wizard emulation mode
```
For each option in the `wizard-options/`, Authors will see the blueprint execute itself by calling the main `blueprint.ts` class with that option merged on `defaults.json`. It’ll generate a new project bundle under the `synth/synth.<option-name>/proposed-bundle/` folder. Whatever ends up here is the project bundle that a blueprint generates given that set of options.

## Blueprint Resynthesis
Resynthesis is the process of rerunning blueprint synthesis with updated versions or options to propagate fixes and changes into existing projects. 
- Blueprint authors can define custom merge strategies in the blueprint code. 
- Blueprint authors define ownership boundaries in a `.ownership-file` file to specify which parts of the codebase a blueprint is allowed to update. The blueprint can propose updates to this file, but project developers ultimately control it. 

Blueprint resynthesis happens in two phases. First, it synthesizes a new bundle with the latest blueprint version and options. Then, it synthesizes a bundle with the old blueprint version and options as the common ancestor. For each file in both bundles, it finds a matching glob and strategy in the `.ownership-file` file to generate a 'resolved' file for the output. If no match is found, it performs a three-way merge by default. The 'resolved' bundle is then sent to CodeCatalyst deployment APIs which create pull requests as needed.


Resynthesis can be run locally to allow blueprint authors to reason about and test updates locally before deploying them. 
```
yarn blueprint:resynth             # fast mode
yarn blueprint:resynth --cache     # wizard emulation mode
```
For each option in the `wizard-options/`, Authors will see the blueprint execute resynthesis by calling the main `blueprint.ts` class with that option merged on `defaults.json`. It’ll generate several new project bundles under the `synth/resynth.<option-name>/` folder.
```
proposed-bundle - this is the output of a synthesis
existing-bundle - this is the existing code in your project (stable after the first generation)
ancestor-bundle - this is a common ancestor of proposed-bundle and existing-bundle
resolved-bundle - this is the bundle that is used to open PRs into your project
```
The contents of the resolved bundle are used for opening PRs into projects.

# Blueprint Development
[todo]

## Creating a new blueprint
[todo]

## Making some changes
[todo]

## Publishing a blueprint into codecatalyst
[todo]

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