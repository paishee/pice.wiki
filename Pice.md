the main Pice class where the commands are<br>
type: `AeplClass`
<br>

| <h3> Methods </h3> | <h3> Type </h3> | <h3> Sync/Async </h3> | <h3> Description </h3> |
| - | - | - | - |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.install()) install()</b> | `Function` | `Sync` | installs a given npm package |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.installAsync()) installAsync()</b> | `Function` | `Async` | installs a given npm package |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.uninstall()) uninstall()</b> | `Function` | `Sync` | uninstalls a given npm package |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.uninstallAsync()) uninstallAsync()</b> | `Function` | `Async` | uninstalls a given npm package |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.update()) update()</b> | `Function` | `Sync` | updates a give npm package |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.updateAsync()) updateAsync()</b> | `Function` | `Async` | updates a given npm package |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.npm()) npm()</b> | `Function` | `Sync` | runs a given npm command |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.npmAsync()) npmAsync()</b> | `Function` | `Async`  | runs a given npm command |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.run()) run()</b> | `Function` | `Sync` | runs a given command |
| <b>[🛈](https://github.com/paishee/pice/wiki/Pice.runAsync()) runAsync()</b> | `Function` | `Async` | runs a given command |

<br>

<table>
<tr>
<td>JS</td>
</tr>
<tr>
<td>
  
```js
const pice = require('pice');

pice.install("@stews/soup").then( (Soup) => {
    console.log(Soup);
});
```

</td>

</tr>
</table>

<br> <h1> [🢀 Back](https://github.com/paishee/pice/wiki) </h1>