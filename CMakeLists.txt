cmake_minimum_required(VERSION 3.10)
project(C-Flappy-Clone C)

# Set the C standard 
set(CMAKE_C_STANDARD 11)

#Adding my source files 
add_executable(C-Flappy-Clone 
    main.c
    game.c
    main_menu.c
)

# Link SDL2
find_package(SDL2 REQUIRED)

# Must Link SDL2 to the final executable
target_link_libraries(C-Flappy-CLone PRIVATE SDL2::SDL2 SDL2::SDL2main)

# Must include the SDL2 headers to the executable too
target_include_directories(C-Flappy-Clone PRIVATE ${SDL2_INCLUDE_DIRS})