# SPDX-License-Identifier: MIT
#
# Copyright (c) 2026, Oracle and/or its affiliates.
#
# Permission is hereby granted, free of charge, to any person obtaining a
# copy of this software and associated documentation files (the "Software"),
# to deal in the Software without restriction, including without limitation
# the rights to use, copy, modify, merge, publish, distribute, sublicense,
# and/or sell copies of the Software, and to permit persons to whom the
# Software is furnished to do so, subject to the following conditions:
#
# The above copyright notice and this permission notice (including the next
# paragraph) shall be included in all copies or substantial portions of the
# Software.
#
# THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
# IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
# FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.  IN NO EVENT SHALL
# THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
# LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
# FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
# DEALINGS IN THE SOFTWARE.
#

project(
  'xauth',
  'c',
  version: '1.1.5',
  license: 'MIT-open-group',
  license_files: 'COPYING',
  meson_version: '>= 1.1.0',
)

conf = configuration_data()
package_string = ' '.join(meson.project_name(), meson.project_version())
conf.set_quoted('PACKAGE_STRING', package_string)
conf.set_quoted('PACKAGE_VERSION', meson.project_version())

cc = meson.get_compiler('c')

# Replaces AC_USE_SYSTEM_EXTENSIONS
if host_machine.system() == 'sunos'
    system_extensions = '-D__EXTENSIONS__'
elif host_machine.system() == 'netbsd'
    system_extensions = '-D_OPENBSD_SOURCE'
else
    system_extensions = '-D_GNU_SOURCE'
endif
add_project_arguments(system_extensions, language: ['c'])

# Replacement for XORG_DEFAULT_OPTIONS
if cc.has_argument('-fno-strict-aliasing')
  add_project_arguments('-fno-strict-aliasing', language: 'c')
endif

# Checks for header files.
conf.set('HAVE_NET_ERRNO_H', cc.check_header('net/errno.h') ? '1' : false,
  description: 'Define to 1 if you have the <net/errno.h> header file.')

# Checks for pkg-config packages
dep_libx11  = dependency('x11', required: true)
dep_libxau  = dependency('xau', required: true)
dep_libxext = dependency('xext', required: true)
dep_libxmuu = dependency('xmuu', required: true)
dep_xproto  = dependency('xproto', required: true, version: '>= 7.0.17')
dep_xtrans  = dependency('xtrans', required: true)
deps = [dep_libxext, dep_libxmuu, dep_libx11, dep_libxau, dep_xproto, dep_xtrans]

# Checks for library functions.
dep_libbsd = dependency('libbsd-overlay', required: false)
libs = []

prefix = []

headers_to_check = [
  'sys/types.h',
  'sys/socket.h',       # socket
  'netdb.h',            # gethostbyname, getaddrinfo, getnameinfo
  'netinet/in.h',       # inet_ntop
  'arpa/inet.h',        # inet_ntop
  'string.h',           # strlcpy
  'strings.h',          # strcasecmp
  'stdlib.h',           # reallocarray
]
foreach h: headers_to_check
  if cc.has_header(h, prefix: prefix)
    prefix += f'#include <@h@>'
  endif
endforeach

funcs_to_check_in_libs = {
# Replacement for library checks in XTRANS_TCP_FLAGS:
# SVR4 & Windows hide these in libraries other than libc
# Solaris merged into libc in 11.4, illumos hasn't yet
  'socket': ['socket', 'ws2_32'],
  'gethostbyname': ['nsl'],
  'getaddrinfo': [],
  'inet_ntop': [],

# Replacement for AC_CHECK_FUNCS call in XTRANS_CONNECTION_FLAGS:
  'strcasecmp': [],
  'strlcpy': ['bsd'],

# Checks for library functions specific to xauth
  'reallocarray': ['bsd'],
}

