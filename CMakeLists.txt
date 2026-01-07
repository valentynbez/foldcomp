# Author: Milot Mirdita (milot@mirdita.de), Hyunbin Kim (khb7840@gmail.com)
cmake_minimum_required(VERSION 3.15 FATAL_ERROR)
set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
project(foldcomp C CXX)

option(BUILD_LIBRARY "Build library" OFF)
option(BUILD_PYTHON "Build python support" OFF)
option(BUILD_WERROR "Build with warnings as errors" OFF)
option(BUILD_IWYU "Build with include-what-you-use" OFF)
option(GCS_SUPPORT "Enable Google Cloud Storage support" OFF)

include_directories(src)
add_subdirectory(src)

# For windows, include lib/windows
if(WIN32)
    include_directories(lib/windows)
endif(WIN32)

if(HAVE_SANITIZER)
    include(FindUBSan)
    include(FindASan)
    include(FindMSan)
    include(FindTSan)
endif()

if(BUILD_LIBRARY)
    add_library(foldcomp_lib
        ${foldcomp_header_files}
        ${foldcomp_source_files})
    set_target_properties(foldcomp_lib PROPERTIES OUTPUT_NAME foldcomp)
endif()

if(BUILD_PYTHON)
    if(MSVC)
        install(FILES lib/windows/dirent.h DESTINATION include)
    endif(MSVC)
    find_package(PythonInterp)
    find_package(PythonLibs) # Trying to fix cibuildwheel ubuntu error
    find_package(PythonExtensions REQUIRED)
    add_library(foldcomp_module MODULE
        ${foldcomp_header_files}
        ${foldcomp_source_files}
        foldcomp/foldcomp.cxx)
    set_target_properties(foldcomp_module PROPERTIES OUTPUT_NAME foldcomp)
    python_extension_module(foldcomp_module)
    install(TARGETS foldcomp_module LIBRARY DESTINATION foldcomp)
endif()

option(BUILD_FOLDCOMP_EXE "Build foldcomp executable" OFF)

if(BUILD_FOLDCOMP_EXE OR (NOT BUILD_LIBRARY AND NOT BUILD_PYTHON))
    include_directories(lib)

    add_executable(foldcomp_exe
        ${foldcomp_header_files}
        ${foldcomp_source_files}
        ${foldcomp_exe_header_files}
        ${foldcomp_exe_source_files})

    set_target_properties(foldcomp_exe PROPERTIES OUTPUT_NAME foldcomp)
    target_compile_definitions(foldcomp_exe PUBLIC FOLDCOMP_EXECUTABLE)
    # For debugging
    # target_compile_definitions(foldcomp_exe PUBLIC _GLIBCXX_DEBUG=1 _LIBCPP_DEBUG=1)
    
    if(NOT EMSCRIPTEN)
        # For local compilation, openmp and zlib are required
        find_package(OpenMP REQUIRED)
        if(OPENMP_CXX_FOUND)
            if((CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang"))
                target_link_libraries(foldcomp_exe PUBLIC OpenMP::OpenMP_CXX)
            else()
                target_link_libraries(foldcomp_exe PRIVATE "${OpenMP_CXX_FLAGS}")
                target_compile_options(foldcomp_exe PRIVATE "${OpenMP_CXX_FLAGS}")
            endif()
            target_compile_definitions(foldcomp_exe PUBLIC OPENMP)
        endif()
        find_package(ZLIB REQUIRED)
        target_link_libraries(foldcomp_exe PUBLIC ZLIB::ZLIB)
    else()
        # For webassembly, not using openmp. zlib is added to compile flags
        set_target_properties(
            foldcomp_exe
            PROPERTIES
            COMPILE_FLAGS -sUSE_ZLIB=1
            LINK_FLAGS "-sUSE_ZLIB=1 -sEXPORTED_RUNTIME_METHODS=callMain,FS -sINVOKE_RUN=0 -sFILESYSTEM=1 -sALLOW_MEMORY_GROWTH=1 -sTOTAL_MEMORY=256MB -sENVIRONMENT=web -sMODULARIZE=1 -s EXPORT_ES6=1 -sEXPORT_NAME=createFoldcomp -sSINGLE_FILE=0 -sASSERTIONS=0")
    endif()

    include_directories(lib/gemmi)

    include_directories(lib/microtar)
    add_subdirectory(lib/microtar)
    target_link_libraries(foldcomp_exe PUBLIC microtar)

    if(GCS_SUPPORT)
        find_package(google_cloud_cpp_storage REQUIRED)
        target_link_libraries(foldcomp_exe PUBLIC google-cloud-cpp::storage)
        target_compile_definitions(foldcomp_exe PUBLIC HAVE_GCS)
    endif()

    install(TARGETS foldcomp_exe RUNTIME DESTINATION bin)
endif()

# always enable math defines like M_PI
if(TARGET foldcomp_exe)
    target_compile_definitions(foldcomp_exe PUBLIC _USE_MATH_DEFINES=1)
    if(MSVC)
        target_compile_options(foldcomp_exe PRIVATE /W4)
    else()
        target_compile_options(foldcomp_exe PRIVATE -Wall -Wextra -Wpedantic)
    endif()
endif()

if(TARGET foldcomp_module)
    target_compile_definitions(foldcomp_module PUBLIC _USE_MATH_DEFINES=1)
    if(MSVC)
        target_compile_options(foldcomp_module PRIVATE /W4)
    else()
        target_compile_options(foldcomp_module PRIVATE -Wall -Wextra -Wpedantic)
    endif()
endif()

if(TARGET foldcomp_lib)
    target_compile_definitions(foldcomp_lib PUBLIC _USE_MATH_DEFINES=1)
    if(MSVC)
        target_compile_options(foldcomp_lib PRIVATE /W4)
    else()
        target_compile_options(foldcomp_lib PRIVATE -Wall -Wextra -Wpedantic)
    endif()
endif()

if(BUILD_WERROR)
    if(MSVC)
        target_compile_options(foldcomp PRIVATE /WX)
    else()
        target_compile_options(foldcomp PRIVATE -Werror)
    endif()
endif()

if(BUILD_IWYU)
    find_program(iwyu_path NAMES include-what-you-use iwyu REQUIRED)
    set_property(TARGET foldcomp PROPERTY CXX_INCLUDE_WHAT_YOU_USE ${iwyu_path} -Xiwyu --mapping_file=${CMAKE_CURRENT_LIST_DIR}/cmake/include-what-you-use.imp)
endif()

enable_testing()

