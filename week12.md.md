### +=
```html
<script>
var element = document.getElementById("div1");
element.innerHTML += '<p>hello</p>';
</script>
```
hello 補在 div1 後面

### = +
```html
<script>
var element = document.getElementById("div1");
element.innerHTML = '<p>This is new again!</p>' + element.innerHTML
</script>
```
This is new again! 補在 div1 前面