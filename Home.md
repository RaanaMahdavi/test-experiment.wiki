You mean the content should be **wider like the last picture**, not a narrow centered card.

Change only the scaling CSS.

Find this:

```css
.block-container {
    width: min(92vw, 1180px);
    max-width: 1180px;
    padding-top: clamp(2rem, 4vw, 4rem);
    padding-bottom: 4rem;
}
```

Change it to this:

```css
.block-container {
    width: calc(100vw - 300px);
    max-width: none;
    padding-top: clamp(2rem, 3vw, 3.5rem);
    padding-left: clamp(2rem, 4vw, 5rem);
    padding-right: clamp(2rem, 4vw, 5rem);
    padding-bottom: 4rem;
}
```

Then add this right after it:

```css
@media (max-width: 900px) {
    .block-container {
        width: 94vw;
        padding-left: 1rem;
        padding-right: 1rem;
    }
}
```

Why:

- `width: min(92vw, 1180px)` limits the content too much.
- `width: calc(100vw - 300px)` lets it use almost all available space after the sidebar.
- `max-width: none` removes the narrow cap.
- The media query keeps it safe on smaller screens.