

###################################
# Boost
###################################

if(NOT CMAKE_SYSTEM_NAME STREQUAL "QNX")
    add_executable(amqpcpp_boost_example libboostasio.cpp)

    add_dependencies(amqpcpp_boost_example amqpcpp)

    target_link_libraries(amqpcpp_boost_example amqpcpp boost_system pthread dl ssl)
else()
    message(STATUS "Boost example disabled on QNX - use libev or libuv examples")
endif()
###################################
# Libev
###################################

add_executable(amqpcpp_libev_example libev.cpp)

add_dependencies(amqpcpp_libev_example amqpcpp)

target_link_libraries(amqpcpp_libev_example amqpcpp ev socket ssl m c ang-c++)

###################################
# Libuv
###################################

add_executable(amqpcpp_libuv_example libuv.cpp)

add_dependencies(amqpcpp_libuv_example amqpcpp)

target_link_libraries(amqpcpp_libuv_example amqpcpp uv ssl)
