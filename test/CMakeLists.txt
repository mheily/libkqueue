#
# Copyright (c) 2011 Marius Zwicker <marius@mlba-team.de>
#
# Permission to use, copy, modify, and distribute this software for any
# purpose with or without fee is hereby granted, provided that the above
# copyright notice and this permission notice appear in all copies.
#
# THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES
# WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF
# MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR
# ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES
# WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN
# ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF
# OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
#
cmake_minimum_required(VERSION 3.7.2)

project(libkqueue-test LANGUAGES C)

#
# Per-filter test sources are only compiled when the matching
# filter is enabled in the build (LIBKQUEUE_HAVE_FILT_* is set in
# the parent CMakeLists).  When this file is invoked standalone
# (cd test && cmake .) it's the root project; default the gates
# to ON so the standalone build (which targets the host's native
# kqueue and ships every filter) still pulls in every filter
# test source.  In an add_subdirectory build the parent owns the
# gating and an unset variable means "filter not built" - don't
# clobber that.
#
if(CMAKE_PROJECT_NAME STREQUAL "libkqueue-test")
  foreach(_filt READ WRITE VNODE PROC TIMER SIGNAL USER LIBKQUEUE)
    if(NOT DEFINED LIBKQUEUE_HAVE_FILT_${_filt})
      set(LIBKQUEUE_HAVE_FILT_${_filt} 1)
    endif()
  endforeach()
endif()

set(LIBKQUEUE_TEST_SOURCES
    common.c
    kqueue.c
    main.c
    test.c
    threading.c)
if(LIBKQUEUE_HAVE_FILT_READ)
  list(APPEND LIBKQUEUE_TEST_SOURCES read.c)
endif()
if(LIBKQUEUE_HAVE_FILT_WRITE)
  list(APPEND LIBKQUEUE_TEST_SOURCES write.c)
endif()
if(LIBKQUEUE_HAVE_FILT_TIMER)
  list(APPEND LIBKQUEUE_TEST_SOURCES timer.c)
endif()
if(LIBKQUEUE_HAVE_FILT_USER)
  list(APPEND LIBKQUEUE_TEST_SOURCES user.c)
endif()
if(LIBKQUEUE_HAVE_FILT_VNODE)
  list(APPEND LIBKQUEUE_TEST_SOURCES vnode.c)
endif()
if(LIBKQUEUE_HAVE_FILT_PROC AND UNIX)
  list(APPEND LIBKQUEUE_TEST_SOURCES proc.c)
elseif(LIBKQUEUE_HAVE_FILT_PROC AND WIN32)
  # POSIX test/proc.c uses fork() / kill(SIGUSR1) / waitpid() heavily,
  # none of which port cleanly.  test/proc_win32.c is a slimmer
  # parallel that exercises the same NOTE_EXIT delivery + already-
  # exited paths via CreateProcess.
  list(APPEND LIBKQUEUE_TEST_SOURCES proc_win32.c)
endif()
if(LIBKQUEUE_HAVE_FILT_SIGNAL AND UNIX)
  list(APPEND LIBKQUEUE_TEST_SOURCES signal.c)
elseif(LIBKQUEUE_HAVE_FILT_SIGNAL AND WIN32)
  list(APPEND LIBKQUEUE_TEST_SOURCES signal_win32.c)
endif()
if(LIBKQUEUE_HAVE_FILT_LIBKQUEUE)
  list(APPEND LIBKQUEUE_TEST_SOURCES libkqueue.c)
endif()
# vnode.c builds on Windows but always-listed above; nothing extra needed.

configure_file(${CMAKE_CURRENT_SOURCE_DIR}/config.h.in
               ${CMAKE_CURRENT_BINARY_DIR}/config.h)

add_executable(libkqueue-test ${LIBKQUEUE_TEST_SOURCES})
target_include_directories(libkqueue-test
                           PRIVATE
                             "${CMAKE_SOURCE_DIR}"
                             "${CMAKE_SOURCE_DIR}/include"
                             "${CMAKE_BINARY_DIR}/include")
