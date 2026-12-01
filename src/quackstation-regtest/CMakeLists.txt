add_executable(quackstation-regtest
  regtest_host.cpp
)

target_link_libraries(quackstation-regtest PRIVATE core common scmversion)

add_core_resources(quackstation-regtest)