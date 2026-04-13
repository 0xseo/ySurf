cmake_minimum_required(VERSION 3.10)
project(ySurf)

# C++ 17 표준 사용
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 실행 파일 이름을 'ysurf'로, 소스 파일은 'main.cpp'로 지정
add_executable(ysurf main.cpp)