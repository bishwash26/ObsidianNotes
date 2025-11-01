
## Background
I always was a biggest fan of Pokemon ever since I was a child. Not Pokemon Go, the original stuff pokemon emrald. I loved how you could walk upto anyone and talk and they would have interesting thing to say. What they were humans on the other side. The 12 years old couldn't fathom how cool it would have been if you can just talk to anyone on internet, I would have never left my home if that were the case. Well this weekend since I had nothing better to do I sat down to build game. I want to document everything I learn here. So let's go

## MVP Phase 1: Building a working game

The phase 1 will consist of making an actual game. Since I am doing for the first time I will try to note everything as I sit down. 

I  am using phraser a fast 2d rendering library for js. JS because it's easier to handle socket communication together. L

### Initializing the repo
Let's start by initializing the repo: 
We would start by creating a main file:

Main.js 

``` javascript
	import BootScene from './scenes/BootScene.js';
	
	import WorldScene from './scenes/WorldScene.js';
	
	
	
	const config = {
	
	type: Phaser.AUTO,
	
	width: 800,
	
	height: 600,
	
	pixelArt: true,
	
	physics: {
	
	default: 'arcade',
	
	arcade: { debug: false }
	
	},
	
	scene: [BootScene, WorldScene]
	
	};
	
	  
	
	new Phaser.Game(config);
```

As you saw here, there are two initial scenes: BootScene and WorldScene which are being rendered as scenes. 
Here is how our bootscene.js looks like

BootScene:

``` js
	export default class BootScene extends Phaser.Scene {
	
	constructor() {
	
	super('BootScene');
	
	}
	
	  
	
	preload() {
	
	// Example assets — replace with your tileset + player sprite
	
	this.load.image('tiles', 'assets/tilesets/tiles.png');
	
	this.load.tilemapTiledJSON('map', 'assets/maps/test-map.json');
	
	this.load.spritesheet('player', 'assets/sprites/player.png', {
	
	frameWidth: 48,
	
	frameHeight: 48
	
	});
	
	}
	
	  
	
	create() {
	
	this.scene.start('WorldScene');
	
	}

```


As we can see here the images or animations are called sprite. and the map around is called tilemap.
Here is the google definition:
*In video games, a sprite is a 2D image or animation that's integrated into a larger scene, often used to represent characters, objects, or special effects*

Now moving on:
In order to define our characters we would need actual sprites i.e. images that would be characters . here is how one sprite would look like. Now every animation is a combination of these images shown together. For example when I click a down key stroke it essentially plays the first four pictures in sync. An animation is just moving pictures. 

To define a sprite sheet we first give it the dimensions
```js
	  
	
	preload() {
	
	// Example assets — replace with your tileset + player sprite
	
	this.load.image('tiles', 'assets/tilesets/tiles.png');
	
	this.load.tilemapTiledJSON('map', 'assets/maps/test-map.json');
	
	this.load.spritesheet('player', 'assets/sprites/player.png', {
	
	frameWidth: 48,
	
	frameHeight: 48
	
	});
	
	}
```

Here,  my sprite sheet is 192px * 192px. And since it has 4 rows, my frameWidth will be 48. Similarly my frame height would be 48 too. So when I say frame index 0, it will take first 48/48 pixel and consider that a frame. 

![[Pasted image 20250810020211.png]]

Here is how I would define animation for this:

``` js
	this.anims.create({
	
	key: 'walk-down',
	
	frames: this.anims.generateFrameNumbers('player', 
	{ start: 0, end: 3 }),
	
	frameRate: 8,
	
	repeat: -1
	
	});
```

By defining the frame rate as 8, I am essentially saying render the same sprite motion twice in a key stroke. 

Here is how you actually make motion:

you define an initial velocity as 0 (player would be at rest). Post that on key press you would change the velocity. For example for left stroke, we would have this.players.setVelocityX(-100). Move left by 100 frames. 
Remember these frames are in tileMap.

```js
	update() {
	
	const speed = 100;
	
	this.player.setVelocity(0);
	
	if (this.cursors.left.isDown) {
	
	this.player.setVelocityX(-speed);
	
	this.player.anims.play('walk-left', true);
	
	}
	
	}
```


I found a nice sprite link for pokemon emrald [here](https://eeveeexpo.com/resources/1609/), which I am using.
