# DocumentLocalSearchInput

> A form to search for terms inside the current document.

## Props

| Prop name              | Description                                                                                     | Type    | Values | Default                                            |
| ---------------------- | ----------------------------------------------------------------------------------------------- | ------- | ------ | -------------------------------------------------- |
| shortkeyScope          | Name of the scope for the shortkey settings.&lt;br/&gt;`@default` Name of the current component | string  | -      | function() {<br/> return this.\$options.name<br/>} |
| v-model                | An object containing a property `label` to use as search term&lt;br/&gt;`@model` true           | object  | -      |                                                    |
| searchIndex            | The position of the current occurrence of the term&lt;br/&gt;`@default` 0                       | number  | -      | 0                                                  |
| searchOccurrences      | The total number of occurrences found in the document&lt;br/&gt;`@default` 0                    | number  | -      | 0                                                  |
| searchWorkerInProgress | True if a worker is currently searching for the term                                            | boolean | -      |                                                    |

## Events

| Event name       | Properties | Description                                       |
| ---------------- | ---------- | ------------------------------------------------- |
| input            |            |
| start            |            | User started to search a term                     |
| previous         |            | User selected the previous occurrence of the term |
| next             |            | User selected the next occurrence of the term     |
| update:activated |            | User lost focus on the search input               |

---
