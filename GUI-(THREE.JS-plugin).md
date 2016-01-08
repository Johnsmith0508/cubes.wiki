GUI is a plugin to make THREE.JS overlays easy.

to begin :
```javascript
var gui;
function init() {
  //...
  gui = new GUI.guiScene();
  gui.addTextElement("Hello World",0,0);
  //...
}
function animate() {
  //...
  gui.render(renderer);
  //...
}
```
> fully working example @ https://git.io/vuDcx
