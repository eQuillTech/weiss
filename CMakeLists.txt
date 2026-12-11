cmake_minimum_required(VERSION 3.19) # INTERFACE libraries with PRIVATE sources
project(weiss LANGUAGES CXX)

# TRUE when weiss is built on its own, FALSE when added by a parent project.
if(CMAKE_SOURCE_DIR STREQUAL PROJECT_SOURCE_DIR)
    set(weiss_is_top_level TRUE)
else()
    set(weiss_is_top_level FALSE)
endif()

# Enable Xcode dependency analysis for script phases
if(CMAKE_GENERATOR STREQUAL "Xcode")
    set(CMAKE_XCODE_ATTRIBUTE_ENABLE_SCRIPT_PHASE_DEPENDENCY_ANALYSIS YES)
endif()

# Enable folder organization in IDEs
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

# Submodules. A parent project may already provide these targets; tlbx comes first because arr uses it.
if(weiss_is_top_level)
    # Don't build arr's own tests along with weiss (override with -Darr_BUILD_TESTING=ON).
    set(arr_BUILD_TESTING OFF CACHE BOOL "Build the arr testing tree")
endif()

foreach(dep tlbx arr)
    if(NOT TARGET ${dep})
        if(NOT EXISTS "${PROJECT_SOURCE_DIR}/${dep}/CMakeLists.txt")
            message(FATAL_ERROR "Submodule '${dep}' is missing. Run: git submodule update --init")
        endif()
        add_subdirectory(${dep})
    endif()
endforeach()

# weiss2 (2-D) and weiss3 (3-D). Include directories of tlbx and arr come from their targets.
function(weiss_add_dimension dim)
    set(target ${PROJECT_NAME}${dim})
    file(GLOB_RECURSE headers CONFIGURE_DEPENDS ${target}/headers/*.hpp)
    file(GLOB_RECURSE sources CONFIGURE_DEPENDS ${target}/sources/*.cpp)

    add_library(${target} STATIC ${target}/${target}.hpp ${headers} ${sources})
    target_link_libraries(${target} PUBLIC tlbx arr)
    target_include_directories(${target} PUBLIC
        ${PROJECT_SOURCE_DIR}/${target}
        ${PROJECT_SOURCE_DIR}/${target}/headers)
    target_compile_features(${target} PUBLIC cxx_std_17)
    set_target_properties(${target} PROPERTIES FOLDER ${PROJECT_NAME})

    source_group("headers" FILES ${headers})
    source_group("sources" FILES ${sources})
    source_group("" FILES ${target}/${target}.hpp)
endfunction()

weiss_add_dimension(2)
weiss_add_dimension(3)

# weiss: header-only umbrella for weiss2 and weiss3
add_library(${PROJECT_NAME} INTERFACE)
# PRIVATE (not INTERFACE): list the header with this target for IDEs without adding it to every target that links weiss.
target_sources(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/${PROJECT_NAME}.hpp)
target_link_libraries(${PROJECT_NAME} INTERFACE ${PROJECT_NAME}2 ${PROJECT_NAME}3)
target_include_directories(${PROJECT_NAME} INTERFACE ${PROJECT_SOURCE_DIR})

# Tests
option(${PROJECT_NAME}_BUILD_TESTING "Build the testing tree" ON)

if(${PROJECT_NAME}_BUILD_TESTING)
    enable_testing()
    # A parent project provides googletest, possibly after adding weiss, so only add it when top level.
    if(weiss_is_top_level)
        if(NOT EXISTS "${PROJECT_SOURCE_DIR}/googletest/CMakeLists.txt")
            message(FATAL_ERROR "Submodule 'googletest' is missing. Run: git submodule update --init")
        endif()
        set(BUILD_GMOCK OFF CACHE BOOL "" FORCE)
        set(INSTALL_GTEST OFF CACHE BOOL "" FORCE)
        add_subdirectory(googletest)
        set_target_properties(gtest gtest_main PROPERTIES FOLDER "gtest")
    endif()
    add_subdirectory(test)
endif()
