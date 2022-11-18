# SearchBarInput

> The general search input group with field options.

## Props

| Prop name     | Description                     | Type    | Values           | Default                                        |
| ------------- | ------------------------------- | ------- | ---------------- | ---------------------------------------------- |
| placeholder   | Placeholder in the search bar.  | string  | -                | function () { this.\$t('search.placeholder') } |
| v-model       | Search input query              | string  | -                |                                                |
| size          | Search input size               | string  | `sm`, `md`, `lg` | 'md'                                           |
| disableSubmit | Disable submit button           | boolean | -                | false                                          |
| hideTips      | Hide tips icon in the input bar | boolean | -                |                                                |

## Events

| Event name | Properties | Description |
| ---------- | ---------- | ----------- |
| blur       |            |
| input      |            |
| focus      |            |
| update     |            |

## Slots

| Name        | Description | Bindings |
| ----------- | ----------- | -------- |
| fields      |             |          |
| suggestions |             |          |

---
