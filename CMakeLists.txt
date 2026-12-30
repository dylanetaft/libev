cmake_minimum_required(VERSION 3.14)

project(libev VERSION 4.33 LANGUAGES C)

include(CheckCSourceCompiles)
include(CheckFunctionExists)
include(CheckIncludeFile)
include(CheckLibraryExists)
include(CMakePackageConfigHelpers)
include(GNUInstallDirs)

# Keep the probe settings used by a containing project intact when libev is
# added with add_subdirectory().
set(_libev_saved_required_libraries "")
if(DEFINED CMAKE_REQUIRED_LIBRARIES)
  set(_libev_saved_required_libraries "${CMAKE_REQUIRED_LIBRARIES}")
endif()
set(_libev_saved_required_flags "")
if(DEFINED CMAKE_REQUIRED_FLAGS)
  set(_libev_saved_required_flags "${CMAKE_REQUIRED_FLAGS}")
endif()
set(_libev_saved_required_includes "")
if(DEFINED CMAKE_REQUIRED_INCLUDES)
  set(_libev_saved_required_includes "${CMAKE_REQUIRED_INCLUDES}")
endif()

# These are the header checks from libev.m4 which feed ev.c's configuration.
check_include_file("sys/inotify.h" HAVE_SYS_INOTIFY_H)
check_include_file("sys/epoll.h" HAVE_SYS_EPOLL_H)
check_include_file("sys/event.h" HAVE_SYS_EVENT_H)
check_include_file("port.h" HAVE_PORT_H)
check_include_file("poll.h" HAVE_POLL_H)
check_include_file("sys/timerfd.h" HAVE_SYS_TIMERFD_H)
check_include_file("sys/select.h" HAVE_SYS_SELECT_H)
check_include_file("sys/eventfd.h" HAVE_SYS_EVENTFD_H)
check_include_file("sys/signalfd.h" HAVE_SYS_SIGNALFD_H)
check_include_file("linux/aio_abi.h" HAVE_LINUX_AIO_ABI_H)
check_include_file("linux/fs.h" HAVE_LINUX_FS_H)

# Winsock needs its own library for the select probe on Windows.
if(WIN32)
  set(CMAKE_REQUIRED_LIBRARIES "ws2_32")
endif()
check_function_exists(select HAVE_SELECT)
set(CMAKE_REQUIRED_LIBRARIES "${_libev_saved_required_libraries}")

check_function_exists(inotify_init HAVE_INOTIFY_INIT)
check_function_exists(epoll_ctl HAVE_EPOLL_CTL)
check_function_exists(kqueue HAVE_KQUEUE)
check_function_exists(port_create HAVE_PORT_CREATE)
check_function_exists(poll HAVE_POLL)
check_function_exists(eventfd HAVE_EVENTFD)
check_function_exists(signalfd HAVE_SIGNALFD)

# clock_gettime has three possible providers: libc, a direct syscall on
# older Linux systems, or librt. Match the fallback order in libev.m4.
check_function_exists(clock_gettime _libev_clock_gettime_libc)
set(HAVE_CLOCK_GETTIME OFF)
set(HAVE_CLOCK_SYSCALL OFF)
if(_libev_clock_gettime_libc)
  set(HAVE_CLOCK_GETTIME ON)
endif()

if(NOT HAVE_CLOCK_GETTIME AND CMAKE_SYSTEM_NAME STREQUAL "Linux")
  check_c_source_compiles(
    "#include <unistd.h>
     #include <sys/syscall.h>
     #include <time.h>
     int main(void) {
       struct timespec ts;
       return syscall(SYS_clock_gettime, CLOCK_REALTIME, &ts);
     }"
    _libev_clock_gettime_syscall
  )
  if(_libev_clock_gettime_syscall)
    set(HAVE_CLOCK_SYSCALL ON)
  endif()
endif()
if(NOT DEFINED _libev_clock_gettime_syscall)
  set(_libev_clock_gettime_syscall OFF)
endif()

if(NOT HAVE_CLOCK_GETTIME AND NOT HAVE_CLOCK_SYSCALL)
  check_library_exists(rt clock_gettime "" _libev_clock_gettime_rt)
  if(_libev_clock_gettime_rt)
    set(HAVE_CLOCK_GETTIME ON)
  endif()
