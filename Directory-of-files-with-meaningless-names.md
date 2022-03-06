# Javascript codes to help navigate client folders

```js
function chunk_split_hexadecimal(str) {

    let result = '';
    for (var i=0; i<str.length; i++) {
      result += str.charCodeAt(i).toString(16);
    }

    let body = result;
    let chunklen = 2;
    let end = "\\x";

    chunklen = parseInt(chunklen, 10) || 76;
    end = end || '\r\n';

    if (chunklen < 1) {
        return false;
    }
   
    let addBar = body.match(new RegExp(".{0," + chunklen + "}", "g")).join(end);
    let finalValue = "\\x"+addBar.replaceAll("\\", '\\').substring(0, addBar.length - 2);

    alert(finalValue);
}
```
Example: 
Run

```js
 chunk_split_hexadecimal('ÀÌÆÑÆ®')
```
Expected outcome

![image](https://user-images.githubusercontent.com/19413241/156925547-bf4a0526-e867-4aa5-b898-10e89f631803.png)

