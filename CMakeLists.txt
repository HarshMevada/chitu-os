# The following lines of boilerplate have to be in your project's
# CMakeLists in this exact order for cmake to work correctly
cmake_minimum_required(VERSION 3.16)

# Add this line to disable the specific warning
add_compile_options(-Wno-missing-field-initializers)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
# "Trim" the build. Include the minimal set of components, main, and anything it depends on.
idf_build_set_property(MINIMAL_BUILD ON)

# ---- Chitu firmware version: the ONLY place to change it ----
# Shown at start-up on the OLED, sent to the Xiaozhi server, and printed on the
# install page as "Chitu v<PROJECT_VER> - <CHITU_RELEASE_NAME>".
set(PROJECT_VER "1.0.1")
set(CHITU_RELEASE_NAME "Stable Baseline + wake word meter")
project(chitu)
