<table>

<tr>
<td>

## Info:

</td><td> Type </td><td> Return Type </td>

</tr><tr><td>
runs a given npm command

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
> - *?cmd* `String`<br>
> name of the npm command you want to run<br>

> - *?args* `Object`<br>
> arguments for the npm command<br>
> possible arguments:
>> - *sync* `Boolean`: if it'll run the command synchronously or not (dominant over async)
>> - *async* `Boolean`: if it'll run the command asynchronously or not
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

pice.npmAsync("install @stews/soup");
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/pice/wiki/Pice) </h1>