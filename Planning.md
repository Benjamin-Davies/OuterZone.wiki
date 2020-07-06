# Game Concept

I will create a simple platformer with a jungle theme. The player will control a jungle explorer, who must navigate through a dense jungle with roots, branches, pits, and possibly vines. The explorer will have a running animation, and a freeze-frame for jumping, crouching, and fallen over. The rendering will be divided into three layers:

* The foreground, which will contain the obstacles and the floor
* The character layer, which will contain the protagonist and any npcs
* The mid-ground, which will contain some trees
* The background, which will have a parallax effect and contain lots of trees

## Art

The game will be called “In The Outer Zones” because it kinda sounds like “Indiana Jones”. It will have a cartoonish art style, consisting of simple shapes filled with solid colors.

# Program Structure

Each object in the world, such as the background, the explorer, or the obstacles, will have its own class defining its behaviour. Because these objects share some behaviour, like having a size and position, I will create a shared abstract base class called entity.

Because platformers have a lot of physics simulations, I will create my own vector struct, which will enable me to write simpler physics code by abstracting away the vector addition and scaling. I have chosen to implement this as a struct as they are faster to create temporary objects, and they act more like normal doubles and integers.

So far my classes look like this:

```
struct Vector
    double X
    double Y
    …conversion operators for tuples, SizeF and PointF

abstract class Entity
    Vector Position
    Vector Size
    virtual void Update(double deltaTime)
    virtual void Draw(Graphics g)

abstract class PhysicEntity extends Entity
    Vector Velocity
    override void Update(double deltaTime) { …deltaTime }

class Background extends Entity
class TreeRoot extends Entity
class Branch extends Entity
class Explorer extends PhysicsEntity
```