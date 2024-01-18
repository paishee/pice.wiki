<table>

<tr>
<td>

## Info:

</td><td> Type </td><td> Return Type </td>

</tr><tr><td>
uninstalls a given npm package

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
> name of the npm package you want to uninstall<br>
> can also put arguments in the name as well if you need to

> - *?args* `Object`<br>
> arguments for the package<br>
> possible arguments:
>> - *sync* `Boolean`: if it'll run the command synchronously or not (dominant over async)
>> - *async* `Boolean`: if it'll run the command asynchronously or not
>> - *global* `Boolean`: if it should run globally or not
>> - *noSave* `Boolean`: if it should prevent removing from dependencies ( --no-save )
>> - *save* `Boolean`: if it should remove from dependencies ( --save )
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

pice.uninstallAsync("@stews/soup");
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/pice/wiki/Pice) </h1>