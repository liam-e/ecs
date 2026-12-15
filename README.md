# ecs

A minimal entity component system (ECS) written in C++, as a learning exercise.

`main.cpp` defines `Entity`, `Component` and a templated `System<T>` that stores components of
one type contiguously and updates them each frame, plus a small test of adding, updating and
removing components.

## Building

```sh
clang++ -std=c++11 main.cpp -o ecs && ./ecs
```

Any C++11 compiler works (for example `g++` instead of `clang++`).
