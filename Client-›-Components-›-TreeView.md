# TreeView

> A view listing directories from a specific path.

## Props

| Prop name     | Description                                            | Type    | Values | Default           |
| ------------- | ------------------------------------------------------ | ------- | ------ | ----------------- |
| v-model       | List directories from this path.                       | string  | -      |                   |
| project       | The ES index                                           | string  | -      | 'local-datashare' |
| selectedPaths | A list of selected paths                               | array   | -      | []                |
| selectable    | Either or not paths can be selected                    | boolean | -      | false             |
| count         | Show the number of documents by directory.             | boolean | -      | false             |
| size          | Show the size of documents by directory.               | boolean | -      | false             |
| noHeader      | Deactivate the header (including breadcrumb and total) | boolean | -      | false             |
| noBars        | Deactivate the bar chart bellow each folder            | boolean | -      | false             |
| compact       | Display the tree view in compact mode                  | boolean | -      | false             |
| preBodyBuild  |                                                        | func    | -      | identity          |

## Events

| Event name           | Type      | Description                                                                                    |
| -------------------- | --------- | ---------------------------------------------------------------------------------------------- |
| input                |           |
| checked              | undefined | The selectedPaths are updated (depracated event).                                              |
| update:selectedPaths | undefined | The selectedPaths are updated. New way to propagate change compatible with the .sync modifier. |
| update:directories   | undefined | Called when directories are loaded                                                             |

---
