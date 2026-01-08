cmake_minimum_required(VERSION 3.5)

project(libmrss)

include(CheckFunctionExists)
include(CheckIncludeFile)
include(CheckSymbolExists)
include(CPack)
include(GNUInstallDirs)

option(LIBMRSS_BUILD_TESTING "Enable lbmrss Examples as tests" ON)

# find_package(libnxml REQUIRED)
find_package(ZLIB REQUIRED)
find_package(CURL REQUIRED)

#
# Check if locale.h exists
#
check_include_file(locale.h HAVE_LOCALE_H)

if(HAVE_LOCALE_H)
# Step 2: Check if newlocale() exists in locale.h
set(CMAKE_REQUIRED_INCLUDES "locale.h")
check_symbol_exists(newlocale "locale.h" USE_GENERIC_LOCALE)
check_symbol_exists(newlocale "locale.h" USE_LOCALE)
endif()


set(PACKAGE ${PROJECT_NAME})
set(PACKAGE_VERSION ${libnxml_VERSION})

set(PACKAGE_NAME ${PROJECT_NAME})
set(PACKAGE_STRING "${PROJECT_NAME}-${libmrss_VERSION}")

set(VERSION ${libmrss_VERSION})

# Generate config.h from config.h.in
configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/config.h.cmakein
    ${CMAKE_CURRENT_BINARY_DIR}/config.h @ONLY
)

include_directories(${CMAKE_CURRENT_BINARY_DIR})

add_subdirectory(src)
if(LIBMRSS_BUILD_TESTING)
# add_subdirectory(test)
endif()