This is a short tutorial to get you familiarised with the key components of nox.

The aim of this tutorial is to write a very simple zombies game and along the way to explore the functionality of nox.

Setup
=====
Firts install nox using npm:
```bash
npm install nox
```
Then create a js file that includes nox:
```javascript
var nox = require('nox');
```
Now you are ready to experience the awesomeness of nox.

What is a zombie?
=================

```javascript
var nox = require('nox');
var zombieTemplate = {
  hp: nox.rnd({min:10,max:20}),
  xp: nox.method({method: (o)=>{return(o.hp*1.5);}})
};
nox.createTemplate("Zombie",zombieTemplate);
```

Lets create some Zombies
========================

```javascript
var nox = require('nox');
var zombieTemplate = {
  hp: nox.rnd({min:10,max:20}),
  xp: nox.method({method: (o)=>{return(o.hp*1.5);}})
};
nox.createTemplate("Zombie",zombieTemplate);
var zombies = _.map(_.range(10),(i) => {
  return nox.constructTemplate("Zombie");
});
```





