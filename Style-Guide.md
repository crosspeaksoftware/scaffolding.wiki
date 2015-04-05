### Helpful Resources

* https://css-tricks.com/sass-style-guide/
* http://sass-lang.com/styleguide

### Guidelines

* **Maintain consistent formatting throughout**
— Keep scss files clean and easy to maintain.

* **Minimize use of shorthand**
— This makes it easier to override styles especially from a responsive standpoint.

```css
h1 {
    margin-top: 1em;
    margin-bottom: 1em;
}
```
instead of
```css
h1 {
    margin: 1em 0;
}
```