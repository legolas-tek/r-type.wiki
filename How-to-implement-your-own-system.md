You can implement your own systems and add them in the registry of your project with the method add_system:
`ISystem &add_system(Params &&...args)`

A system is basically a function that is encapsulated in an abstract class which is ISystem:
`class ISystem {
public:
    virtual ~ISystem() = default;
    virtual void operator()() = 0;
};`

As you can see, this abstract class has one method which is an overload of the operator(). This operator will be use to run your system at each ticks between the server and the client (see network doc) in the method run_systems which is used in the GameLoop:
`    void run_systems()
    {
        for (auto &system : _systems)
            (*system)();
    }`

We can use this abstract class as we want to store references to sparseArrays, the eventQueue(see eventQueue) or to the whole registry.
Here's an example system that allows to print positions and velocities updates in the error output:

```c++
#include "ISystem.hpp"

#include "SparseArray.hpp"

#include "Components/Position.hpp"
#include "Components/Velocity.hpp"

namespace System {
class Logging : public ISystem {
public:
    Logging(
        SparseArray<Component::Position> const &positions,
        SparseArray<Component::Velocity> const &velocities
    )
        : _positions(positions)
        , _velocities(velocities)
    {
    }
    Logging(System::Logging const &other) = delete;

    void operator()() override
    {
        for (size_t i = 0; i < _positions.size() && i < _velocities.size();
             i++) {
            auto const &pos = _positions[i];
            auto const &vel = _velocities[i];
            if (pos.has_value() && vel.has_value()) {
                std ::cerr << i << " : Position = { " << pos.value()._x << " , "
                           << pos.value()._y << " } , Velocity = { "
                           << vel.value()._vx << " , " << vel.value()._vy
                           << " } " << std ::endl;
            }
        }
    }
```

In this example we store references to a sparseArray of Position and Velocity Components. This will allow us to iterate on every existing Position and Velocity components actually registered in our registry to print the values they contains. The logic is indeed overloaded in the operator() and will be run at each ticks. This system can be added to the registry using the add_system method from the registry we've seen sooner:

`registry.add_system<System::Logging>(registry.get_components<Component::Position>(), registry.get_components<Component::Velocity>());`

The get_components method is a templated method that returns a reference to a sparseArray if it is already registered in the registry using the register_component method(see Components). You can also access to the eventQueue using the public variable events stored in the registry.

It is recommended to check how works our generics systems before creating your owns. Note that you are also supposed to register our generics systems yourself in the registry if you want to use them, but a bad understanding of our systems would lead your systems to have conflicts with those, check how we use the events we already created and take advantage of them.