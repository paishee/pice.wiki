<table>

<tr>
<td>

## Info:

</td><td> Type </td>

</tr><tr><td>
command data created after a command is ran

</td><td> 

`AeplSubClass`

</td></tr>

</table>


<table>
<tr>

<td>

### Arguments:
> - *string* `String`<br>
> the raw command string<br>

> - *?pkg* `String`<br>
> name of the npm package you want to install<br>
> can also put arguments in the name as well if you need to

> - *?argsList* `Object`<br>
> the list of the command's raw arguments<br>

> - *?args* `Object`<br>
> the given arguments for the command<br>

<br>

</table

| <h3> Properties </h3> | <h3> Type </h3> | <h3> Description </h3> |
| - | - | - |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.str) str</b> | `String` | a raw command string |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.pkg) pkg</b> | `String` | name of the package |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.argsList) argsList</b> | `Object` | list of the command's raw arguments |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.args) args</b> | `Object` | the given arguments for the command |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.async) async</b> | `Boolean` | if the command is async or not |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.__executor) __executor</b> | `Buffer` | the executor for the command |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.__listeners) __listeners</b> | `Object` | event listener storage |

| <h3> Methods </h3> | <h3> Type </h3> | <h3> Description </h3> |
| - | - | - |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.then()) then()</b> | `Function` | runs after the package has been installed and automatically requires it |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.catch()) catch()</b> | `Function` | catches errors in async |
| <b>[🛈](https://github.com/paishee/pice/wiki/PiceCommand.finally()) finally()</b> | `Function` | last thing to run after then is finished |

<br>

<table>
<tr>
<td>JS</td>
</tr>
<tr>
<td>
  
```js
const pice = require('pice');

let cmd = pice.install("@stews/soup");

cmd.then( (Soup) => {
    console.log( new Soup([ 1, 2, 3 ]) );
});
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/pice/wiki) </h1>