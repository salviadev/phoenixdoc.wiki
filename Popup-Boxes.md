### Confirm Box

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/alerts/confirm.png)

```javascript
utils.confirm('Warning', "Are you sure you want to navigate away from this page?", function(){
  // go to new page
});
```



### Prompt Box

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/alerts/prompt.png)


```javascript
utils.prompt("Enter your favorite browser", 'Firefox', function(value){
  // value is your favorite browser
});
```

### Alert Box

![](https://raw.githubusercontent.com/salviadev/phoenixdoc/master/images/alerts/alert.png)


```javascript
utils.alert('My custom title', 'Hello word!', function(){
  // after alert
});
```

[Back to UX Home](./UX)