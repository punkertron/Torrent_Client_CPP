
cmake_minimum_required(VERSION 3.25.1)

project(TorrentProject)

##################################################################
# Compiler settings
##################################################################

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_compile_options(-Wall -Wextra)

#set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -O2 -march=native")
#set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wall -Wextra -g3")

##################################################################
# Third-party libraries
##################################################################

include(ExternalProject)

find_package(Git REQUIRED)
find_package(Threads REQUIRED)

find_program(CRYPTOPP_MAKE_EXECUTABLE
        NAMES gmake make
        REQUIRED
)

set(THIRD_PARTY_DIR "${CMAKE_SOURCE_DIR}/third_party")

file(MAKE_DIRECTORY "${THIRD_PARTY_DIR}")

##################################################################
# Crypto++
##################################################################

set(CRYPTOPP_SOURCE_DIR
        "${THIRD_PARTY_DIR}/cryptopp"
)

set(CRYPTOPP_LIBRARY
        "${CRYPTOPP_SOURCE_DIR}/libcryptopp.a"
)

file(MAKE_DIRECTORY "${CRYPTOPP_SOURCE_DIR}")

ExternalProject_Add(cryptopp_external

        GIT_REPOSITORY https://github.com/weidai11/cryptopp.git
        GIT_TAG CRYPTOPP_8_9_0
        GIT_SHALLOW TRUE
        GIT_EXECUTABLE "${GIT_EXECUTABLE}"

        SOURCE_DIR "${CRYPTOPP_SOURCE_DIR}"

        UPDATE_DISCONNECTED TRUE

        CONFIGURE_COMMAND ""

        BUILD_IN_SOURCE TRUE

        BUILD_COMMAND
        "${CRYPTOPP_MAKE_EXECUTABLE}"
        static
        "CXX=${CMAKE_CXX_COMPILER}"

        INSTALL_COMMAND ""

        BUILD_BYPRODUCTS
        "${CRYPTOPP_LIBRARY}"
)

add_library(CryptoPP::CryptoPP STATIC IMPORTED GLOBAL)

set_target_properties(CryptoPP::CryptoPP PROPERTIES

        IMPORTED_LOCATION
        "${CRYPTOPP_LIBRARY}"

        INTERFACE_INCLUDE_DIRECTORIES
        "${CRYPTOPP_SOURCE_DIR};${THIRD_PARTY_DIR}"
)

##################################################################
# bencode.hpp
##################################################################

set(BENCODE_HPP_SOURCE_DIR
        "${THIRD_PARTY_DIR}/bencodehpp"
)

file(MAKE_DIRECTORY "${BENCODE_HPP_SOURCE_DIR}")

ExternalProject_Add(bencodehpp_external

        GIT_REPOSITORY https://github.com/jimporter/bencode.hpp.git
        GIT_TAG v1.0.2
        GIT_SHALLOW TRUE
        GIT_EXECUTABLE "${GIT_EXECUTABLE}"

        SOURCE_DIR "${BENCODE_HPP_SOURCE_DIR}"

        UPDATE_DISCONNECTED TRUE

        CONFIGURE_COMMAND ""

        BUILD_COMMAND ""

        INSTALL_COMMAND ""
)

add_library(bencodehpp_headers INTERFACE)

target_include_directories(bencodehpp_headers
        INTERFACE
        "${BENCODE_HPP_SOURCE_DIR}/include"
)

##################################################################
# spdlog - compiled static library
##################################################################

set(SPDLOG_SOURCE_DIR
        "${THIRD_PARTY_DIR}/spdlog"
)

set(SPDLOG_BINARY_DIR
        "${CMAKE_BINARY_DIR}/third_party/spdlog-build"
)

set(SPDLOG_DEBUG_POSTFIX "d")

if(CMAKE_BUILD_TYPE STREQUAL "Debug")

    set(SPDLOG_LIBRARY
            "${SPDLOG_BINARY_DIR}/libspdlogd.a"
    )

else()

    set(SPDLOG_LIBRARY
            "${SPDLOG_BINARY_DIR}/libspdlog.a"
    )

endif()

