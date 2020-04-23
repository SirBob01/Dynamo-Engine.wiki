# First Dynamo Program

All Dynamo components are accessed from a single header under the namespace `Dynamo`. The `main()` function acts merely as an entry point for the application as the state changes happen in individual `Scenes`.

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