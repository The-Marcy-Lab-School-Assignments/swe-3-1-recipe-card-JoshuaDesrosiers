# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
head is like for set up and information and most of the stuff we put there doesn't show up as content but as information and settings in the background. The body is where the actual content we want to show our users gets put.

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**

Don't really do this when I code, but it definitely makes it more readable by you, but also your browser, nav sections get loaded first and when sites get read or indexed it's easier for search engines to understand the content of your site, and know when to show up for certain queries.


## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
li{
  background-color:yellow;
}
.vegetable{
  color:green;
}
#favorite{
  font-weight:600;
}

```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

Content is whats actually in the tag, padding is like space around the content box, border hugs our padding section, and margin is external space.

Border can be for styling and focus.

Padding can be for creating a breathable non-cluttered UX.

^ Margin can be for the same, however it does this more through division rather than element bloating.


## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

This ensures our containers use border-box for sizing this is important as it prevents weird overlap and overflow of our elements and keeps things blocked off and sized properly in a way via our border.


## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

They arent flexbox but I guess they are cool

block: default vertical main axis stacks elements sizing controls are available.

inline: only take up space you need to take up, items organize horizontally and trailing no control over sizing.

inline block: same as above but with more sizing flexibility, still not flexbox though.