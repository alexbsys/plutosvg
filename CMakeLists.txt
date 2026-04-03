# PlutoSVG — https://github.com/sammycage/plutosvg (MIT), uses PlutoVG above
set(PS ${CMAKE_CURRENT_SOURCE_DIR})

idf_component_register(
    SRCS "${PS}/source/plutosvg.c"
    INCLUDE_DIRS "${PS}/source"
    REQUIRES plutovg
)

target_compile_definitions(${COMPONENT_LIB} PRIVATE PLUTOSVG_BUILD)
target_compile_definitions(${COMPONENT_LIB} PUBLIC PLUTOSVG_BUILD_STATIC)

target_compile_options(${COMPONENT_LIB} PRIVATE -Wno-sign-compare)
