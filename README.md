# Tally Pad

A counter that lets you save multiple counts and see their total and average. It is built with HTML, CSS, and JavaScript.

I built this project independently to practice managing data and updating a page with plain JavaScript.

## Features

- **Count up or down:** the count can go below zero
- **Save counts:** each saved count is added to a numbered list, and the counter returns to zero
- **Remove counts:** any saved count can be deleted from the list
- **See a summary:** the total and average update after every change
- **Start over:** one button clears the current count and all saved counts

A count of zero is not saved, which prevents empty entries. Saved counts are cleared when the page is refreshed.

## Built with

- HTML5
- CSS3 (Flexbox, custom properties, transitions, and a keyframe animation)
- JavaScript (no framework)
- [Doppio One](https://fonts.google.com/specimen/Doppio+One) and [Open Sans](https://fonts.google.com/specimen/Open+Sans), loaded from Google Fonts

## Project structure

```
tally-pad/
├── index.html     # Page content and structure
├── README.md      # Project documentation
├── script.js      # Counter, saved list, and summary logic
└── styles.css     # All styles for the page
```

## Getting started

1. Clone or download this repository.
2. Open `index.html` in a web browser.

## How it works

### Data first, page second

Two variables hold all of the app's data:

```js
let count = 0;
let savedItems = [];
```

Every action changes this data first, then updates the page to match. For example, saving a count adds it to `savedItems`, and then `renderList()`, `updateTotal()`, and `updateAverage()` redraw the results. Nothing is ever calculated from the text on the page, so the list, total, and average always agree.

`renderList()` rebuilds the whole list each time instead of editing single rows. This is simple and keeps the numbering correct when an item is removed from the middle.

### One listener for every remove button

Remove buttons are created and deleted as the list changes. Instead of adding a click listener to each one, the app has a single listener on the list itself. When something inside the list is clicked, `closest()` checks whether it was a remove button and finds its row. This technique is called event delegation, and it works for buttons that did not exist when the page loaded.

### Styling

- **Colors:** Every main color is a CSS custom property with a descriptive name, such as `--cream-paper` and `--calculator-body`, so the theme can be changed in one place.
- **Naming:** Classes follow a BEM-inspired pattern, such as `counter__btn--increment`.

## What I practiced

- Keeping data separate from what is shown on the page
- Creating and removing elements with JavaScript
- Using event delegation for elements that change
- Handling special cases, such as an empty list
- Organizing a color theme with CSS custom properties

## Possible improvements

- Save counts in `localStorage` so they remain after a refresh
- Announce count changes to screen readers
- Allow saved counts to be labeled
- Ask for confirmation before clearing everything