if(NOT "${CMAKE_SYSTEM_NAME}" MATCHES "(Solaris|SunOS)" AND
   NOT "${LIBKQUEUE_BACKEND_RESOLVED}" STREQUAL "posix")
  # Backends that drop the kq mutex across kevent_wait can be exercised
  # by the cross-thread EVFILT_USER trigger test.  Solaris doesn't
  # currently opt into KEVENT_WAIT_DROP_LOCK (would need a UAF-safe
  # portev_user wrapper or non-coalescing dispatcher signal); the
  # POSIX backend's pselect dispatcher holds the kq lock too, so the
  # cross-thread NOTE_TRIGGER doesn't deliver until the waiter's
  # timeout expires.  Skip both.
  target_compile_definitions(libkqueue-test PRIVATE TEST_DROP_LOCK_WAKE)
endif()

# Tell the test sources which backend libkqueue was built against, so
# they can gate out tests that exercise behaviour the backend doesn't
# implement yet (e.g. signal_multi_kqueue on the POSIX backend, where
# the dispatcher doesn't fan out to multiple kqueues).
if(LIBKQUEUE_BACKEND_RESOLVED)
  string(TOUPPER "${LIBKQUEUE_BACKEND_RESOLVED}" _backend_upper)
  target_compile_definitions(libkqueue-test PRIVATE
      LIBKQUEUE_BACKEND_${_backend_upper}=1)
  unset(_backend_upper)
endif()

if("${CMAKE_SYSTEM_NAME}" MATCHES "(Solaris|SunOS)")
  # Solaris/illumos ships sigwait() with both the historical 1-arg
  # signature (default) and the 2-arg POSIX one (gated behind
  # _POSIX_PTHREAD_SEMANTICS or __EXTENSIONS__).  Same applies to
  # several other thread/signal calls.  Enable the POSIX namespace
  # so the tests get the standard signatures.
  target_compile_definitions(libkqueue-test
                             PRIVATE
                               __EXTENSIONS__
                               _POSIX_PTHREAD_SEMANTICS)
  # BSD socket symbols (socket, bind, recv, send, accept, listen,
  # connect, shutdown, getsockname, setsockopt, socketpair) live in
  # libsocket and libnsl on Solaris/illumos, not libc.
  target_link_libraries(libkqueue-test PRIVATE socket nsl)
endif()

if(WIN32)
  target_compile_definitions(libkqueue-test
                             PRIVATE
                               _CRT_SECURE_NO_WARNINGS
                               _CRT_NONSTDC_NO_WARNINGS
                               _WINSOCK_DEPRECATED_NO_WARNINGS)
  if(CMAKE_C_COMPILER_ID MATCHES Clang)
    target_compile_options(libkqueue-test PRIVATE -Wno-unused-variable)
  endif()
elseif(UNIX)
  target_link_libraries(libkqueue-test PRIVATE -rdynamic)
endif()

#
# Don't link against -lkqueue on native-kqueue platforms (macOS, FreeBSD,
# OpenBSD, NetBSD).  When we explicitly built the libkqueue POSIX backend on
# those hosts, the tests must exercise our library, not the native one.
# ${LIBKQUEUE_BACKEND_RESOLVED} is inherited from the parent CMakeLists.
#
# On FreeBSD and OpenBSD pthread is a separate library (not in libc), so the
# threading tests still need an explicit link; macOS pulls pthread in via
# libSystem.
#
set(_test_use_libkqueue ON)
if("${CMAKE_SYSTEM_NAME}" MATCHES "(Darwin|DragonFly|FreeBSD|OpenBSD|NetBSD)" AND
   NOT "${LIBKQUEUE_BACKEND_RESOLVED}" STREQUAL "posix")
  set(_test_use_libkqueue OFF)
endif()

if(_test_use_libkqueue)
  if(TARGET kqueue)
    set(_test_kqueue_target kqueue)
  elseif(TARGET kqueue_static)
    set(_test_kqueue_target kqueue_static)
  else()
    message(FATAL_ERROR "Tests require either ENABLE_SHARED or ENABLE_STATIC")
  endif()
  target_link_libraries(libkqueue-test
                        PRIVATE
                        ${_test_kqueue_target}
                        Threads::Threads)
elseif("${CMAKE_SYSTEM_NAME}" MATCHES "(DragonFly|FreeBSD|OpenBSD|NetBSD)")
  set(CMAKE_THREAD_PREFER_PTHREAD TRUE)
  set(THREADS_PREFER_PTHREAD_FLAG TRUE)
  find_package(Threads REQUIRED)
  target_link_libraries(libkqueue-test PRIVATE Threads::Threads)
endif()

if(WIN32)
  target_link_libraries(libkqueue-test
                        PRIVATE
                          ws2_32)
endif()

add_test(NAME libkqueue-test
         COMMAND libkqueue-test)

