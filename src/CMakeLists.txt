# Add the executable
add_executable(${PROJECT_NAME} main.cpp)

# Make the 'include' directory accessible
target_include_directories(${PROJECT_NAME}
                           PRIVATE ${PROJECT_SOURCE_DIR}/include)

target_link_libraries(${PROJECT_NAME} sfml-graphics sfml-window sfml-system)

add_custom_command(
  TARGET ${PROJECT_NAME}
  POST_BUILD
  COMMAND
    ${CMAKE_COMMAND} -E copy_if_different $<TARGET_FILE:sfml-graphics>
    $<TARGET_FILE:sfml-window> $<TARGET_FILE:sfml-system>
    $<TARGET_FILE_DIR:${PROJECT_NAME}>)