# Replacement for AC_SEARCH_LIBS
foreach f, libs_to_check: funcs_to_check_in_libs
  has_func = cc.has_function(f, args: system_extensions, prefix: prefix,
                             dependencies: libs)
  if not has_func
    foreach l:  libs_to_check
      if l == 'bsd'
        lib = dep_libbsd
      else
        lib = cc.find_library(l, required: false)
      endif
      if lib.found()
        has_func = cc.has_function(f, args: system_extensions, prefix: prefix,
                                   dependencies: [libs, lib])
        if has_func
          libs += lib
          break
        endif
      endif
    endforeach
  endif
  have_f_name = 'HAVE_' + f.to_upper().underscorify()
  conf.set(have_f_name, has_func ? '1' : false,
    description: f'Define to 1 if you have the \'@f@\' function.')
  set_variable(have_f_name, has_func)
endforeach

deps += libs

# Replacement for the rest of XTRANS_CONNECTION_FLAGS transport selection macro
# from xtrans.m4
# Needed to set *CONN defines for gethost.c & parsedpy.c
# TCPCONN   - TCP/IP connections (IPv4 or IPv6)
# UNIXCONN  - Unix domain sockets
# LOCALCONN - other local transports (named pipes, etc.)
enable_unixconn = get_option('unix-transport').disable_auto_if(host_machine.system() == 'windows').allowed()
conf.set(
  'UNIXCONN',
  enable_unixconn ? '1' : false,
  description: 'Support UNIX socket connections',
)
summary('unix-transport', enable_unixconn)

enable_tcpconn = get_option('tcp-transport').allowed()
conf.set(
  'TCPCONN',
  enable_tcpconn ? '1' : false,
  description: 'Support TCP socket connections',
)
summary('tcp-transport', enable_tcpconn)

enable_localconn = get_option('local-transport').disable_auto_if(host_machine.system() != 'sunos').allowed()
conf.set(
  'LOCALCONN',
  enable_localconn ? '1' : false,
  description: 'Support os-specific local connections',
)
summary('local-transport', enable_localconn)

enable_ipv6 = get_option('ipv6').disable_auto_if(not HAVE_GETADDRINFO).allowed()
conf.set(
  'IPv6',
  enable_ipv6 ? '1' : false,
  description: 'Support IPv6 for TCP connections',
)
summary('ipv6', enable_ipv6)

# 4.3BSD-Reno added a new member to struct sockaddr_in
conf.set(
  'BSD44SOCKETS',
  cc.has_member(
     'struct sockaddr_in', 'sin_len',
     args: system_extensions,
     prefix: ['#include <sys/types.h>', '#include <sys/socket.h>',
              '#include <netinet/in.h>'],
  )  ? '1' : false,
  description: 'Define to 1 if `struct sockaddr_in\' has a `sin_len\' member',
)
# POSIX.1g changed the type of pointer passed to getsockname/getpeername/etc.
# and added a type defined to be large enough to hold any sockaddr format.
conf.set(
  'HAVE_SOCKLEN_T',
  cc.has_type('socklen_t', args: system_extensions,
              prefix: '#include <sys/socket.h>') ? '1' : false,
  description: 'Define to 1 if the system has the type \'socklen_t\'.',
)
conf.set(
  'HAVE_STRUCT_SOCKADDR_STORAGE',
  cc.has_type('struct sockaddr_storage', args: system_extensions,
              prefix: '#include <sys/socket.h>')
    ? '1' : false,
    description:
      'Define to 1 if the system has the type \'struct sockaddr_storage\'.',
)

config_h = configure_file(output: 'config.h', configuration: conf)
add_project_arguments('-DHAVE_CONFIG_H', language: ['c'])

xauth_sources =	[
  config_h,
  'gethost.c',
  'parsedpy.c',
  'process.c',
  'xauth.c',
  'xauth.h',
]

executable(
  'xauth',
  xauth_sources,
  dependencies: deps,
  install: true,
)

# Man page
prog_sed = find_program('sed')

custom_target(
  'xauth.man',
  input: 'man/xauth.man',
  output: 'xauth.1',
  command: [
    prog_sed,
    '-e', f's/__xorgversion__/"@package_string@" "X Version 11"/',
    '-e', 's/__appmansuffix__/1/g',
    '-e', 's/__libmansuffix__/3/g',
    '-e', 's/__miscmansuffix__/7/g',
    '@INPUT@',
  ],
  capture: true,
  install: true,
  install_dir: get_option('mandir') / 'man1',
  install_tag: 'man',
)

subdir('tests')
