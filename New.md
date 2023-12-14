# ig new

## Overview
`ig new [name]` creates a new Ignite UI application.

Using the `new` command, you can create a new jQuery, Angular or React application.
The application will be configured to use either [Ignite UI for JavaScript](#ignite-ui-js), [Ignite UI for React](#ignite-ui-react) or [Ignite UI for Angular](#ignite-ui-ng) controls.
The new application is created in a directory of the same name.
Keep in mind that creating a new application inside an existing application is not supported.

## Arguments
<details>
  <summary>name</summary>
  <p>
    <code>name</code> (alias: <code>-n</code>)
  </p>
  <p>
    The name of the application. The application is created inside a directory with the same name.
  </p>
</details>

<details>
  <summary>framework</summary>
  <p>
    <code>--framework</code> (alias: <code>-f</code>) <em>default value: "jquery"</em>
  </p>
  <p>
    Framework to setup project for. The supported frameworks are jQuery, Angular and React.
  </p>
</details>

<details>
  <summary>type</summary>
  <p>
    <code>--type</code> (alias: <code>-t</code>)
  </p>
  <p>
    The available project types depend on the selected framework. Currently, when creating an Angular project, you can select between `ig-ts` and `igx-ts` types (the latter for applications that are configured to use Ignite UI for Angular). jQuery and React projects support a single type only - `js` for jQuery and `es6` for React. As those are default project types, you do not need to provide `--type` argument when creating jQuery or React projects.
  </p>
</details>

<details>
  <summary>theme</summary>
  <p>
    <code>--theme</code> (alias: <code>-th</code>)
  </p>
  <p>
    Project theme (depends on project type).
  </p>
</details>

<details>
  <summary>skip-git</summary>
  <p>
    <code>--skip-git</code> (alias: <code>--sg</code>)
  </p>
  <p>
    When this option is used, the automatic repository initialization with Git will be skipped. If the option is omitted, then the global <a href="config">skipGit</a> configuration property is used.
  </p>
</details>

<details>
  <summary>skip-install <span align="right"><strong>(v4.0.0)</strong></span></summary>
  <p>
    <code>--skip-install</code> (alias: <code>--si</code>)
  </p>
  <p>
    Since v4.0.0 the <code>ig new</code> command will install package dependencies when the project is created. Passing this flag will skip the initial installation.
  </p>
</details>

<details>
  <summary>template <span align="right"><strong>(v3.0.0)</strong></span></summary>
  <p>
    <code>--template</code>
  </p>
  <p>
    Use this option if there are different project templates for a specific framework type. 
    Currently this option is available only for Ignite UI for Angular igx-ts and Ignite UI for Web Components project types. The possible values are as it follows:
 
| template id | template description |
| --- | --- |
| empty | Project structure with routing and a home page |
| side-nav | Project structure with side navigation drawer |
| side-nav-auth | Side navigation project extended with user authentication module (currently only available for Ignite UI for Angular) |

  </p>
</details>

### <a id="ignite-ui-js"></a>Creating Ignite UI for JavaScript applications
To create an application that is configured to use the Ignite UI for JavaScript controls, you need to provide the desired framework you want to work with as an argument. Following are examples of how to use the `new` command to create an Ignite UI for JavaScript applications in all supported frameworks:<br/>

| Framework | Command |
| --------- | ------- |
| jQuery    | <code>ig new newIgniteUIjQuery</code><details>jQuery is the default choice so you do not need to provide the "framework" argument.</details>|
| React Wrappers |  <code>ig new newIgniteUIReact --framework=react</code><details><b>Using aliases: </b><code>ig new newIgniteUIReact -f=react</code></details> |
| Angular Wrappers  | <code>ig new newIgniteUIAngular --framework=angular --type=ig-ts</code><details><b>Using aliases: </b><code>ig new newIgniteUIAngular -f=angular -t=ig-ts</code></details> |
| Web Components | <code>ig new newIgniteUIWebComponents --framework=webcomponents</code><details><b>Using aliases: </b><code>ig new newIgniteUIWebComponents -f=webcomponents</code></details> |

### <a id="ignite-ui-react"></a>Creating Ignite UI for React applications (v4.0.0)
To create an application that is configured to use the Ignite UI for React controls, you need to provide the desired framework (`--framework=react`) you want, as well as the type of the project (`--type=igr-es6`). The following is an examples of how to use the `new` command to create an Ignite UI for React application:<br/>

| Framework | Command |
| --------- | ------- |
| React    | <code>ig new newIgniteUIReact --framework=react --type=igr-es6</code><details>To create a project using React components, be sure to type `--type=igr-es6`. Omitting this will create a project that uses the IgniteUI for Javascript React Wrappers.</details>|

### <a id="ignite-ui-ng"></a>Creating Ignite UI for Angular applications
To create an application that is configured to use the Ignite UI for Angular controls, you need to provide "igx-ts" as your  project type argument.<br/>

| Framework | Command |
| --- | --- |
| Angular    | <code>ig new newIgniteUIAngular --framework=angular --type=igx-ts --template=side-nav</code><details><b>Using aliases: </b><code>ig new newIgniteUIAngular -f=angular -t=igx-ts --template=side-nav</code></details> |

>[!NOTE]
> After `v13.1.0` the `new` command will generate Angular applications with standalone components by default. Legacy (NgModule based) applications are still supported by providing the `--type=igx-ts-legacy` flag.

### <a id="ignite-ui-ng"></a>Creating Ignite UI for Web Components applications
To create an application that is configured to use the Ignite UI for Web Components controls, you need to you need to execute the following command:<br/>

| Framework | Command |
| --- | --- |
| Web Components    | <code>ig new newIgniteUIWebComponents --framework=webcomponents</code><details><b>Using aliases: </b><code>ig new newIgniteUIAngular -f=webcomponents</code></details> |
