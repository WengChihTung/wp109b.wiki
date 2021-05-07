Pseudo already defined.

## Pseudo-class
A pseudo-class is used to define a special state of an element.
```css
syntax:
selector:pseudo-class {
  property: value;
}

example:
a:link {
  color: #FF0000;
}

a:visited {
  color: #00FF00;
}

a:hover {
  color: #FF00FF;
}

a:active {
  color: #0000FF;
}
```
## Pseudo-elements
A CSS pseudo-element is used to style specified parts of an element.
```css
syntax:
selector::pseudo-element {
  property: value;
}

example:
p::first-line {
  color: #ff0000;
  font-variant: small-caps;
}
```