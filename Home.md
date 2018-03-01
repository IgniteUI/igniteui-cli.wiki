# Ignite UI CLI

### Overview
The Ignite UI CLI is a tool to initialize, develop, scaffold  and maintain applications in a wide variety of frameworks. It provides you with predefined templates for [Ignite UI for JavaScript](https://www.infragistics.com/products/ignite-ui) and [Ignite UI for Angular](https://www.infragistics.com/products/ignite-ui-angular) controls. Ignite UI CLI will give you a quick-start for your next project even if you are a newcomer to the Ignite UI products and to the target frameworks.<br/>
**You can create projects and add Ignite UI for JavaScript controls in [jQuery](https://jquery.com), [Angular](https://angular.io) or [React](https://reactjs.org), executing the very same commands.**<br/>
Using the Ignite UI CLI, you can also get advantage of the Ignite UI for Angular controls and you can implement them in your Angular 5 applications.

### Getting Started
To install the Ignite UI CLI:
```
npm install -g igniteui-cli
```

To get a [guided experience](step-by-step) through the available options, simply run:
```
ig
```

If you prefer to provide the commands for generating an Ignite UI project, adding a new component, building and serving the project by yourself, you can use the following:
```
ig new <project name> --framework=<framework> --type=<proj-type> --theme=<theme>
cd <project name>
ig add <component/template> <component_name>
ig build
ig start
```
For Angular projects, navigate to http://localhost:4200/. The app will automatically reload if you change any of the source files.<br/>
**Note:** For jQuery projects - navigate to http://localhost:3000/, for Angular Wrappers projects - navigate to http://localhost:3001/ and for React projects - http://localhost:3002/

### Available Commands
* [ig new](new)
* [ig add](add)
* [ig start](start)
* [ig build](build)
* [ig quickstart](quickstart)
* [ig generate](generate)
* [ig help](help)
* [ig config](config)

