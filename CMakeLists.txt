# 1. 指定 CMake 的最低版本要求
cmake_minimum_required(VERSION 3.10)

# 2. 定义我们的项目名称和使用的语言 (CXX 代表 C++)
project(ModernWebServer CXX)

# 3. 强制要求使用 C++17 标准 (这是我们使用现代 C++ 特性的基础)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 4. 引入多线程库 (对于 Linux/Ubuntu，底层是 pthread)
find_package(Threads REQUIRED)

# 5. 告诉 CMake：把 main.cpp 和 ThreadPool.cpp 编译成一个叫 "web_server" 的可执行文件
add_executable(web_server main.cpp ThreadPool.cpp)

# 6. 将多线程库链接到我们的程序上
target_link_libraries(web_server PRIVATE Threads::Threads)