To allow external developers to add their own components, we added markers
called "hooks" in strategic locations on the user interface  where a user can
define new Vue Component.

## Hooks locations

| Component | Name |
| --- | --- |
| [src/components/AppNav.vue](Client-›-Components-›-AppNav) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppNav.vue#L3) | `search.nav:before` |
| [src/components/AppNav.vue](Client-›-Components-›-AppNav) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppNav.vue#L12) | `search.nav:after` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L16) | `app-sidebar.menu:before` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L94) | `app-sidebar.menu:after` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L95) | `app-sidebar.help:before` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L114) | `app-sidebar.help:after` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L115) | `app-sidebar.guides:before` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L131) | `app-sidebar.guides:after` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L132) | `app-sidebar.locales:before` |
| [src/components/AppSidebar.vue](Client-›-Components-›-AppSidebar) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/AppSidebar.vue#L151) | `app-sidebar.locales:after` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L225) | `document.content:before` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L229) | `document.content.toolbox:before` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L242) | `document.content.toolbox:after` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L245) | `document.content.ner:before` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L255) | `document.content.ner:after` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L257) | `document.content.body:before` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L259) | `document.content.body:after` |
| [src/components/DocumentContent.vue](Client-›-Components-›-DocumentContent) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/DocumentContent.vue#L262) | `document.content:after` |
| [src/components/FiltersPanel.vue](Client-›-Components-›-FiltersPanel) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/FiltersPanel.vue#L4) | `filters-panel:before` |
| [src/components/FiltersPanel.vue](Client-›-Components-›-FiltersPanel) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/FiltersPanel.vue#L6) | `filters-panel.toolbar:before` |
| [src/components/FiltersPanel.vue](Client-›-Components-›-FiltersPanel) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/FiltersPanel.vue#L26) | `filters-panel.toolbar:after` |
| [src/components/FiltersPanel.vue](Client-›-Components-›-FiltersPanel) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/FiltersPanel.vue#L28) | `filters-panel.filters:before` |
| [src/components/FiltersPanel.vue](Client-›-Components-›-FiltersPanel) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/FiltersPanel.vue#L31) | `filters-panel.filters:after` |
| [src/components/FiltersPanel.vue](Client-›-Components-›-FiltersPanel) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/components/FiltersPanel.vue#L32) | `filters-panel:after` |
| [src/pages/App.vue](Client-›-Pages-›-App) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/App.vue#L3) | `app:before` |
| [src/pages/App.vue](Client-›-Pages-›-App) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/App.vue#L27) | `app:after` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L11) | `document.header:before` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L13) | `document.header.name:before` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L15) | `document.header.name:after` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L17) | `document.header.tags:before` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L25) | `document.header.tags:after` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L26) | `document.header.nav:before` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L29) | `document.header.nav.items:before` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L43) | `document.header.nav.items:after` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L46) | `document.header.nav:after` |
| [src/pages/DocumentView.vue](Client-›-Pages-›-DocumentView) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/DocumentView.vue#L47) | `document.header:after` |
| [src/pages/Landing.vue](Client-›-Pages-›-Landing) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Landing.vue#L3) | `landing.form:before` |
| [src/pages/Landing.vue](Client-›-Pages-›-Landing) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Landing.vue#L5) | `landing.form.heading:before` |
| [src/pages/Landing.vue](Client-›-Pages-›-Landing) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Landing.vue#L9) | `landing.form.heading:after` |
| [src/pages/Landing.vue](Client-›-Pages-›-Landing) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Landing.vue#L11) | `landing.form.project:before` |
| [src/pages/Landing.vue](Client-›-Pages-›-Landing) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Landing.vue#L20) | `landing.form.project:after` |
| [src/pages/Landing.vue](Client-›-Pages-›-Landing) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Landing.vue#L22) | `landing.form:after` |
| [src/pages/Search.vue](Client-›-Pages-›-Search) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Search.vue#L3) | `search:before` |
| [src/pages/Search.vue](Client-›-Pages-›-Search) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Search.vue#L15) | `search.body:before` |
| [src/pages/Search.vue](Client-›-Pages-›-Search) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Search.vue#L44) | `search.body:after` |
| [src/pages/Search.vue](Client-›-Pages-›-Search) — [source](https://github.com/ICIJ/datashare-client/blob/master/src/pages/Search.vue#L46) | `search:after` |
