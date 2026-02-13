# Day 02 Challenge: Text Object Mastery

## Challenge 1: Quote Surgery
Change ONLY the content inside quotes (not the quotes themselves):

```javascript
const message = "REPLACE ME";
const other = "DO NOT TOUCH";
```

**Goal:** 3 keystrokes (ci" + new text doesn't count)

## Challenge 2: Function Gut
Delete the entire function body, leaving empty braces:

```javascript
function complex() {
  const data = fetchData();
  const processed = transform(data);
  return processed.map(x => x * 2);
}
```

**Result should be:**
```javascript
function complex() {
}
```

**Goal:** 3 keystrokes

## Challenge 3: Argument Swap
You have: `func(first, second)`
Make it: `func(second, first)`

```javascript
calculate(oldValue, newValue)
```

**Goal:** < 15 keystrokes
**Hint:** Registers help

## Challenge 4: HTML Content
Change the text inside the div without touching the tags:

```html
<div class="container">
  DELETE ALL OF THIS CONTENT
  INCLUDING MULTIPLE LINES
  BUT KEEP THE DIV TAGS
</div>
```

**Goal:** 3 keystrokes

## Challenge 5: Nested Brackets
Delete only the innermost content:

```
outer(middle[INNER]end)
```

Result: `outer(middle[]end)`

**Goal:** 3 keystrokes

## Track Your Progress

| Challenge | Your Keystrokes | Goal  |
|-----------|-----------------|-------|
| 1         |                 | 3     |
| 2         |                 | 3     |
| 3         |                 | < 15  |
| 4         |                 | 3     |
| 5         |                 | 3     |
