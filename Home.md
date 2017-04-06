Welcome to the 2017-03-angular-workshop-mannheim wiki!


* [missing.d.ts](missing.d.ts)
* [seamless-immutable.d.ts](seamless-immutable.d.ts)

# CSS 1x1

## Class1 sei beliebig tief unter Class2
```css
.class2 .class1 {
  border-color: green;
}
```

```html
<div class="class2">
  <div>
    <div class="class1">
    </div>
  </div>
</div>
```

# Class1 sei ein direktes Kind von Class2

```css
.class2 > .class1 {
  border-color: green;
}
```

```html
<div class="class2">
  <div class="class1">
  </div>
</div>
```

# Jedes Element dass Class1 sowie auch Class2 ist

```
.class2.class1 {
  border-color: green;
}
````

```html
<div class="class2 class1">
</div>
```