file(MAKE_DIRECTORY "${SPDLOG_SOURCE_DIR}")

set(SPDLOG_CMAKE_ARGS

        "-DCMAKE_CXX_COMPILER=${CMAKE_CXX_COMPILER}"
        "-DCMAKE_CXX_STANDARD=${CMAKE_CXX_STANDARD}"
        "-DCMAKE_BUILD_TYPE=${CMAKE_BUILD_TYPE}"

        # Static library
        "-DSPDLOG_BUILD_SHARED=OFF"
        "-DSPDLOG_DEBUG_POSTFIX=${SPDLOG_DEBUG_POSTFIX}"

        # Disable examples, tests and benchmarks
        "-DSPDLOG_BUILD_EXAMPLE=OFF"
        "-DSPDLOG_BUILD_EXAMPLE_HO=OFF"
        "-DSPDLOG_BUILD_TESTS=OFF"
        "-DSPDLOG_BUILD_TESTS_HO=OFF"
        "-DSPDLOG_BUILD_BENCH=OFF"
        "-DSPDLOG_BUILD_ALL=OFF"

        # Use bundled fmt
        "-DSPDLOG_FMT_EXTERNAL=OFF"
        "-DSPDLOG_FMT_EXTERNAL_HO=OFF"
        "-DSPDLOG_USE_STD_FORMAT=OFF"

        # Disable installation
        "-DSPDLOG_INSTALL=OFF"
)

# Preserve macOS architecture and SDK settings

if(APPLE)

    if(CMAKE_OSX_ARCHITECTURES)
        list(APPEND SPDLOG_CMAKE_ARGS
                "-DCMAKE_OSX_ARCHITECTURES=${CMAKE_OSX_ARCHITECTURES}"
        )
    endif()

    if(CMAKE_OSX_DEPLOYMENT_TARGET)
        list(APPEND SPDLOG_CMAKE_ARGS
                "-DCMAKE_OSX_DEPLOYMENT_TARGET=${CMAKE_OSX_DEPLOYMENT_TARGET}"
        )
    endif()

    if(CMAKE_OSX_SYSROOT)
        list(APPEND SPDLOG_CMAKE_ARGS
                "-DCMAKE_OSX_SYSROOT=${CMAKE_OSX_SYSROOT}"
        )
    endif()

endif()

ExternalProject_Add(spdlog_external

        GIT_REPOSITORY https://github.com/gabime/spdlog.git
        GIT_TAG v1.17.0
        GIT_SHALLOW TRUE
        GIT_EXECUTABLE "${GIT_EXECUTABLE}"

        SOURCE_DIR "${SPDLOG_SOURCE_DIR}"
        BINARY_DIR "${SPDLOG_BINARY_DIR}"

        UPDATE_DISCONNECTED TRUE

        CMAKE_ARGS
        ${SPDLOG_CMAKE_ARGS}

        INSTALL_COMMAND ""

        BUILD_BYPRODUCTS
        "${SPDLOG_LIBRARY}"
)

add_library(spdlog::spdlog STATIC IMPORTED GLOBAL)

set_target_properties(spdlog::spdlog PROPERTIES

        IMPORTED_LOCATION
        "${SPDLOG_LIBRARY}"

        INTERFACE_INCLUDE_DIRECTORIES
        "${SPDLOG_SOURCE_DIR}/include"

        INTERFACE_COMPILE_DEFINITIONS
        SPDLOG_COMPILED_LIB

        INTERFACE_LINK_LIBRARIES
        Threads::Threads
)

##################################################################
# cxxopts - header-only library
##################################################################

set(CXXOPTS_SOURCE_DIR
        "${THIRD_PARTY_DIR}/cxxopts"
)

file(MAKE_DIRECTORY "${CXXOPTS_SOURCE_DIR}")

ExternalProject_Add(cxxopts_external

        GIT_REPOSITORY https://github.com/jarro2783/cxxopts.git
        GIT_TAG v3.3.1
        GIT_SHALLOW TRUE
        GIT_EXECUTABLE "${GIT_EXECUTABLE}"

        SOURCE_DIR "${CXXOPTS_SOURCE_DIR}"

        UPDATE_DISCONNECTED TRUE

        CONFIGURE_COMMAND ""

        BUILD_COMMAND ""

        INSTALL_COMMAND ""
)

