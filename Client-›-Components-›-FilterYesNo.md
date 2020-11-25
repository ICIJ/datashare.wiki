# FilterYesNo

> A Filter component to boolean values. Currently used for the "starred" filter but should be made generic in future versions.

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

| Event name                 | Type      | Description |
| -------------------------- | --------- | ----------- |
| update:modelQuery          | undefined |
| add-filter-values          | undefined |
| selected-values-from-store |           |
| reset-filter-values        | undefined |

---
