# Welcome to the Javascript-function-eval- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-block-local-function-declarations-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-function-method-constructor-call-/wiki)
***

Javascript´s [_**eval**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/eval) function takes a string as an argument. This string can contain Javascript code which will be performed:

```javascript
eval
(   
    //Outputs "Hello World!"
    'alert("Hello World!")'
);
```
The example above is a direct call of the function _**eval**_ and it could bring with its use some disadvantages.

&#x1F4D9;One is the ability/abuse to change code within the scope of a function in which _**eval**_ is used.

For avoiding that, one could use [**strict mode**](https://github.com/Incrementis/Javascript-strict-mode-/wiki) it seems or wrap _**eval**_ in a nested function:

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


&#x1F4D9;The second issue is that the performance costs could be high.
The solution for that is an indirect call: 
```javascript
(0,eval)(code);
```
It seems the listing above is just one example for an indirect _**eval**_ call.
The syntax could be read as follows:

<table>
         <tr>
                <th>Code Part</th>
                <th>Explanation</th>
        </tr>
        <tr>
                <td><pre lang = "javascript">
(0,eval)
                    </pre> 
                </td>
                <td>
Follows the rule regarding to the 
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Comma_Operator">comma operator</a> 
and 
<a href="http://perfectionkills.com/global-eval-what-are-the-options/#indirect_eval_call_examples"> evaluates to a value </a>
               </td>
        </tr>
        <tr>
                <td><pre lang = "javascript">
(code)
                    </pre>
                </td> 
                <td>Is the argument of the function <strong><i>eval</i></strong>(or any other function)</td>
        </tr>
       
</table>

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-function-eval-/blob/master/wiki_images/Figure1.JPG)

Within the textarea, Javascript code could be included/written and by pressing the "_COMPILE_" button it will be performed!
As a standard code value within the textarea an indirect _**eval**_ call is implemented as should be seen in the picture above.

Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.