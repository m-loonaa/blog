# Holy Grail

```
fit-content = min(max-content, max(min-content, stretch))
```

`min-content`: The keyword shrinks(收缩) the element to the smallest possible size without causing avoidable(可避免的) overflow of its content. For text content, this keyword causes the content to wrap at every opportunity(时机) (such as spaces between words), and the element will be only as wide(宽的) as the longest word.

`stretch`: Sets the width of the element's margin box to the width of its containing block. It attempts(试图) to make the margin box fill the available space in the containing block, so in a way behaving similar to 100% but applying the resulting size to the margin box rather than the box determined by box-sizing.

Assume(假设) `min-content = 90px` (the width of the word "wonderful") and `max-content = 200px` (the width of the whole line):

| Available space (stretch) | Calculation                            | Result    | Behavior                                                                 |
| ------------------------- | -------------------------------------- | --------- | ------------------------------------------------------------------------ |
| 300px                     | min(200, max(90, 300)) = min(200, 300) | **200px** | Shrinks to wrap the content without line breaks; does not fill all 300px |
| 150px                     | min(200, max(90, 150)) = min(200, 150) | **150px** | Fills the available space; the text wraps                                |
| 60px                      | min(200, max(90, 60)) = min(200, 90)   | **90px**  | Stays at its minimum width and overflows the container                   |

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Holy Grail</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
  </head>
  <body class="min-w-fit min-h-screen flex flex-col">
    <header class="h-15">Header</header>
    <div class="flex flex-1">
      <nav class="w-25 shrink-0">Navigation</nav>
      <main class="flex-1">Main</main>
      <aside class="w-25 shrink-0">Sidebar</aside>
    </div>
    <footer class="h-25">Footer</footer>
  </body>
</html>
```