add_library(cxxopts_headers INTERFACE)

add_library(cxxopts::cxxopts ALIAS cxxopts_headers)

target_include_directories(cxxopts_headers
        INTERFACE
        "${CXXOPTS_SOURCE_DIR}/include"
)

##################################################################
# Include directories
##################################################################

include_directories(
        incs
)

##################################################################
# libtorrent_core.a
##################################################################

set(LIB_SOURCES_DIR srcs)

set(LIB_SOURCES
        ${LIB_SOURCES_DIR}/connection.cpp
        ${LIB_SOURCES_DIR}/Message.cpp
        ${LIB_SOURCES_DIR}/PeerConnection.cpp
        ${LIB_SOURCES_DIR}/PeerRetriever.cpp
        ${LIB_SOURCES_DIR}/PeersQueue.cpp
        ${LIB_SOURCES_DIR}/Piece.cpp
        ${LIB_SOURCES_DIR}/PieceManager.cpp
        ${LIB_SOURCES_DIR}/TorrentClient.cpp
        ${LIB_SOURCES_DIR}/TorrentFileParser.cpp
        ${LIB_SOURCES_DIR}/utils.cpp
)

add_library(torrent_core STATIC ${LIB_SOURCES})

# Wait for third-party dependencies

add_dependencies(torrent_core
        cryptopp_external
        bencodehpp_external
        spdlog_external
        cxxopts_external
)

# Link libraries

target_link_libraries(torrent_core
        PUBLIC
        CryptoPP::CryptoPP
        bencodehpp_headers
        spdlog::spdlog
        cxxopts::cxxopts
        curl
)

##################################################################
# torrent_client - Console version of the program
##################################################################

set(CONSOLE_SOURCES_DIR terminal_main)

add_executable(torrent_client
        ${CONSOLE_SOURCES_DIR}/main.cpp
)

target_link_libraries(torrent_client
        PRIVATE
        torrent_core
)

##################################################################
# Torrent Client Qt - GUI version of the program
##################################################################

find_package(Qt6 COMPONENTS Widgets QUIET)

if(Qt6_FOUND)

    message(STATUS "Using Qt6")

    set(QT_VERSION 6)
    set(QT_LIBRARIES Qt6::Widgets)

else()

    find_package(Qt5 COMPONENTS Widgets REQUIRED)

    message(STATUS "Using Qt5")

    set(QT_VERSION 5)
    set(QT_LIBRARIES Qt5::Widgets)

endif()

set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

set(QT_SOURCES_DIR Qt)

add_executable(TorrentClientQt
        ${QT_SOURCES_DIR}/main_Qt.cpp
        ${QT_SOURCES_DIR}/Window.cpp
        ${QT_SOURCES_DIR}/Window.hpp
        ${QT_SOURCES_DIR}/resources.qrc
)

set_target_properties(TorrentClientQt PROPERTIES
        OUTPUT_NAME "Torrent Client Qt"
)

target_link_libraries(TorrentClientQt
        PRIVATE
        ${QT_LIBRARIES}
        torrent_core
)

##################################################################
# Format code. Runs first
##################################################################

find_program(CLANG_FORMAT "clang-format")

if(CLANG_FORMAT)

    message(STATUS "clang-format found")

    file(GLOB_RECURSE ALL_SOURCE_FILES
            incs/*.hpp
            ${LIB_SOURCES_DIR}/*.cpp
            ${CONSOLE_SOURCES_DIR}/*.hpp
            ${QT_SOURCES_DIR}/*.cpp
            ${QT_SOURCES_DIR}/*.hpp
    )

    add_custom_target(
            clang-format
            ALL
            COMMAND clang-format -i ${ALL_SOURCE_FILES}
            WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
            VERBATIM
    )

    add_dependencies(torrent_core clang-format)
    add_dependencies(torrent_client clang-format)
    add_dependencies(TorrentClientQt clang-format)

else()

    message(STATUS "clang-format not found, skipping formatting step")

endif()
