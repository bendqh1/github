## Bash

```sh
cd /tmp
git clone https://github.com/bendqh1/thai
cd DESIRED_DIRECTORY
find . -type f | wc -l
```

`wc` here is the shell built-in "word count", a program used to count lines, words, or characters. We count lines by words (filenames) in the list.

## JavaScript

GitHub’s file tree is **virtualized** in the DOM (by React) so the file names aren't part of the DOM at all.

But, we can run a GitHub-API-call from JavaScript with the following pattern:

```js
fetch('https://api.github.com/repos/bendqh1/thai/contents/homophony')
  .then(res => res.json())
  .then(files => files.filter(f => f.name.endsWith('.md')).length)
```

If the number doesn't appear directly, we would have to click on a the triangle (toggling arrow) to show the number.
