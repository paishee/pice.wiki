<table>

<tr>
<td>

## Info:

</td><td> Type </td><td> Return Type </td>

</tr><tr><td>
installs a given npm package

</td><td> 

`Function` `Async`

</td><td> 

`PiceCommand` 

</td></tr>

</table>

<table>
<tr>

<td>

### Arguments:
> - *?pkg* `String`<br>
> name of the npm package you want to install<br>
> can also put arguments in the name as well if you need to

> - *?args* `Object`<br>
> arguments for the package<br>
> possible arguments:
>> - *version* `String`: version of the package
>> - *tag* `String`: tag of the package
>> - *sync* `Boolean`: if it'll run the command synchronously or not (dominant over async)
>> - *async* `Boolean`: if it'll run the command asynchronously or not
>> - *global* `Boolean`: if it should run globally or not
>> - *dev* `Boolean`: if the package will appear in your devDependencies ( --save-dev )
>> - *prod* `Boolean`: if the package will appear in your dependencies ( --save-prod )
>> - *optional* `Boolean`: if the package will appear in your optionalDependencies ( --save-optional )
>> - *noSave* `Boolean`: if it should prevent saving to dependencies ( --no-save )
>> - *exact* `Boolean`: if saved dependencies will be configured with an exact version ( --save-exact )
>> - *bundle* `Boolean`: if saved dependencies will also be added to your bundleDependencies ( --save-bundle )
>> <br>

<br>

</table

<br>

<table>
<tr>
<td>JS</td>
</tr>
<tr>
<td>
  
```js
const pice = require('pice');

pice.installAsync("@stews/soup");
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/pice/wiki/Pice) </h1>