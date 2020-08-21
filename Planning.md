# Game Concept

I will create a simple platformer with a jungle theme. The player will control an explorer, who must navigate over bumpy terrain and jump over unusually frequent holes. The rendering will be divided into three layers:

* The foreground, which will contain the obstacles and the floor
* The character layer, which will contain the player
* The background, which will have a parallax effect and contain lots of clouds

## Art

The game will be called “Outer Zones” because it sounds cool. It will have a simple geometric art style, consisting of mostly rectangles filled with solid colours.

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
class Floor extends Entity
class FloorSection extends Entity
class Explorer extends PhysicsEntity
```

In addition to this, the different pages of the app (scenes) will have their own classes that inherit from Entity to simplify my drawing code and make it consistent.