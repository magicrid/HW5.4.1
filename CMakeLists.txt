cmake_minimum_required(VERSION 3.20)
project(HW5.4.1)
add_executable(HW5.4.1 HW5.4.1.cpp)
add_subdirectory(C:\\Users\\magicrid\\Downloads\\libpqxx-8.0.1 libpqxx-build) # Укажите путь к libpq++
target_compile_features(HW5.4.1 PRIVATE cxx_std_17) # Включите C++17
target_link_libraries(HW5.4.1 pqxx)