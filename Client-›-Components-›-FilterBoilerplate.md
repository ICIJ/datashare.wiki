# FilterBoilerplate

> A base component to wrap other filter components. Not intended to be used directly.
> This was created to implement an "extendable" component with template slots because Vue.js doesn't allow to extend
> a component while redefining only "slots" in its templates.

## Props

| Prop name              | Description                                                             | Type    | Values | Default |
| ---------------------- | ----------------------------------------------------------------------- | ------- | ------ | ------- |
| filter                 |                                                                         | object  | -      |         |
| hideHeader             |                                                                         | boolean | -      | false   |
| hideSearch             |                                                                         | boolean | -      | false   |
| hideShowMore           |                                                                         | boolean | -      | false   |
| hideExclude            |                                                                         | boolean | -      | false   |
| hideFooter             |                                                                         | boolean | -      | false   |
| showResultsBeforeReady |                                                                         | boolean | -      | false   |
| modelQuery             | Search query on the filter                                              | string  | -      | ''      |
| collapsedIfNoValues    | Etheir or not the items should be collapsed when no values are selected | boolean | -      | true    |
| infiniteScroll         | Either or not results should be loaded on scroll                        | boolean | -      | true    |
| dark                   | Display the filter on dark background                                   | boolean | -      | true    |

## Events

| Event name                 | Type      | Description                                                  |
| -------------------------- | --------- | ------------------------------------------------------------ |
| update:modelQuery          | undefined |
| add-filter-values          | undefined |
| selected-values-from-store |           |
| reset-filter-values        | undefined |
| async-search               | undefined | Triggered when user starts to search in the filter values.   |
| aggregate                  | undefined | Triggered when a filter received instruction to be load data |

## Slots

| Name        | Description | Bindings                                                                                                                                                                                                                                                                                                      |
| ----------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| header      |             |                                                                                                                                                                                                                                                                                                               |
| title       |             |                                                                                                                                                                                                                                                                                                               |
| search      |             |                                                                                                                                                                                                                                                                                                               |
| items       |             | [<br> {<br> "name": "items",<br> "title": "binding"<br> },<br> {<br> "name": "options",<br> "title": "binding"<br> },<br> {<br> "name": "selected",<br> "title": "binding"<br> },<br> {<br> "name": "total-count",<br> "title": "binding"<br> },<br> {<br> "name": "query",<br> "title": "binding"<br> }<br>] |
| all         |             |                                                                                                                                                                                                                                                                                                               |
| items-group |             | [<br> {<br> "name": "items",<br> "title": "binding"<br> },<br> {<br> "name": "options",<br> "title": "binding"<br> },<br> {<br> "name": "selected",<br> "title": "binding"<br> }<br>]                                                                                                                         |
| item        |             | [<br> {<br> "name": "item",<br> "title": "binding"<br> },<br> {<br> "name": "label",<br> "title": "binding"<br> },<br> {<br> "name": "value",<br> "title": "binding"<br> },<br> {<br> "name": "selected",<br> "title": "binding"<br> }<br>]                                                                   |

---
