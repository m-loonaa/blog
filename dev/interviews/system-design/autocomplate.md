# Autocomplete

## Architecture

![autocomplete-component-architecture](/images/autocomplete-component-architecture.png)

- Input field UI

  Handles user input and passes the user input to the controller.

- Results UI (Popup)

  Receives results from the controller and presents them to the user.

  Handles user selection and informs the controller which input was selected.

- Cache

  Stores the results for previous queries so that the controller can check the cache before sending a request to the server.

- Controller

  The "brain(脑)" of the whole component, similar to the Controller in the Model View Controller (MVC) pattern. All the components in the system interact(交互) with this component.

  Passes user input and results between components.

  Fetches results from the server if the cache is empty for a particular(特定的) query.

## Data model

- Controller

  Props/options exposed(暴露) via the component API

  Current search string

  Request status and latest generation by normalized(规范化的) query key

- Cache

  Initial results

  Cached results

  Refer to(参考) the section below for cache data model design

At a glance, the controller owns transient(瞬时的) UI state (current input, active result ID, open/closed flag) while the cache owns persistent(持久化的) query history, keyed by the normalized query string and referencing(引用) result entities.

![controller-and-cache-internal-state](/images/controller-and-cache-internal-state.png)

## Interface definition (API)

- Number of results

- Request adapter: A function that receives the query, result limit, optional continuation cursor, and `AbortSignal`, then returns typed(类型化的) results with stable(稳定的) IDs. This keeps URL construction, authentication, and response parsing outside the component.

- Event listeners: `input`, `focus`, `blur`, `change` and `select`.

- Customized rendering: Theming options object, Classnames, Render function(recommend).

Advanced API:

- Minimum query length: There will likely(大概) be too many irrelevant(不相关的) results if the user query is too short, as it is not specific(明确的) enough.

- Debounce duration(持续时间)

- API timeout duration

- Cache-related

## Network

### Handling concurrent(并发) requests/race conditions

![race-conditions](/images/race-conditions.png)

Separate cache writes from rendering

Per-query(每一个 query) generations(代) **protect** the cache **from** older same-query responses, while the current input decides which cached query is visible. This still lets a response for a historical prefix warm(预热) its own cache entry.

### Failed requests and retries

## Cache

### Prefix lookup with a [trie](https://en.wikipedia.org/wiki/Trie)

A trie(前缀树) indexes a collection of strings by sharing their prefixes. To find suggestions for fac, follow the edges(边) for f, a, and c, then collect words below that node, such as face and facebook. Reaching the prefix node takes time proportional(成比例的) to the prefix length; collecting and ranking suggestions requires additional work.

![trie](/images/trie.png)

### Cache structure

- Hash map with search query as key and results as value.

- Normalized map of results.

  ```js
  // Store results by ID to easily retrieve the data for a specific ID.
  const results = {
    1: { id: 1, type: "organization", text: "Facebook" },
    2: {
      id: 2,
      type: "organization",
      text: "FasTrak",
      subtitle: "Government office, San Francisco, CA",
    },
    3: { id: 3, type: "text", text: "face" },
    4: { id: 4, type: "text", text: "facebook messenger" },
    5: { id: 5, type: "text", text: "facebook stock" },
  }

  const cache = {
    fa: [1, 2, 3],
    fac: [1, 3, 4],
    face: [1, 3, 5],
    // ...
  }
  ```

Pick the cache shape based on how long the page lives

The query-to-results hash map is the simplest default and is fine for short-lived surfaces like a Google results page that resets on navigation. Reach for a normalized store keyed by entity ID only for long-lived single-page apps where repeated queries would otherwise(否则) duplicate the same entities across many cache entries and pressure(施压) memory.

## User experience

- Autofocus

- Handle different states: Loading, Error, No network

- Handle long strings

- Mobile-friendliness

- Keyboard interaction

  Add a global shortcut key to let the user easily focus on the autocomplete input.

- Typos(打字错误) in search

  Fuzzy search(模糊搜索): [Fuse.js](https://www.fusejs.io/)

---

![keystroke-to-render-pipeline](/images/keystroke-to-render-pipeline.png)
