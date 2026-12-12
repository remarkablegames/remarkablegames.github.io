---
layout: post
title: Improve Phaser resolution
date: 2026-12-12 15:56:02
excerpt: How to improve internal resolution of a Phaser game so it looks sharper and less blurry.
categories: phaser resolution javascript
---

Learn how to render a [Phaser](https://phaser.io/) game at a higher internal resolution to improve sharpness when the canvas is displayed larger than its game dimensions.

## Canvas

Let's say your Phaser game is 800×600:

```ts
new Phaser.Game({
  width: 800,
  height: 600,
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH,
  },
});
```

> `FIT` scales the canvas to its parent while preserving aspect ratio.

You can render the game at a higher scale while keeping the camera's view at 800×600.

## Scale

Render the canvas at 2400×1800 (3× internal resolution):

```ts
const SCALE = 3;

new Phaser.Game({
  width: 800 * SCALE, // 2400
  height: 600 * SCALE, // 1800
  scale: {
    mode: Phaser.Scale.FIT,
    autoCenter: Phaser.Scale.CENTER_BOTH,
  },
});
```

Rendering at a higher internal resolution increases GPU workload and memory use, so choose a scale that performs well on your target devices.

## Camera

In your main scene, zoom in at the render scale:

```ts
this.cameras.main.setZoom(SCALE).centerOn(
  (this.scale.width / SCALE) * 0.5, // 400
  (this.scale.height / SCALE) * 0.5, // 300
);
```

## Text

If you have text, make sure to scale the resolution:

```ts
this.add.text(16, 16, 'Start', {
  resolution: SCALE,
});
```
