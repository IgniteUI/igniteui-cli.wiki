# ig add

## Overview
`ig add [template] [name]` adds a template by its ID and providing a name.

The `add` command is supported on existing project created with the Ignite UI CLI. You cannot use the `add` command before creating a project using the `new` command or using the step by step guide which is invoked by the `ig` command. Another way to use the `add` command is in a project created with the Angular CLI but only after executing `ng add igniteui-angular` which will add the Ignite UI CLI to the project. 
The quickstart projects do not support the `add` command, meaning that you cannot add more components than the predefined ones for the given quickstart project.

## Arguments
<details>
  <summary>module <span align="right"><strong>(v2.0.0)</strong></span></summary>
  <p>
    <code>module</code> (alias: <code>-m</code>)
  </p>
  <p>
    <i>note: module argument is applicable only in Angular projects.</i>
  </p> 
  <p>
    Path to the module.ts file, relative to the /src/app/ folder, for the module where the new component should be registered:
  </p>
  <code>ig add grid newCombo --module=myModule/myModule.module.ts</code>
</details>
<details>
  <summary>skip-route <span align="right"><strong>(v3.2.0)</strong></span></summary>
  <p>
    <code>--skip-route</code> (alias: <code>-srk</code>)
  </p>
  <p>
    Don't auto-generate am app navigation route for the new component
  </p>
</details>

## <a id="ignite-ui-js-templates"></a>Ignite UI for jQuery templates
Following is a table that demonstrates what Ignite UI for jQuery templates are available in the supported frameworks:

