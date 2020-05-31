**Welcome to the CSSLightBulb wiki!**

Create a light bulb with css with inspiration from Ellie (https://dev.to/elliehtml/realistic-css-art-hacks-27pk)

![Light bulb using css](https://github.com/sailajapalakodeti/CSSLightBulb/blob/master/LightBulb.png)

**Resources used:**

Simple shapes that can be made with CSS/one div
https://css-tricks.com/the-shapes-of-css/

Clip Path
https://bennettfeely.com/clippy/

Border Radius
https://codepen.io/pmk/pen/zGGXKW

* If you need to run this from vs code, create the following two files and Run Cntrl + Shift + B on windows to launch chrome

Create tasks.json

`{`
    `// See https://go.microsoft.com/fwlink/?LinkId=733558`
    `// for the documentation about the tasks.json format`
    `"version": "2.0.0",`

    `"command": "Chrome",`
    `"windows": {`
        `"command": "C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe"`
    `},`
    `"args": ["index.html"]`
`}`

create launch.json
`{`
    ``// Use IntelliSense to learn about possible attributes.``
    ``// Hover to view descriptions of existing attributes.``
    ``// For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387``
    ``"version": "0.2.0",``
    ``"configurations": [``
        ``{``
            ``"type": "chrome",``
            ``"request": "launch",``
            ``"name": "Launch Chrome",``
            ``"url": "http://localhost:8080",``
            ``"webRoot": "${workspaceFolder}"``
        ``}``
    ``]``
`}`
