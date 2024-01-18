installs a given npm package<br>
type: `Function`

arguments:
> - *?pkg* `String`<br>
> name of the npm package you want to install<br>
> can also put arguments in the name as well if you need to

> - *?args* `Object`<br>
> arguments for the package<br>
> possible arguments:
>> - *dev* `Boolean`<br>
>> package will appear in your devDependencies ( --save-dev )
>>
>> - *prod* `Boolean`<br>
>> package will appear in your dependencies ( --save-prod )
>>
>> - *optional* `Boolean`<br>
>> package will appear in your optionalDependencies ( --save-optional )
>>
>> - *noSave* `Boolean`<br>
>> prevents saving to dependencies ( --no-save )
>>
>> - *exact* `Boolean`<br>
>> saved dependencies will be configured with an exact version ( --save-exact )

<br>

<table>
<tr>
<td>JS</td>
</tr>
<tr>
<td>
  
```js
const fndt = require('fndt');


function test(a, b="placeholder") {       
    console.log(a, b);
}


let fd = fndt.fetch(test);


fd.then((data) => {
    console.log(data);
});
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/fndt/wiki) </h1>