| Template          |  Code and description                                             | jQuery             | Angular           | React  |
| ----------------- | ----------------------------------------------------------------- |--------------------| ----------------- | -----------------|
| <b>Grid</b>              |                                           |                       |                    |                   |
| grid              |<code>ig add grid newGrid</code><details><b>Features choices:</b> Sorting, Paging, Filtering</details> | :white_check_mark: |:white_check_mark:| :white_check_mark:|
|grid-custom        |<code>ig add grid-custom newCustomGrid</code><details><b>Features choices:</b> Sorting, Paging, Filtering, Selection, Updating, ColumnMoving, Summaries, Resizing, Hiding, GroupBy</details>|:white_check_mark:|:white_check_mark:|:white_check_mark:|
| grid-editing      |<code>ig add grid-editing   newGridEditing</code><details><b>Features choices:</b> Sorting, Paging, Filtering. Updating is enabled by default.</details>|:white_check_mark:| :white_check_mark: | :white_check_mark:|
| grid-export       | <code>ig add grid-export newGridExport</code><details>A template for exporting a Grid to Excel.</br><b>Features choices:</b> Sorting, Paging, Filtering, Summaries, Hiding</details>| :white_check_mark: | :white_check_mark:| :white_check_mark:|
| grid-templating   | <code>ig add grid-templating newGridTemplating</code><details><b>Features choices:</b> Sorting, Paging, Filtering</details>|:white_check_mark:|:white_check_mark:|:white_check_mark:|
| <b>Hierarchical Grid</b> |                                                                 | | | | |
| hierarchical-grid |<code>ig add hierarchical-grid newHierarchicalGrid</code><details><b>Features choices:</b> Sorting, Paging, Filtering</details> |:white_check_mark: | :white_check_mark:   | :white_check_mark: |
| hierarchical-grid-custom|<code>ig add hierarchical-grid-custom newCustomHierarchicalGrid</code><details><b>Features choices:</b> Sorting, Paging, Filtering, Selection, Updating, ColumnMoving, Summaries, Resizing, Hiding</details>| :white_check_mark:| :white_check_mark:| :white_check_mark:|
|hierarchical-grid-editing |<code>ig add hierarchical-grid-editing newHierarchicalGridEditing</code><details><b>Sorting, Paging, Filtering. Updating is enabled by default.</details>|:white_check_mark:|:white_check_mark:|:white_check_mark:|
|hierarchical-grid-export| <code>ig add hierarchical-grid-export newHierarchicalGridExport</code><details>A template for exporting a Hierarchical Grid to Excel.</br><b>Features choices:</b> Sorting, Paging, Filtering, Summaries, Hiding</details>|:white_check_mark:|:white_check_mark:|:white_check_mark:|
|<b>Tree Grid</b>   |                    |                      |                    |              |
| tree-grid         |<code>ig add tree-grid newTreeGrid</code><details>A basic Tree Grid template.</br><b>Features choices:</b> Sorting, Paging, Filtering, Summaries, Hiding</details>|:white_check_mark: | :white_check_mark:   | :white_check_mark: |
| tree-grid-custom  |<code>ig add tree-grid-custom newCustomTreeGrid</code><details>A template allowing you to create a Tree Grid with enabled features of your choice.</br><b>Features choices:</b> Sorting, RowSelectors, Filtering, Updating, ColumnMoving, Resizing, Hiding</details>|:white_check_mark:| :white_check_mark: | :white_check_mark: |
| tree-grid-editing | <code>ig add tree-grid-editing newTreeGridEditing</code><details><b>Features choices:</b> Sorting, Filtering</details>|:white_check_mark:| :white_check_mark: | :white_check_mark: |
|tree-grid-export | <code>ig add tree-grid-export newTreeGridExport</code><details>A template for exporting a Tree Grid to Excel.</br><b>Features choices:</b> Filtering, Summaries, Hiding</details>| :white_check_mark: | :white_check_mark:| :white_check_mark: |
|tree-grid-file-explorer|<code>ig add tree-grid-file-explorer newTreeGridFileExplorer</code><details><b>Features choices:</b> Sorting</details>|:white_check_mark: | :white_check_mark:  | [:construction: #36](https://github.com/IgniteUI/igniteui-cli/issues/36) |
| <b>Editors</b>           || | | | |
| text-editor       |<code>ig add text-editor newTextEditor</code><details>The text editor is a control that renders an input field which can be formatted for single or multiline input.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
|numeric-editor |<code>ig add numeric-editor newNumericEditor</code><details>The numeric editor is a control that renders an input field which only accepts numeric digits.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
|currency-editor |<code>ig add currency-editor newCurrencyEditor</code><details>The currency editor is a control which renders an input field which only accepts numeric values, formatted as various currency types.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
|mask-editor |<code>ig add mask-editor newMaskEditor</code><details>The mask editor is a control that renders an input field enforces input restrictions as determined by a given input mask.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
|date-picker |<code>ig add date-picker newDatePicker</code><details>The date picker allows you to have input field with dropdown calendar and specified by developer display date format.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
|<b>Combo</b>       | | | | |
| combo             | <code>ig add combo newCombo</code><details>The combo is a combo box control that offers auto-complete, auto-suggest, and rich editing capabilities.</details>|:white_check_mark: | :white_check_mark:   | :white_check_mark: |
|<b>Charts</b>| | | | | |
| bar-chart         |<code>ig add bar-chart newBarChart</code><details>Bar series template of Data Chart.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| column-chart      |<code>ig add column-chart newColumnChart</code><details>Column series template of Data Chart.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| doughnut-chart    |<code>ig add doughnut-chart newDoughnutChart</code><details>The Doughnut Chart allows for proportionally illustrating the occurrences of a variable. The inner radius of the control is configurable, and the Doughnut Chart’s series provides a built-in support for selecting and exploding its slices.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| financial-chart   |<code>ig add financial-chart newFinancialChart</code><details>Financial series template of Data Chart</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| funnel-chart      |<code>ig add funnel-chart newFunnelChart</code><details>The Funnel Chart control provides functionality for displaying funnel charts in HTML5 web applications and sites based on the Canvas element and its associated API.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| line-chart        |<code>ig add line-chart newLineChart</code><details>Line series template of Data Chart</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| pie-chart         |<code>ig add pie-chart newPieChart</code><details>The Pie Chart provides functionality for displaying various kinds of charts in web applications based on the HTML5 Canvas element.</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| radial-chart      |<code>ig add radial-chart newRadialChart</code><details>Radial series template of Data Chart</details>| :white_check_mark: | :white_check_mark:   | :white_check_mark: |
| scatter-chart     |<code>ig add scatter-chart newScatterChart</code><details>Scatter series template of Data Chart</details>| :white_check_mark: | N/A                 | :white_check_mark: |

## Ignite UI for Angular templates
Following is a table that demonstrates what Ignite UI for Angular templates are available:

| Template          |  Code and description                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------  |
|<b>Grids & Lists</b>|                                                                                              |
|grid               |<code>ig add grid newGrid</code><details>Basic template for IgxGrid.</details>                 |
|grid-batch-editing |<code>ig add grid-batch-editing newGridBatchEditing</code><details>Sample IgxGrid with batch editing.</details>                 |
|custom-grid        |<code>ig add custom-grid newCustomGrid</code><details>IgxGrid with optional features like sorting, filtering, editing, etc.</details>|
|grid-summaries     |<code>ig add grid-summaries newGridSummaries</code><details>IgxGrid with summaries feature.</details>|
|grid-multi-column-headers|<code>ig add grid-multi-column-headers newGridMultiColumnHeaders</code><details>IgxGrid with multiple header columns.</details>
|tree grid          |<code>ig add custom-tree-grid newCustomTreeGrid</code><details>IgxTreeGrid with optional features like sorting, filtering, row editing, etc.</details>                              |       
|list               |<code>ig add list newList</code><details>Basic IgxList.</details>                              |
|combo              |<code>ig add combo newCombo</code><details>Basic IgxCombo with templating.</details>           |
|<b>Charts</b>      |                                                                                               |
|category chart     | <code>ig add category-chart newCategoryChart</code><details>Basic category chart with chart type selector.</details>| 
|financial chart    | <code>ig add financial-chart newFinancialChart</code><details>Basic financial chart with automatic toolbar and type selection.</details>|                
|<b>Gauges</b>|                                                                                                     |
|bullet graph       |<code>ig add bullet-graph newBulletGraph</code><details>IgxBulletGraph with different animations.</details>|
|linear gauge       |<code>ig add linear-gauge newLinearGauge</code><details>IgxLinearGauge with different animations.</details>|
|radial gauge       |<code>ig add radial-gauge newRadialGauge</code><details>IgxRadialGauge with different animations.</details>|
|<b>Layouts</b>     |                                                                                               |
|accordion          |<code>ig add accordion newAccordion</code><details>Basic IgxAccordion.</details>|
|dock-manager (v5.2.0)| <code>ig add dock-manager newDockManager</code><details>A dock-manager with nine content slots.</details> |
|carousel           | <code>ig add carousel newCarousel</code><details>Basic IgxCarousel.</details>                 |
|tabs               | <code>ig add tabs newTabs</code><details>Basic IgxTabs.</details>                             |
|bottom-nav         | <code>ig add bottom-nav newBottomNav</code><details>Three item bottom-nav template.</details> |        
|<b>Data Entry & Display</b>|   
|chip               | <code>ig add chip newChip</code><details>Basic IgxChip.</details>                             |
|dropdown           | <code>ig add dropdown newDropDown</code><details>Basic IgxDropDown.</details>                 |  
|select (v4.1.0)    | <code>ig add select newSelect</code><details>Basic IgxSelect.</details>|       
|select (v4.1.0)    | <code>ig add select-groups newGroupsSelect</code><details>Select With Groups.</details>       |       
|select (v4.1.0)    | <code>ig add select-in-form newFormSelect</code><details>IgxSelect in a form.</details>       |                                                                           
|input group        | <code>ig add input-group newInputGroup</code><details>Basic IgxInputGroup form view.</details>|            
|<b>Interactions</b>|   
|dialog             | <code>ig add dialog newDialog</code><details>Basic IgxDialog.</details>                       | 
|tooltip            | <code>ig add tooltip newTooltip</code><details>A fully customizable tooltip.</details>        |
|<b>Scheduling</b>  |                                                                                               |
|date-picker        | <code>ig add date-picker newDatePicker</code><details>Basic IgxDatePicker.</details>          |
|time-picker        | <code>ig add time-picker newTimePicker</code><details>Basic IgxTimePicker.</details>          |
|calendar           | <code>ig add calendar newCalendar</code><details>IgxCalendar with single selection.</details> |


>[!NOTE]
> After `13.1.0` and based on the project type (legacy or standalone), the add command will add a standalone component template or module based one.

## Ignite UI for React templates (v4.0.0)
Following is a table that demonstrates what Ignite UI for React templates are available:

| Template          |  Code and description                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------  |
|<b>Grids & Lists</b>|                                                                                              |
|grid               |<code>ig add grid newGrid</code><details>Basic template for IgxGrid.</details>                 |
|<b>Charts</b>      |                                                                                               |
|category chart     | <code>ig add category-chart newCategoryChart</code><details>Basic category chart.</details>| 
|financial chart    | <code>ig add financial-chart newFinancialChart</code><details>Basic financial chart with automatic toolbar.</details>|
|doughnut chart    | <code>ig add doughnut-chart newDoughnutChart</code><details>Basic doughnut chart with legend.</details>|  
|pie chart    | <code>ig add pie-chart newPieChart</code><details>Basic pie chart with legend.</details>|                
|<b>Gauges</b>|                                                                                                     |
|bullet graph       |<code>ig add bullet-graph newBulletGraph</code><details>Basic IgrBulletGraph template.</details>|
|linear gauge       |<code>ig add linear-gauge newLinearGauge</code><details>Basic IgrLinearGauge template.</details>|
|radial gauge       |<code>ig add radial-gauge newRadialGauge</code><details>Basic IgrRadialGauge template.</details>|
