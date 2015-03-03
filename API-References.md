## Malache

### require(String)
this is referred to require() of node.

### loadPlug(String)
use require() to load the "module" in Plugs folder.

### Flow
This is a class for optimizing the structure of activities code.
With this, we can kill the deep callbacks.
First, you should create an instance of Flow:
```javascript
var flow=new malache.Flow;
```
#### add(Function)
you should use this method to add a step like below:

```javascript
flow.add(function()
{
    //...
});
```
this supports chain calls, so you can use it like this:
```javascript
flow.add(function()
{
    //...
}).add(function()
{
    //...
});
```

#### start()
After you added all your steps into flow, you should call this method to start it up like below:
```javascript
flow.add(function()
{
    //...
}).add(function()
{
    //...
}).start();
```

#### next()
This method will call the next step of the flow, you should use it like this:
```javascript
var a=new Object;
flow.add(function()
{
    a.ok=1;
    this.next();
}).add(function()
{
    var that=this;
    setTimeout(function()
    {
        a.ko=100;
        that.next();
    },1000);
}).add(function()
{
    console.log(a);
}).start();

```
#### finish()
In your last step, you should call this method to clear the flow, it doesn't receive any argument.




