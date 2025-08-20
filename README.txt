Snake Game (SFML, C++)
======================

Overview
--------
This project is a classic Snake game implemented in C++ using the SFML (Simple and Fast Multimedia Library) for graphics and window management. The game features:
- Multiple difficulty levels (Easy, Medium, Hard)
- Obstacles that change with difficulty
- Bonus food with a timer
- Score display
- Robust collision and spawn logic (food never appears on boundaries, obstacles, or the score board)

How the Code Works
------------------
- The main logic is in `main.cpp` within the `SnakeGame` class.
- The game uses an SFML window (800x600) and a grid system for the snake, food, and obstacles.
- The snake, food, and obstacles are represented as grid segments.
- The game loop handles events, updates the game state, and draws all elements.
- Food and bonus food are spawned in random locations, but never on the snake, obstacles, boundaries, or the score board area.
- The score is displayed in a fixed rectangle at the top-left, and food is prevented from spawning in this area.
- The code is well-commented for clarity and maintainability.

SFML Installation and Linking in CLion
--------------------------------------
1. **Download SFML:**
   - Go to https://www.sfml-dev.org/download.php and download the Windows GCC 64-bit version (matching your compiler).
   - Extract the SFML folder to a known location (e.g., `C:/Libraries/SFML-2.5.1`).

2. **Configure CLion Project:**
   - Open your project in CLion.
   - Open `CMakeLists.txt` and add the following lines (adjust the path as needed):

     ```cmake
     set(SFML_DIR "C:/Libraries/SFML-2.5.1/lib/cmake/SFML")
     find_package(SFML 2.5 COMPONENTS graphics window system audio REQUIRED)

     add_executable(snake main.cpp)
     target_link_libraries(snake sfml-graphics sfml-window sfml-system sfml-audio)
     ```
   - Make sure to add the path to the `bin` folder (e.g., `C:/Libraries/SFML-2.5.1/bin`) to your system PATH so the DLLs can be found at runtime.

3. **Copy DLLs:**
   - Copy all `sfml-*.dll` files from the SFML `bin` directory to your project build output directory (e.g., `cmake-build-debug/`).

4. **Build and Run:**
   - Reload CMake in CLion (File > Reload CMake Project).
   - Build and run the project. The game window should appear.

Troubleshooting
---------------
- If you get errors about missing DLLs, make sure the DLLs are in your build output directory or your PATH.
- If you get errors about missing fonts, ensure `arial.ttf` is available or adjust the font loading path in the code.
- For more help, see the official SFML tutorials: https://www.sfml-dev.org/tutorials/2.5/

Enjoy playing and modifying your Snake game!