endif()
if(NOT DEFINED _libev_clock_gettime_rt)
  set(_libev_clock_gettime_rt OFF)
endif()

check_function_exists(nanosleep _libev_nanosleep_libc)
if(NOT _libev_nanosleep_libc)
  check_library_exists(rt nanosleep "" _libev_nanosleep_rt)
endif()
if(NOT DEFINED _libev_nanosleep_rt)
  set(_libev_nanosleep_rt OFF)
endif()
if(_libev_nanosleep_libc OR _libev_nanosleep_rt)
  set(HAVE_NANOSLEEP ON)
else()
  set(HAVE_NANOSLEEP OFF)
endif()

# floor has a portable fallback in ev.c, but use it when the platform
# provides it, just as AC_SEARCH_LIBS(floor, m, ...) does.
check_function_exists(floor _libev_floor_libc)
if(NOT _libev_floor_libc)
  check_library_exists(m floor "" _libev_floor_libm)
endif()
if(NOT DEFINED _libev_floor_libm)
  set(_libev_floor_libm OFF)
endif()
if(_libev_floor_libc OR _libev_floor_libm)
  set(HAVE_FLOOR ON)
else()
  set(HAVE_FLOOR OFF)
endif()

check_c_source_compiles(
  "#include <linux/fs.h>
   int main(void) {
     __kernel_rwf_t value;
     (void)value;
     return 0;
   }"
  HAVE_KERNEL_RWF_T
)

set(HAVE_LIBRT OFF)
if(_libev_clock_gettime_rt OR _libev_nanosleep_rt)
  set(HAVE_LIBRT ON)
endif()

set(CMAKE_REQUIRED_LIBRARIES "${_libev_saved_required_libraries}")
set(CMAKE_REQUIRED_FLAGS "${_libev_saved_required_flags}")
set(CMAKE_REQUIRED_INCLUDES "${_libev_saved_required_includes}")

set(_libev_link_libraries)
if(WIN32)
  list(APPEND _libev_link_libraries ws2_32)
endif()
if(_libev_clock_gettime_rt OR _libev_nanosleep_rt)
  list(APPEND _libev_link_libraries rt)
endif()
if(_libev_floor_libm)
  list(APPEND _libev_link_libraries m)
endif()
list(REMOVE_DUPLICATES _libev_link_libraries)

configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/config.h.in"
  "${CMAKE_CURRENT_BINARY_DIR}/config.h"
)

add_library(ev ev.c event.c)
add_library(libev::libev ALIAS ev)
set_target_properties(ev PROPERTIES
  EXPORT_NAME libev
  VERSION 4.0.0
  SOVERSION 4
)
target_include_directories(ev
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
  PRIVATE
    ${CMAKE_CURRENT_BINARY_DIR}
)
if(_libev_link_libraries)
  target_link_libraries(ev PRIVATE ${_libev_link_libraries})
endif()

set(LIBEV_CMAKE_INSTALL_DIR "${CMAKE_INSTALL_LIBDIR}/cmake/libev")
configure_package_config_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/cmake/libevConfig.cmake.in"
  "${CMAKE_CURRENT_BINARY_DIR}/libevConfig.cmake"
  INSTALL_DESTINATION "${LIBEV_CMAKE_INSTALL_DIR}"
)
write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/libevConfigVersion.cmake"
  VERSION "${PROJECT_VERSION}"
  COMPATIBILITY SameMajorVersion
)

install(TARGETS ev
  EXPORT libevTargets
  ARCHIVE DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  LIBRARY DESTINATION "${CMAKE_INSTALL_LIBDIR}"
  RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}"
)
install(FILES ev.h ev++.h event.h
  DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}"
)
install(FILES ev.3
  DESTINATION "${CMAKE_INSTALL_MANDIR}/man3"
)
install(EXPORT libevTargets
  FILE libevTargets.cmake
  NAMESPACE libev::
  DESTINATION "${LIBEV_CMAKE_INSTALL_DIR}"
)
install(FILES
  "${CMAKE_CURRENT_BINARY_DIR}/libevConfig.cmake"
  "${CMAKE_CURRENT_BINARY_DIR}/libevConfigVersion.cmake"
  DESTINATION "${LIBEV_CMAKE_INSTALL_DIR}"
)

unset(_libev_saved_required_libraries)
unset(_libev_saved_required_flags)
unset(_libev_saved_required_includes)
