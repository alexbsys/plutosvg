# Sources: PLUTOSVG_SRC_DIR from top-level CMakeLists.txt (FetchContent before project()).
if(CMAKE_BUILD_EARLY_EXPANSION)
  idf_component_register(REQUIRES plutovg)
  return()
endif()

if(NOT PLUTOSVG_SRC_DIR)
  message(FATAL_ERROR "PLUTOSVG_SRC_DIR not set")
endif()

idf_component_register(
    SRCS "${PLUTOSVG_SRC_DIR}/source/plutosvg.c"
    INCLUDE_DIRS "${PLUTOSVG_SRC_DIR}/source"
    REQUIRES plutovg)

target_compile_definitions(${COMPONENT_LIB} PRIVATE PLUTOSVG_BUILD)
target_compile_definitions(${COMPONENT_LIB} PUBLIC PLUTOSVG_BUILD_STATIC)

target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-sign-compare)
