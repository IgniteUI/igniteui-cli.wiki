<p align="right">Introduced in Ignite UI CLI <strong>v1.3.0</strong></p>

## ig list
The `ig list` lists all templates for the specified framework and type. When you run the command within a project folder it will list all templates for the project's framework and type, even if you provide different ones.

## Arguments
<details>
  <summary>framework</summary>
  <p>
    <code>--framework</code> (alias: <code>-f</code>) <em>default value: "jquery"</em>
  </p>
  <p>
    Framework to setup the template for. Your custom template will be available only when creating a project in the respective framework. The supported frameworks are jQuery, Angular and React.
  </p>
</details>

<details>
  <summary>type</summary>
  <p>
    <code>--type</code> (alias: <code>-t</code>)
  </p>
  <p>
    The available project types depend on the selected framework. Currently, Angular, React, Web Components and jQuery projects support a single type only - `igx-ts`, `igr-ts`, `igc-ts` and `js` respectively. As those are default project types, you do not need to provide `--type` argument explicitly.
  </p>
</details>

### Listing all templates for specific framework
To list all templates for specific framework run `list` outside a project folder. Following are examples of how to use the `list` command:

| Framework | Code                                    |
| --------- | --------------------------------------- |
| Angular | <code>ig list --framework=angular --type=igx-ts</code><details><b>Using aliases: </b><code>ig l -f=angular -t=igx-ts</code></details>|
| React   | <code>ig list --framework=react --type=igr-ts</code><details><b>Using aliases: </b><code>ig l -f=react -t=igr-ts</code></details>|
| Web Components | <code>ig list --framework=webcomponents --type=igc-ts</code><details><b>Using aliases: </b><code>ig l -f=webcomponents -t=igc-ts</code></details>|
| jQuery  |  <code>ig list --framework=jquery</code><details><b>Using aliases: </b><code>ig l -f=jquery</code></details>|

### Listing all templates for specific project
To list all templates for specific project run `list` from the project folder:\
<code>ig list</code>