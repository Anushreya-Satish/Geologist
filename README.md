# 🔨 Physics Materials Sandbox (Matter.js)

A 2D rigid-body physics sandbox built with JavaScript, **p5.js**, and **Matter.js**. Move the hammer with your cursor and watch how objects with different densities, friction, and bounciness (`restitution`) interact on the ground plane!

🔗 **[View the Live Demo](https://anushreya-satish.github.io/Geologist/)**

## 🎮 Gameplay & Controls
* **Move Mouse:** Control the `Hammer` position (`mouseX`, `mouseY`) to bump and interact with objects in the scene.
* **Observe Material Behavior:** Compare how `Stone`, `Rubber`, and `Iron` bodies fall, bounce, and slide on the static `Plane`.

## 💡 What I Practiced
* Setting up a **Matter.js** engine and world (`Engine.create()`, `Engine.update()`, `World.add()`, `Bodies.rectangle()`, and `Bodies.circle()`).
* Experimenting with physics properties including `density`, `friction`, and `restitution` across custom classes (`Hammer`, `Stone`, `Rubber`, `Iron`, and `Plane`).
* Rendering rotated and translated rigid bodies in p5.js using `push()`, `pop()`, `translate()`, and `rotate()`.
