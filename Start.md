# ig start

## Overview
`ig start` builds the application, starts a web server and opens the application in the default browser.

## Arguments
<details>
  <summary>port <span align="right"><strong>(v2.0.0)</strong></span></summary>
  <p>
    <code>--port</code> (alias: <code>-p</code>) <em>default value: defaultPort specified in the project specific ignite-ui-cli.json file.</em>
  </p>
  <p>
     Can optionally pass a port to be used when serving the application. 
  </p>
</details>

<br>

| Framework | Project type| Port | Code |
| --- | --- | --- | --- |
| Angular | Ignite UI for Angular (`igx-ts`) | http://localhost:4200/ | <code>ig start --port=1234</code><details><b>Using aliases: </b><code>ig start -p=1234</code> |
|  |  Ignite UI Angular Wrappers (`ig-ts`) | http://localhost:3001/ |  <code>ig start --port=1234</code><details><b>Using aliases: </b><code>ig start -p=1234</code> |
| jQuery | default (`js`) | http://localhost:3000/ |  <code>ig start --port=1234</code><details><b>Using aliases: </b><code>ig start -p=1234</code> |
| React | Ignite UI React Wrappers (`es6`) | http://localhost:3002/ |  <code>ig start --port=1234</code><details><b>Using aliases: </b><code>ig start -p=1234</code> |
|  | Ignite UI for React (`igr-es6`) <br> Introduced in Ignite UI CLI <strong>v4.0.0</strong> | http://localhost:3003/ |  <code>ig start --port=1234</code><details><b>Using aliases: </b><code>ig start -p=1234</code> |