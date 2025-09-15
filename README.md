# Galga

### ~button /#tutorial:/tutorials/galga

Try this tutorial!

### ~

### @autoexpandOff true

## {Introduction @unplugged}

**In this tutorial, you'll make a space plane that shoots bogeys.**

Can you survive the attack?

![Space plane and attacking spacecraft](/static/tutorials/galga.gif)

## {Step 1}

✈️ Make a **space plane** ✈️  

---

► From ``||sprites:Sprites||``, drag  
``||variables(sprites):set [mySprite] to sprite [ ] of kind [Player]||`` into **on start**.  

► Rename **mySprite** to **spacePlane**.  

► Draw or pick a plane image.  

```blocks
let spacePlane = sprites.create(img`
    . . . . . 
`, SpriteKind.Player)
```

## {Control your ship}

**Make it move.**  

---

► Add ``||controller:move [mySprite] with buttons ⊕||`` under **on start**.  

► Change to **spacePlane**.  

► Set speed to **200** for both x and y.  

```blocks
let spacePlane = sprites.create(img`
    . . . . . 
`, SpriteKind.Player)
// @highlight
controller.moveSprite(spacePlane, 200, 200)
```

## {Stay in screen}

**Keep plane visible.**  

---

► Add ``||sprites:set [mySprite] stay in screen ON||`` under **on start**.  

► Change to **spacePlane**.  

```blocks
let spacePlane = sprites.create(img`
    . . . . . 
`, SpriteKind.Player)
controller.moveSprite(spacePlane, 200, 200)
// @highlight
spacePlane.setStayInScreen(true)
```

## {Step 4}

**Give lives.**  

---

► Add ``||info:set life to [3]||`` under **on start**.  

```blocks
let spacePlane = sprites.create(img`
    . . . . . 
`, SpriteKind.Player)
controller.moveSprite(spacePlane, 200, 200)
spacePlane.setStayInScreen(true)
// @highlight
info.setLife(3)
```

## {Step 5}

**Shoot darts with A.**  

---

► Add ``||controller:on [A] button pressed||``.  

► Inside, add ``||variables(sprites):projectile from [mySprite]||``.  

► Change to **spacePlane**, set speed **200, 0**.  

```blocks
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    let projectile = sprites.createProjectileFromSprite(img`
        . . . . . 
    `, spacePlane, 200, 0)
})
```

## {Step 6 }

**Spawn bogeys.**  

---

► Add ``||game:on update every 1000 ms||``.  

► Inside, make a **bogey** of kind **Enemy**.  

```blocks
game.onUpdateInterval(1000, function () {
    let bogey = sprites.create(img`
        . . . . . 
    `, SpriteKind.Enemy)
})
```

## {Step 7}

**Move bogeys left.**  

---

► Set **bogey velocity** to **-100, 0**.  

```blocks
game.onUpdateInterval(1000, function () {
    let bogey = sprites.create(img`
        . . . . . 
    `, SpriteKind.Enemy)
    // @highlight
    bogey.setVelocity(-100, 0)
})
```

## {Step 8}

**Randomize spawn height.**  

---

► Set **bogey position** to **(160, random 5–115)**.  

```blocks
game.onUpdateInterval(1000, function () {
    let bogey = sprites.create(img`
        . . . . . 
    `, SpriteKind.Enemy)
    bogey.setVelocity(-100, 0)
    // @highlight
    bogey.setPosition(160, randint(5, 115))
})
```

## {Step 9}

**Auto-destroy bogeys off screen.**  

---

► Add ``||sprites:set bogey auto destroy ON||``.  

```blocks
game.onUpdateInterval(1000, function () {
    let bogey = sprites.create(img`
        . . . . . 
    `, SpriteKind.Enemy)
    bogey.setVelocity(-100, 0)
    bogey.setPosition(160, randint(5, 115))
    // @highlight
    bogey.setFlag(SpriteFlag.AutoDestroy, true)
})
```

## {Step 10}

**Detect dart hits.**  

---

► Add ``||sprites:on Projectile overlaps Enemy||``.  

```blocks
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## {Step 11}

**Destroy bogey with effect.**  

---

► Add ``||sprites:destroy otherSprite (fire)||``.  

```blocks
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    // @highlight
    otherSprite.destroy(effects.fire, 500)
})
```

## {Step 12}

**Add score.**  

---

► Add ``||info:change score by 1||``.  

```blocks
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    otherSprite.destroy(effects.fire, 500)
    // @highlight
    info.changeScoreBy(1)
})
```

## {Step 13}

**If bogey hits player.**  

---

► Add ``||sprites:on Player overlaps Enemy||``.  

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## {Step 14}

**Handle player damage.**  

---

► Destroy bogey, shake camera, **lose 1 life**.  

```blocks
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    otherSprite.destroy()
    scene.cameraShake(4, 500)
    info.changeLifeBy(-1)
})
```

## {Complete @fullscreen}

🎆 **Congrats!** 🎆  

Move with joystick or keys, shoot with **A**.  

![Space plane and attacking spacecraft](/static/tutorials/galga.gif)



> Open this page at [https://austinmara.github.io/galga-revised---bcrc/](https://austinmara.github.io/galga-revised---bcrc/)

## Use as Extension

This repository can be added as an **extension** in MakeCode.

* open [https://arcade.makecode.com/](https://arcade.makecode.com/)
* click on **New Project**
* click on **Extensions** under the gearwheel menu
* search for **https://github.com/austinmara/galga-revised---bcrc** and import

## Edit this project

To edit this repository in MakeCode.

* open [https://arcade.makecode.com/](https://arcade.makecode.com/)
* click on **Import** then click on **Import URL**
* paste **https://github.com/austinmara/galga-revised---bcrc** and click import

#### Metadata (used for search, rendering)

* for PXT/arcade
<script src="https://makecode.com/gh-pages-embed.js"></script><script>makeCodeRender("{{ site.makecode.home_url }}", "{{ site.github.owner_name }}/{{ site.github.repository_name }}");</script>
