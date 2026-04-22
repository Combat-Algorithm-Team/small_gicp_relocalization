cmake_minimum_required(VERSION 3.11)
project(small_gicp_relocalization)

## Use C++14
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

## By adding -Wall and -Werror, the compiler does not ignore warnings anymore,
## enforcing cleaner code.
# add_definitions(-Wall -Werror)

## Export compile commands for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

#######################
## Find dependencies ##
#######################

find_package(ament_cmake_auto REQUIRED)
find_package(OpenMP REQUIRED)
ament_auto_find_build_dependencies()

# Default to offline-friendly dependency resolution. The workspace README
# already documents installing small_gicp separately before building.
set(SMALL_GICP_SOURCE_DIR "" CACHE PATH
  "Path to a local small_gicp source checkout")
option(SMALL_GICP_ALLOW_FETCHCONTENT
  "Allow downloading small_gicp from GitHub when no local installation/source tree is available"
  OFF)

set(SMALL_GICP_TARGET "")
find_package(small_gicp CONFIG QUIET)

if(TARGET small_gicp::small_gicp)
  set(SMALL_GICP_TARGET small_gicp::small_gicp)
elseif(TARGET small_gicp)
  set(SMALL_GICP_TARGET small_gicp)
elseif(SMALL_GICP_SOURCE_DIR)
  if(NOT EXISTS "${SMALL_GICP_SOURCE_DIR}/CMakeLists.txt")
    message(FATAL_ERROR
      "SMALL_GICP_SOURCE_DIR='${SMALL_GICP_SOURCE_DIR}' does not point to a small_gicp source tree.")
  endif()

  add_subdirectory(
    "${SMALL_GICP_SOURCE_DIR}"
    "${CMAKE_CURRENT_BINARY_DIR}/small_gicp"
    EXCLUDE_FROM_ALL
  )

  if(TARGET small_gicp)
    set(SMALL_GICP_TARGET small_gicp)
  elseif(TARGET small_gicp::small_gicp)
    set(SMALL_GICP_TARGET small_gicp::small_gicp)
  else()
    message(FATAL_ERROR
      "small_gicp source tree at '${SMALL_GICP_SOURCE_DIR}' did not create a usable CMake target.")
  endif()
elseif(SMALL_GICP_ALLOW_FETCHCONTENT)
  include(FetchContent)
  fetchcontent_declare(
    small_gicp
    GIT_REPOSITORY https://github.com/koide3/small_gicp.git
    GIT_TAG "master"
  )
  fetchcontent_makeavailable(small_gicp)

  if(TARGET small_gicp)
    set(SMALL_GICP_TARGET small_gicp)
  elseif(TARGET small_gicp::small_gicp)
    set(SMALL_GICP_TARGET small_gicp::small_gicp)
  else()
    message(FATAL_ERROR
      "FetchContent downloaded small_gicp but no usable CMake target was exported.")
  endif()
else()
  message(FATAL_ERROR
    "small_gicp was not found. Install it first, set SMALL_GICP_SOURCE_DIR to a local checkout, "
    "or reconfigure with -DSMALL_GICP_ALLOW_FETCHCONTENT=ON when network access is available.")
endif()

###########
## Build ##
###########

ament_auto_add_library(${PROJECT_NAME} SHARED
  DIRECTORY src
)

target_link_libraries(${PROJECT_NAME} OpenMP::OpenMP_CXX ${SMALL_GICP_TARGET})

rclcpp_components_register_node(${PROJECT_NAME}
  PLUGIN small_gicp_relocalization::SmallGicpRelocalizationNode
  EXECUTABLE ${PROJECT_NAME}_node
)

#############
## Testing ##
#############

if(BUILD_TESTING)
  set(ament_cmake_clang_format_CONFIG_FILE "${CMAKE_SOURCE_DIR}/.clang-format")
  set(ament_cmake_clang_tidy_CONFIG_FILE "${CMAKE_SOURCE_DIR}/.clang-tidy")
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

#############
## Install ##
#############

ament_auto_package(
  USE_SCOPED_HEADER_INSTALL_DIR
  INSTALL_TO_SHARE
  launch
)
