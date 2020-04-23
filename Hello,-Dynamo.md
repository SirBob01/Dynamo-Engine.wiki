## First Dynamo program

All Dynamo components are accessed from a single header under the namespace `Dynamo`. The `main()` function acts merely as an entry point for the application as the state changes happen in individual `Scenes`. These scenes are held in a stack and managed by `Dynamo::Engine`.

```cpp
#include <Dynamo.h>

int main(int argc, char **argv) {
    int width = 640, height = 480;
    bool fullscreen = false;

    Dynamo::Engine engine("Hello, world!", fullscreen, width, height);
    engine.start();

    while(engine.is_running()) {
        engine.run();
    }
    return 0;
}
```

This program should initialize a window and immediately terminate. This is because there are no scenes to update. In order for the program to persist, a new `Scene` needs to be created.

If the program does not compile, make sure that all dependencies have been installed. Refer to the Home page and README for this list.

## Creating a new Scene

```cpp
class MyScene : public Dynamo::Scene {
public:
    MyScene(Dynamo::Core modules) : Dynamo::Scene(modules) {};
    
    void on_entry() override;
    
    void on_exit() override;
    
    void update(unsigned dt) override;

    void draw() override;
};
```

This class will be the first scene. There are four virtual methods that need to be implemented. `on_entry()` is called when the scene is pushed into the stack; allocate all resources here. `on_exit()` is when the scene is popped from the stack; deallocate all resources here. `update()` is for handling all internal state changes such as input handling and game logic. It takes a delta time parameter to account for framerates. `draw()` is simply where rendering occurs.

Note that it is not required to separate logic and rendering between the `update()` and `draw()`, but it is highly encouraged for modularity.

```cpp
void MyScene::on_entry() {}

void MyScene::on_exit() {}

void MyScene::update(unsigned dt) {}

void MyScene::draw() {
    display_->set_fill({255, 255, 255});
}
```

Defining these functions, it should simply fill the display with white. 

## Setting the initial Scene

Finally, this scene needs to be pushed as the starting point of the application. This is done using the engine's `push_scene()` template method.

```cpp
int main(int argc, char **argv) {
    int width = 640, height = 480;
    bool fullscreen = false;

    Dynamo::Engine engine("Hello, world!", fullscreen, width, height);
    engine.push_scene<MyScene>(); // Push the new scene into the stack
    engine.start();

    while(engine.is_running()) {
        engine.run();
    }
    return 0;
}
```

Congratulations! You have created your first Dynamo application. Refer to this wiki for documentation on all other aspects of the engine.