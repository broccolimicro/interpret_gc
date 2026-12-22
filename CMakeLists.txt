# This module is included by the Bok root build.
set(sources
    interpret_gc/export.cpp
    interpret_gc/import.cpp
)
add_library(bok_interpret_gc STATIC ${sources})
target_include_directories(bok_interpret_gc PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")
target_link_libraries(bok_interpret_gc PUBLIC bok_gc bok_arithmetic bok_interpret_arithmetic bok_parse_gc bok_parse_expression bok_parse bok_common)

if(BUILD_TESTING)
    set(test_sources)
    if(test_sources)
        add_executable(bok_interpret_gc_test ${test_sources})
        target_include_directories(bok_interpret_gc_test PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/tests")
        target_link_libraries(bok_interpret_gc_test PRIVATE bok_interpret_gc bok_gc bok_arithmetic bok_interpret_arithmetic bok_parse_gc bok_parse_expression bok_parse bok_common GTest::gtest_main)
        add_test(NAME interpret_gc COMMAND bok_interpret_gc_test)
    endif()
endif()
