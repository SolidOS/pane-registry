# Panes

SolidOS is built from panes. Most panes specialize in a particular type of data, such as contacts or issues. Other panes display human-readable documents, such as HTML and PDF files.

Anyone can create a pane for use in SolidOS. Currently, panes are registered in the [`solid-panes`](https://github.com/SolidOS/solid-panes) repository, primarily through its [`registerPanes.js`](https://github.com/SolidOS/solid-panes/blob/main/src/registerPanes.js) module. In the future, we hope to support loading panes dynamically.

This document explains what you need to create a pane, describes the available options, and provides examples of how those options are used. It also explains the runtime context provided to panes and how panes use it.

## Registration
The pane registry provides the registration functionality used by `solid-panes`. It maintains the registered panes in their registration order. This order is important because the first relevant pane is used as the primary pane.

A pane can also have a `requireQueryButton?: boolean` property. This is a legacy compatibility flag from the earlier Tabulator query-by-example interface. When it is `true`, the outline manager shows an existing element with the ID `queryButton` while the pane is active. The current SolidOS workspace does not provide the button markup or query implementation, and no current built-in pane requests it.

### PaneRegistry 

**`list`** The list of registered panes.

**`paneForIcon`** (not used)

**`paneForPredicate`** (not used)

**`register`** The function used to register a pane, which puts it in the pane registry list.

**`byName`** Looks up a registered pane by its exact `name` and returns the first matching `PaneDefinition`. It is used when application code needs to select or configure a specific pane, for example when opening a pane by name, selecting a fallback pane, or passing a pane to another pane's creation flow.


## Pane Contract
### The Definition

**`name: string (required)`** The name of the pane that is registered.

**`icon: string (required)`**  The pane's icon. It is used by the controls for creating new panes, which is determined by the pane implementing `mintNew`. It can also be shown in the file explorer header and in the pane selection menu. 

Pane icons are an image URL. SolidOS passes this value to the create pane menu and the file explorer header. The pane registry itself stores the string without validating its extension, and older panes still use PNG and other image formats, but new pane icons should be provided as an SVG for consistent scaling and rendering.

Lucide icons are used throughout the newer web components. They can be used as pane icons, however they need to be converted to an SVG asset before doing so.

**`label: (subject: NamedNode, context: DataBrowserContext) => string | null (required)`** The `label` function is the pane's relevance test. SolidOS calls it for each candidate resource. If it returns a string, the pane is considered relevant and the string is used as the pane's label. If it returns `null`, the pane is not offered for that resource.

The implementation can inspect the resource, the RDF store, and the current `DataBrowserContext` to make that decision.

See the [label examples](#label-examples) below:

- [Type-based relevance in Contacts with `mintClass`](#type-based-relevance-in-contacts-with-mintclass)
- [Content-based relevance with Human Readable](#content-based-relevance-with-human-readable)
- [Data-based relevance with the Data Content pane](#data-based-relevance-with-the-data-content-pane)


**`render: (subject: NamedNode, context: DataBrowserContext, options?: unknown) => HTMLElement (required)`** Render is as indicated by its name the function used to render the pane. 

See [Runtime Context](#runtime-context) for more information about the context available to a pane.


The options parameter is used when SolidOS renders a pane through the outline manager, the host may include:

- **`solo?: boolean`** — whether the pane is being shown as the sole view.
- **`folderView?: 'explorer' | 'storage' | 'container'`** — the folder shell presentation selected by navigation.
- **`pane?: PaneDefinition`** — the pane selected for the render.
- **`headerOnlyInViewerPod?: boolean`** — whether the surrounding host is showing a viewer-Pod header only.

These values are navigation state supplied by the host and may be absent. Many panes call `render(subject, context)` with no options argument.


**`mintNew?: (context: DataBrowserContext, options: NewPaneOptions) => Promise<NewPaneOptions & { newInstance: NamedNode }>`** A pane can define `mintNew` when it supports creating new instances of the resource type that it manages. Panes that provide this function are included in the create new controls, such as the Add button in the file explorer storage header.

The function receives the shared `DataBrowserContext` and a [`NewPaneOptions`](#options) object. The options provide information such as the destination folder, the proposed base URI, the DOM elements used by the creation UI, the current user, and the pane being used. The function is responsible for creating the resource and writing any required RDF documents, indexes, and access-control information.

It returns a promise. On success, the promise must resolve with a `newInstance` named node identifying the resource that was created. The promise should reject if creation fails so that the caller can report the error rather than treating the operation as successful.

For example, the Contacts pane uses `mintNew` to create an address book at an `index.ttl#this` subject and to initialize its related `people.ttl` and `groups.ttl` documents.

**`global?: boolean`** A global pane is an application level view rather than a pane that represents the resource currently being browsed. Global panes are excluded from the normal relevant pane search, so they do not appear simply because their `label` function matches a resource. They can still be opened explicitly by the application or navigation code.

Global panes render their own application view and do not depend on the page URL being dereferenced. 

The Home pane and Trusted Applications pane are current examples of global panes.

**`mintClass?: NamedNode`** This is the RDF class of the resource that the pane creates. It is not required, a pane can still be relevant to existing resources without supporting creation, or without having one RDF class that describes all of the resources it can display. When a pane also provides `mintNew`, SolidOS uses `mintClass` to label the creation control and to associate the created resource
with the pane that created it.

For an indexed container, the resource represented by `index.ttl#this` can declare `ui:mintClass`. SolidOS checks both the current
subject and its document for that declaration. If its value matches the `mintClass` of one of the relevant registered panes, that pane is preferred over a pane that only requests focus or appears first in registration order. This lets the index resource identify the application pane that should open when the container is selected. The explorer treats `index.ttl#this` as the application subject and suppresses the ordinary resource header for it.


**`audience?: NamedNode[]`** SolidOS currently supports three audience categories. Audience preferences are stored in the user's preferences file. The default audience is everyone, so a pane intended for all users does not need to define an `audience` property.

The other two categories are `PowerUser` and `Developer`. Users can select and change their audience from the preferences menu item on the account menu. 

If a pane is only for a `PowerUser` and/or a `Developer` they are added here.

**`shouldGetFocus?: (subject: NamedNode) => boolean`** An optional preference used to select the default pane when more than one relevant pane can display a subject. SolidOS calls it only after checking for a matching `ui:mintClass`. If no matching mint class is declared, the first relevant pane whose `shouldGetFocus` returns `true` is selected. If no pane requests focus, SolidOS falls back to the first relevant pane in pane-registry order.

This function does not make a pane relevant by itself. The pane's `label` function must still return a label for the subject, and `shouldGetFocus` should be reserved for choosing between panes that can already handle the resource.

**`requireQueryButton?: boolean (legacy)`** This is a legacy compatibility flag from the earlier Tabulator Query By Example interface. When it is `true`, the outline manager shows an existing element with the ID `queryButton` while the pane is active. The current SolidOS workspace does not provide the button markup or query implementation, and no current pane requests it. 


### Options
The following options are passed to `mintNew`. They belong only to the resource creation flow. A pane may return the options object with additional creation results, but it
must return `newInstance` when creation succeeds.

**`appPathSegment?: string`** A legacy path segment used by some creation flows when constructing a namespace for new application instances. It is normally derived by the creation UI from the pane's noun (its user friendly name). Most panes should not need to read it directly. 

Panes that construct their own instance URI should use it consistently with `newBase`.

**`div: HTMLElement`** The DOM element owned by the current creation UI, not Mashlib's top-level `MainContent` element. In the current **Dashboard** view (the pane registered as `home`), the Home pane creates its root element and then creates a child `creationDiv`. That child is passed to `newThingUI` and eventually to `mintNew`. 

In the current Dashboard view, `newThingUI` uses this element for the Dashboard's create-new area. Its older Add New control and pane-icon list are the legacy creation UI: they display workspace or name-selection UI, report
errors, and show a success link when a resource is created without a destination folder. This is not the `+`/Add control currently rendered by the FolderPane storage header. That current `storage` header owns its own menu and icons.

When a user selects an item from the FolderPane Add menu, FolderPane creates a status/output container and passes it as `div` to `mintNew` for compatibility with the pane contract. FolderPane handles the standard progress, success, and error status around that container. A pane can write additional creation feedback there if needed, but current panes generally manage pane specific UI elsewhere.

**`dom: HTMLDocument`** Older panes and creation flows use this document directly with imperative DOM APIs such as `createElement` and `appendChild`. Newer SolidOS work is moving towards Lit and Web Components, which usually create elements through the
component's `ownerDocument` or use `context.dom` while rendering instead of reading `newPaneOptions.dom`. This field is mainly retained for the pane creation contract and compatibility with older or custom panes.


**`folder: NamedNode`** The destination container selected for the new resource. When present, the pane should create the resource under this container and the generic creation flow records the resulting resource (or package base) as an `ldp:contains` member and refreshes the containing view.

In the current Dashboard/Home creation flow, this value is absent when the user has not started from a particular folder. The UI then asks the user to choose a workspace or destination before calling `mintNew`. In contrast, the
FolderPane Add menu always starts with a selected container, so its `mintPaneInstance` helper passes that container as `folder`.

**`iconEle: HTMLImageElement`** The image element for the selected pane icon in the older Dashboard creation flow. The generic UI creates the image from `pane.icon`, keeps it in its icon list, and changes its styling when the user selects a pane before calling `mintNew`. It passes the same element through `iconEle`, but current pane implementations do not read or modify this field.

FolderPane supplies a newly created, otherwise unused image element only to satisfy the shared `NewPaneOptions` shape. Its current Add menu renders pane icons independently.

**`me?: NamedNode`** The WebID of the current user, when a signed-in user is available. Panes use it when creating provenance or author triples, such as `dc:author` or `foaf:maker`. It may be absent for unauthenticated creation flows.

**`newBase: string`** The proposed base URI for the new resource or application.

A pane uses `newBase` to derive the documents and subjects it creates. For an application, `newBase` is commonly the new directory URI, while the returned `newInstance` identifies the RDF subject that the pane should open.

**`newInstance?: NamedNode`** An optional existing or previously selected resource subject. A pane may reuse it when the creation flow is initializing an existing instance. Otherwise, it sets this field to the subject it creates. On successful completion, `mintNew` must resolve with an options object containing a `newInstance`.

**`noIndexHTML: boolean`** Controls whether the pane creates an `index.html` file in a new application directory. 

The current example of it's use is schedule pane. Schedule normally copies its `index.html` template into the new directory so that opening the new directory directly can load the standalone Schedule application shell. When `noIndexHTML` is `true`, it skips that copy and creates only the RDF documents it needs, such as `details.ttl` and `results.ttl`. This is appropriate when the resource will always be opened inside SolidOS, because the pane host already provides the application view.

The generic create UI currently passes `true` when adding a new scheduler from the storage header, while Schedule's own workspace flow defaults to `false` for compatibility with direct application URLs. A pane should honor this flag only if its resource layout supports both an HTML entry point and an RDF-only form.

**`noun: string`** The human-readable name used by the creation UI in prompts, status messages, and links, such as “address book” or “scheduler”. It is derived from `mintClass` when available, otherwise from the pane name.

**`pane: PaneDefinition`** The pane definition performing the creation. This gives `mintNew` access to the pane's registered metadata, including its name, icon, and `mintClass`.

**`refreshTarget?: HTMLTableElement`** An optional legacy table element representing the containing resource list. After a successful creation, the generic creation flow calls its `refresh()` method when available so the new resource appears without rebuilding the whole view. Newer pane UIs may not provide this field.


## Runtime Context

### DataBrowser Context

`DataBrowserContext` is created by the SolidOS host and shared with pane operations. It provides the document in
which the view is rendered (`dom`), access to the outliner (`getOutliner`), the current session services and data (`session`), and optional rendering information such as layout, theme, input mode, and viewport (`environment`).

**`dom: HTMLDocument`** Pane renderers commonly use `dom` to create the pane's root element and to attach the rendered view to it. Older SolidOS panes build most of their content using DOM manipulation. Newer panes often keep a small imperative wrapper but render the substantial UI with Lit and Web Components. The codebase is therefore in a transition between both approaches.

 
**`getOutliner: (dom: HTMLDocument) => unknown`** This returns the `OutlineManager` for a browser DOM `HTMLDocument`. The `dom` argument is the context in which the resource is displayed.

Solid Panes creates one `OutlineManager` per browser document and stores it on that document so panes and host navigation code can share the same outline state. The manager is the older SolidOS integration point for rendering property tables and navigating to a resource with `GotoSubject()`.

This callback is still part of the context contract, but it is not used by every current pane.


#### Session
The session is the shared runtime services available to a pane while it is rendering or creating a resource. It is the set of registries, RDF data, and SolidOS logic that the host has accumulated for the current application instance.

**`paneRegistry: PaneRegistry`** The registry of available pane definitions. It contains the registered panes and lookup helpers such as `list` and `byName()`. Panes use it when they need to discover another pane or render a pane-specific section. For example, `folder-pane` uses the registry to build the menu of panes relevant to a selected resource.

It is shared so that relevance checks, preferred-pane selection, creation, and direct lookups all refer to the same set of registered definitions.

**`store: LiveStore`** The shared `rdflib` `LiveStore` (also called the knowledge base or RDF store). It holds the RDF statements currently loaded by the application and provides operations for creating RDF terms, finding statements and types, loading resources, and sending updates through its fetcher and updater.


**`logic: SolidLogic`** The shared `SolidLogic` service object created by `solid-logic`. It provides higher-level services built around the shared store, including authentication, resource and container checks, ACL handling, profiles, type indexes, inboxes, chat, and directory operations.

Panes should use these services for Solid-specific behavior instead of reimplementing it locally. 

The singleton keeps those services and their store consistent across the host and its panes.
 

### Render Environment

`DataBrowserContext.environment` was introduced to give the host one shared, normalized description of the display conditions instead of requiring every pane to independently infer them from global browser state.

The host passes the environment to the outliner and panes through `getOutliner` and `initMainPage`. This lets the host coordinate responsive layout, theme, and input-mode decisions, while panes expose those values to their components and styles. It also gives the host a way to detect render-relevant changes and refresh the active view when the environment
changes. The field is optional so older or standalone hosts can continue to work, a pane should provide sensible defaults when it is absent.

**`layout: LayoutMode`** The layout selected by the host: `desktop` or `mobile`. Panes can use it to choose responsive layouts, it is used as a `data-layout` attribute for CSS. 

**`layoutPreference: LayoutPreference`** The user's or host's preference: `desktop`, `mobile`, or `auto`. This records the preference that led to the selected `layout`. The current pane implementations do not use this field to make layout decisions. It will be added to preferences at a later time.

**`inputMode: InputMode`** The expected input method: `pointer` or `touch`. Panes can use it to adjust interaction affordances, such as touch-friendly controls. It is also exposed as a `data-input-mode` attribute by panes that support environment-aware
styling.

**`theme: ThemeMode`** The active visual theme: `light` or `dark`. Panes can use it to select theme-specific behavior or expose it as a `data-theme` attribute for CSS. Dark theme is not implemented yet. In the new design a user will be able to select this from their preferences.


**`viewport: { width: number; height: number }`** The host's viewport dimensions in CSS pixels. The current refresh logic uses the viewport width as part of its environment-change signature so a resize can trigger an update. Layout selection itself is currently based primarily
on the explicit `layout` value, or on the browser viewport when that value is not supplied; panes should not assume that `viewport` alone determines the layout.


## Label Examples

### Type-based relevance in Contacts with `mintClass`

The Contacts pane supports address books and organizations. It checks the
resource's RDF types and returns a different label for each supported type:

```ts
label (subject, context) {
  const types = context.session.store.findTypeURIs(subject)
  if (types[ns.vcard('Organization').uri]) return 'Contact'
  if (types[ns.vcard('AddressBook').uri]) return 'Address book'
  return null
},

mintClass: ns.vcard('AddressBook'),
mintNew: mintNewAddressBook
```

Here, `label` determines whether the Contacts pane can handle the resource.
The `mintClass` identifies the type of resource that the pane creates, while
`mintNew` provides the creation behavior. In this case, the Contacts pane
creates an addressbook resource at an `index.ttl#this` subject. When a
resource declares the corresponding `ui:mintClass`, SolidOS can prefer the
Contacts pane among the relevant panes.

### Content-based relevance with Human Readable

The Human Readable pane checks the resource's type, file extension, and
content type. It returns a label for HTML, Markdown, JSON, PDF, and other
supported content, and returns `null` for unsupported content:

```ts
label: function (subject, context) {
  if (isMarkdownFile(subject.uri)) return 'View'

  const contentType = getContentType(subject, context)
  if (isSupportedHumanReadableType(contentType)) {
    return 'View'
  }

  return null
}
```

This is an example of a pane whose relevance is based on the resource
format rather than its RDF class.

### Data-based relevance with the Data Content pane

The Data Content pane is relevant when the resource has RDF statements to
display, except for protocol events that are handled elsewhere:

```ts
label: function (subject, context) {
  if (isProtocolEvent(subject, context)) return null

  const statementCount = context.session.store.statementsMatching(
    undefined,
    undefined,
    undefined,
    subject
  ).length

  return statementCount > 0 ? `Data (${statementCount})` : null
}
```

This pattern makes the pane available only when there is data for it to
render.