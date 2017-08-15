# Welcome to the Javascript-function-eval- wiki!

Javascript´s [_**eval**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/eval) function takes a string as an argument. This string can contain Javascript code which will be performed:

```javascript
eval
(   
    //Outputs "Hello World!"
    'alert("Hello World!")'
);
```
The example above is a direct call of the function _**eval**_ and it could bring with its use some disadvantages.
One is the ability to change code within the scope of a function which _**eval**_ is used. For avoiding that, one could use [**strict mode**](https://github.com/Incrementis/Javascript-strict-mode-/wiki) it seems or wrap _**eval**_ in a nested function:

```javascript
function anyFunction(code)
{
   //Nested function
   (function()
    {
        eval
        (   
            'alert(code)'
        );

    })();
}
```


The second issue is that the performance costs could be high.
The solution for that is an indirect call of the _**eval**_ function: 
```javascript
(0,eval)(code);
```


STILL IN WORK!