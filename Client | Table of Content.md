# Datashare Client Components

This project uses [Vue.js](https://vuejs.org) framework. Here are all the
components used in this application.

## Widgets

These widgets are used on the insights page.

* [WidgetDiskUsage](Client | Components | WidgetDiskUsage.md) <br />— _Widget to display the disk space occupied by indexed files on the insights page._
* [WidgetDocumentsByCreationDate](Client | Components | WidgetDocumentsByCreationDate.md) <br />— _Widget to display the number of file by creation date on the insights page._
* [WidgetDocumentsByCreationDateByPath](Client | Components | WidgetDocumentsByCreationDateByPath.md) <br />— _Widget to display number of files by creation date by directory on the insights page._
* [WidgetEmpty](Client | Components | WidgetEmpty.md) <br />— _A placeholder widget for the insights page. This widget is not intended to be usued directly._
* [WidgetFileBarometer](Client | Components | WidgetFileBarometer.md) <br />— _Widget to display the number of indexed files on the insights page._
* [WidgetText](Client | Components | WidgetListGroup.md) <br />— _Widget to display a list of items or links on the insights page._
* [WidgetText](Client | Components | WidgetText.md) <br />— _Widget to display text on the insights page._

## Filters

These filters are used on the search filters panel.

* [FilterBoilerplate](Client | Components | FilterBoilerplate.md) <br />— _A base component to wrap other filter components. Not intended to be used directly._
* [FilterDate](Client | Components | FilterDate.md) <br />— _A Filter component to list unique date values by month._
* [FilterDateRange](Client | Components | FilterDateRange.md) <br />— _A Filter component to pick a date range._
* [FilterNamedEntity](Client | Components | FilterNamedEntity.md) <br />— _A Filter component to list named entity for a specific type._
* [FilterPath](Client | Components | FilterPath.md) <br />— _A Filter component to list unique directory paths._
* [FilterPathTree](Client | Components | FilterPathTree.md) <br />— _A child of the FilterPath component to display a list of node of the path tree._
* [FilterPathTreeNode](Client | Components | FilterPathTreeNode.md) <br />— _A child of the FilterPathTree component to display a node._
* [FilterProject](Client | Components | FilterProject.md) <br />— _A Filter component to list projects._
* [FilterRecommendedBy](Client | Components | FilterRecommendedBy.md) <br />— _A Filter component to list number of document recommended by each user._
* [FilterSearch](Client | Components | FilterSearch.md) <br />— _A panel to search into a specific filter._
* [FilterText](Client | Components | FilterText.md) <br />— _A Filter component to list unique text values._
* [FilterYesNo](Client | Components | FilterYesNo.md) <br />— _A Filter component to boolean values. Currently used for the &quot;starred&quot; filter but should be made generic in future versions._

## Pages

All pages components.

* [App](Client | Pages | App.md) 
* [BatchSearches](Client | Pages | BatchSearch.md) 
* [BatchSearchResults](Client | Pages | BatchSearchResults.md) 
* [DocumentView](Client | Pages | DocumentView.md) 
* [Error](Client | Pages | Error.md) 
* [indexing](Client | Pages | Indexing.md) 
* [Insights](Client | Pages | Insights.md) 
* [Landing](Client | Pages | Landing.md) 
* [Login](Client | Pages | Login.md) 
* [RouteDoc](Client | Pages | RouteDoc.md) 
* [Search](Client | Pages | Search.md) 
* [Settings](Client | Pages | Settings.md) 
* [UserHistory](Client | Pages | UserHistory.md) 

## Others

* [AppliedSearchFilters](Client | Components | AppliedSearchFilters.md) <br />— _A list of applied search filters._
* [AppliedSearchFiltersItem](Client | Components | AppliedSearchFiltersItem.md) <br />— _One applied search filter item._
* [AppNav](Client | Components | AppNav.md) <br />— _The global app navigation bar._
* [AppSidebar](Client | Components | AppSidebar.md) <br />— _The global app sidebar._
* [BatchSearchForm](Client | Components | BatchSearchForm.md) <br />— _A form to create a batch search._
* [BatchSearchResultsFilters](Client | Components | BatchSearchResultsFilters.md) <br />— _Form to filter a bash search results by query_
* [ContentTypeBadge](Client | Components | ContentTypeBadge.md) <br />— _A small badge to display content type nicely._
* [DocumentNotes](Client | Components | Document | DocumentNotes.md) <br />— _A list of notes related to a document&#x27;s path and provided by the backend_
* [DocumentTabDetails](Client | Components | Document | DocumentTabDetails.md) <br />— _A panel displaying details and metadata about an indexed document._
* [DocumentTabExtractedText](Client | Components | Document | DocumentTabExtractedText.md) <br />— _A panel displaying the extract text of a document._
* [DocumentTabNamedEntities](Client | Components | Document | DocumentTabNamedEntities.md) <br />— _A panel to navigate through the named entities of a document_
* [DocumentTabPreview](Client | Components | Document | DocumentTabPreview.md) <br />— _A panel displaying a preview for a document._
* [DocumentTabTranslations](Client | Components | Document | DocumentTabTranslations.md) <br />— _A panel listing a document&#x27;s translations_
* [ImageViewer](Client | Components | Document | Viewers | ImageViewer.md) <br />— _Display a preview image of the document._
* [JsonViewer](Client | Components | Document | Viewers | JsonViewer.md) <br />— _Display an interactive preview of JSON for a document._
* [LegacySpreadsheetViewer](Client | Components | Document | Viewers | LegacySpreadsheetViewer.md) <br />— _Display a legacy preview of spreadsheet for a document, using the XLXS library._
* [PaginatedViewer](Client | Components | Document | Viewers | PaginatedViewer.md) <br />— _Display a paginated preview of a document using the preview server._
* [PdfViewer](Client | Components | Document | Viewers | PdfViewer.md) <br />— _Display a PDF preview of a document._
* [SpreadsheetViewer](Client | Components | Document | Viewers | SpreadsheetViewer.md) <br />— _Display a spreadsheet preview of a document_
* [TiffViewer](Client | Components | Document | Viewers | TiffViewer.md) <br />— _Display a Tiff preview of a document_
* [DocumentActions](Client | Components | DocumentActions.md) <br />— _A list actions to apply to a document_
* [DocumentAttachments](Client | Components | DocumentAttachments.md) <br />— _A list of attachments for a document (usualy, it&#x27;s child documents)_
* [DocumentContent](Client | Components | DocumentContent.md) <br />— _Display a document&#x27;s extract text after applying a series of transformation with a pipeline._
* [DocumentGlobalSearchTermsTags](Client | Components | DocumentGlobalSearchTermsTags.md) <br />— _A list of search terms tags._
* [DocumentLocalSearchInput](Client | Components | DocumentLocalSearchInput.md) <br />— _A form to search for terms inside the current document._
* [DocumentSlicedName](Client | Components | DocumentSlicedName.md) <br />— _Display a document name in a sliced maner (to include parents)._
* [DocumentTagsForm](Client | Components | DocumentTagsForm.md) <br />— _A small form to add tags to a one or several documents._
* [DocumentThread](Client | Components | DocumentThread.md) <br />— _Display a document&#x27;s thread (for emails)_
* [DocumentThumbnail](Client | Components | DocumentThumbnail.md) <br />— _The document&#x27;s thumbnail (using the preview) server_
* [DocumentTranslatedContent](Client | Components | DocumentTranslatedContent.md) <br />— _Displayed document text content and it&#x27;s translated alternatives._
* [DocumentTypeCard](Client | Components | DocumentTypeCard.md) <br />— _A small card to display information about the content-type of a document._
* [EmailString](Client | Components | EmailString.md) <br />— _Rich email display with shortcuts to the global search._
* [ExtractingForm](Client | Components | ExtractingForm.md) <br />— _A form to start indexing documents in the data directory._
* [FiltersPanel](Client | Components | FiltersPanel.md) <br />— _A panel displaying all registered filters._
* [FindNamedEntitiesForm](Client | Components | FindNamedEntitiesForm.md) <br />— _A form to start indexing named entities in indexed documents._
* [Hook](Client | Components | Hook.md) <br />— _Create a Hook slot. Hooks are registred on-the-fly by plugins to insert arbitrary components._
* [LocalesMenu](Client | Components | LocalesMenu.md) <br />— _A button toggling a menu to select active locale._
* [MountedDataLocation](Client | Components | MountedDataLocation.md) <br />— _Disk path to the data directory mounted by Datashare._
* [NamedEntityInContext](Client | Components | NamedEntityInContext.md) <br />— _Display a named entity in context._
* [PageIcon](Client | Components | PageIcon.md) <br />— _A squared icon to display on every page title_
* [Pagination](Client | Components | Pagination.md) <br />— _Pagination links (previous, next, first and last) for the global search._
* [ProjectCards](Client | Components | ProjectCards.md) <br />— _List all the projects with cards linking to the search._
* [ProjectSelector](Client | Components | ProjectSelector.md) <br />— _A single-project selector input._
* [ResetFiltersButton](Client | Components | ResetFiltersButton.md) <br />— _Button to reset all search filters._
* [RouteDocsLinks](Client | Components | RouteDocsLinks.md) <br />— _Create a list of links to the user-guides._
* [RouterLinkPopup](Client | Components | RouterLinkPopup.md) <br />— _A router-link that opens link in a popup._
* [ScrollTracker](Client | Components | ScrollTracker.md) <br />— _An contextual link to the &quot;right&quot; scroll position._
* [SearchBar](Client | Components | SearchBar.md) <br />— _The general search form._
* [SearchDocumentNavbar](Client | Components | SearchDocumentNavbar.md) <br />— _Document navbar in the context of a search._
* [SearchLayoutSelector](Client | Components | SearchLayoutSelector.md) <br />— _Change the search results layout (grid, list or table)._
* [SearchResults](Client | Components | SearchResults.md) <br />— _Display the search results (from the store) in the selected layout._
* [SearchResultsGrid](Client | Components | SearchResultsGrid.md) <br />— _Display search results as grid._
* [SearchResultsHeader](Client | Components | SearchResultsHeader.md) <br />— _Search results header displaying sorting and page length options._
* [SearchResultsList](Client | Components | SearchResultsList.md) <br />— _Display search results as list._
* [SearchResultsLink](Client | Components | SearchResultsListLink.md) <br />— _A result link for the search results list._
* [SearchResultsTable](Client | Components | SearchResultsTable.md) <br />— _Display search results as table._
* [ShortkeysModal](Client | Components | ShortkeysModal.md) <br />— _A button to display global shortcuts in a modal._
* [TreeBreadcrumb](Client | Components | TreeBreadcrumb.md) <br />— _A clickable path breadcrumb._
* [TreeView](Client | Components | TreeView.md) <br />— _A view listing directories from a specific path._
* [VersionNumber](Client | Components | VersionNumber.md) <br />— _Display Datashare&#x27;s version number._
