cmake_minimum_required(VERSION 4.2)

project(hello_world VERSION 0.1 LANGUAGES CXX)

set(CMAKE_AUTOUIC ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Gui Qml Quick)

qt_add_executable(${PROJECT_NAME}
    main.cpp
)

qt_add_qml_module(${PROJECT_NAME}
    URI hello_world
    VERSION 1.0
    QML_FILES
        main.qml
)

if (MSVC)
    target_sources(hello_world PRIVATE qt6.natvis)
endif()

target_link_libraries(${PROJECT_NAME}
    PRIVATE
        Qt6::Core
        Qt6::Gui
        Qt6::Qml
        Qt6::Quick
)

set(CMAKE_INSTALL_PREFIX "${PROJECT_SOURCE_DIR}/install")

install(TARGETS ${PROJECT_NAME}
    RUNTIME DESTINATION bin
)

qt_generate_deploy_qml_app_script(
    TARGET ${PROJECT_NAME}
    OUTPUT_SCRIPT deploy_script
)

install(SCRIPT ${deploy_script})
