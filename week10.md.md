### class

```js
class Circle {
  constructor(r) {
    this.r = r
  }
}
```

物件內 this = 這物件

cnstructor 為建構函數


### for迴圈

```js
for (var i=0; i<x.a.length; i++) {
          r[i] = x.a[i]+y.a[i]
      }
```
1. i 從 0 開始迭代

2. 當 i 符合 i < x.a.length 才迭代

3. 迭代完成後 i +1

即：當 i = x.a.length 時，停止迭代


### method

```js
class Vector {
    constructor(array) {
      this.a = array
    }
    add(y) {
      var r = []
      var x = this
      for (var i=0; i<x.a.length; i++) {
          r[i] = x.a[i]+y.a[i]
      }
      return new Vector(r)
    }
  }
```
add 方法 return 了新的 Vector 物件

r = 新物件的 array = 建構了新物件的 a