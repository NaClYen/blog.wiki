## code
```javascript=
const uri = new URL(
  "https://https://api.ipify.org?format=jsonp&callback=setIp#test"
);

console.log(`uri.hostname is ${uri.hostname}`);
console.log(`uri.pathname is ${uri.pathname}`);
console.log(`uri.search is ${uri.search}`);
console.log(`uri.hash is ${uri.hash}`);
```

## output
```=
uri.hostname => https
uri.pathname => //api.ipify.org
uri.search => ?format=jsonp&callback=setIp
uri.hash => #test
```
