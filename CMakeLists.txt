cmake_minimum_required(VERSION 3.17)

# 设置CUDA路径
set(CMAKE_CUDA_COMPILER /usr/local/cuda-13.0/bin/nvcc)
set(CUDA_TOOLKIT_ROOT_DIR /usr/local/cuda-13.0)
set(CMAKE_CUDA_TOOLKIT_INCLUDE_DIRECTORIES /usr/local/cuda-13.0/include)

project(mytorch-cuda-backend LANGUAGES CXX CUDA)

set(CMAKE_CUDA_STANDARD 17)

execute_process(
   COMMAND "${PYTHON}" "-m" "mytorch.backends.cuda.generate_cuda_sources" "--generate"
   WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
)

add_custom_target(
    run_python_script
    ALL
    COMMAND cd ${CMAKE_SOURCE_DIR} && "${PYTHON}" -m mytorch.backends.cuda.generate_cuda_sources --generate
    COMMENT "Running Python script to generate cuda sources..."
)

file(GLOB CUDA_SOURCES "build/generated/*.cu")
add_library("mytorch-cuda-backend" SHARED "${CUDA_SOURCES}")
target_include_directories("mytorch-cuda-backend" PRIVATE "mytorch/native/cuda")
add_dependencies("mytorch-cuda-backend" run_python_script)
