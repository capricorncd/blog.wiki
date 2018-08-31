```javascript
var $html = document.documentElement,
    $body = document.body;
var htmlOffsetHeight = $html.offsetHeight,
    bodyOffsetHeight = $body.offsetHeight;
var htmlScrollHeight = $html.scrollHeight,
    bodyScrollHeight = $body.scrollHeight;
console.log('htmlOffsetHeight: ' + htmlOffsetHeight + ', bodyOffsetHeight: ' + bodyOffsetHeight);
console.log('htmlScrollHeight: ' + htmlScrollHeight + ', bodyScrollHeight: ' + bodyScrollHeight);
```
chrome
```
htmlOffsetHeight: 974, bodyOffsetHeight: 974
htmlScrollHeight: 974, bodyScrollHeight: 974
```

firefox
```
htmlOffsetHeight: 943,   bodyOffsetHeight: 943
htmlScrollHeight: 12922, bodyScrollHeight: 12922
```

edge
```
htmlOffsetHeight: 6304, bodyOffsetHeight: 6304
htmlScrollHeight: 6304, bodyScrollHeight: 6304
```

ie11

```
htmlOffsetHeight: 6304, bodyOffsetHeight: 6304
htmlScrollHeight: 6304, bodyScrollHeight: 6304
```

ie10
```
htmlOffsetHeight: 962,  bodyOffsetHeight: 6330
htmlScrollHeight: 6330, bodyScrollHeight: 6330
```

ie9
```
htmlOffsetHeight: 962,  bodyOffsetHeight: 6304
htmlScrollHeight: 6304, bodyScrollHeight: 6304
```

ie8
```
htmlOffsetHeight: 962,  bodyOffsetHeight: 6292
htmlScrollHeight: 6292, bodyScrollHeight: 6292
```

ie7
```
htmlOffsetHeight: 958,  bodyOffsetHeight: 6192
htmlScrollHeight: 6192, bodyScrollHeight: 6192
```