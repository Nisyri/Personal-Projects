# pre project
download raylib library

# code knowledge

## Coordinate systems
<img width="410" height="410" alt="image" src="https://github.com/user-attachments/assets/6b9a4652-bda5-4b34-adb8-14fe6126270e" />

 - x coordinate increase as we move to the right
 - y coordinate increase as we move down

## Game loop

The game loop consists of three parts.
Event handling: First, we need to check for any events that occur in the game, such as quitting the game, a key pressed on the keyboard, etc.
Updating positions: Next, we update the positions of all game objects, such as the snake and food, based on the events we detected in step 1.
Drawing objects: Finally, we draw all the game objects in their new positions on the screen.

## Colors

struct Color {red, green, blue, alpha}
range of colour: 0 to 255
alpha - transparency of the component
Eg:
green {173, 204, 96, 255}
dark green {43, 51, 24, 255}

# Step of Development
<img width="684" height="325" alt="image" src="https://github.com/user-attachments/assets/48a9ace9-c97b-48d2-886f-4112fff6fd4d" />


# project flow

1. open workspace
2. make game window
   - specify height and width ( eg: 750px by 750px)
   - <img width="467" height="449" alt="image" src="https://github.com/user-attachments/assets/21983ae3-0b79-448c-9212-95085a345a1b" />
     code: call the function
     InitWindow() - initialize window & take 3 argument
3. close window
   - use CloseWindow();
4. game loop
   - start with while loop
     1. Start with any checking any event
     2. put condition
   - function used:
     - WindowShouldCLose()
     - BeginDrawing()
     - EndDrawing()
5. SetTargetFPS(60);

A general game window
```cpp
#include <iostream>
#include <raylib.h>

using namespace std;

int main () 
{
    cout << "Starting the game..." << endl;
    InitWindow(750, 750, "Retro Snake");
    SetTargetFPS(60);

    while(WindowShouldClose() == false)
    {
        BeginDrawing();

        EndDrawing();
    }

        CloseWindow();
        
    return 0;
}
```

# Current Progress

```cpp
#include <iostream>
#include <raylib.h>

using namespace std;

Color green = {173, 204, 96, 255};
Color darkGreen = {43, 51, 24, 255};

int main () 
{
    cout << "Starting the game..." << endl;
    InitWindow(750, 750, "Retro Snake");
    SetTargetFPS(60);

    while(WindowShouldClose() == false)
    {
        BeginDrawing();
        //Drawing
        ClearBackground(green);

        EndDrawing();
    }

    CloseWindow();
```

    return 0;
}
