# Testing CLI

Let's say that we have alpha/beta/rc tagged in the CLI - e.g. [9.0.5-beta.0](https://github.com/IgniteUI/igniteui-cli/releases/tag/v9.0.5-beta.0). 

> Note: To release package follow the [publishing new version](https://github.com/IgniteUI/igniteui-cli/wiki/publishing-new-versions) topic

```
npm i igniteui-cli@9.0.5-beta.0
```

From there on you can follow the [Getting Started with Ignite UI CLI](https://www.infragistics.com/products/ignite-ui-angular/angular/components/general/cli/getting-started-with-cli) topic and test the generated Angular projects.

Using the wizard (step by step prompt):
 - empty project
 - a project with all the components and scenarios
 - a project with a component or scenario with login and custom theme.
 - authentication project

Using commands from the topic [Getting Started with Ignite UI CLI](https://www.infragistics.com/products/ignite-ui-angular/angular/components/general/cli/getting-started-with-cli):
 - empty new project
 - at least adding one component and one scenario (testing all the components with the wizard above will guarantee properly generation for other components)
 - authentication project
 - when there is a major release it is good to test both free and licensed packages.

For other projects like angular wrappers, react, react wrappers and web-components testing should be generating a project with all the components.

When a project is generated you need to test the following:
 - console errors (for a project with all the components you need to navigate through all the samples)
 - proper UI and experience for each of the samples
 - no lint errors
 - passing tests

For the above, you can use the VS Code `npm scripts` window in the Explorer tab and start each command them from there:

![](https://i.ibb.co/3h01kMQ/npm-script.png)



# Testing schematics

# Testing CodeGen with the new version