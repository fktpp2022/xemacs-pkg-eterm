# eterm - Terminal emulation.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-eterm VERSION 1.20 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_eterm "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME eterm
  VERSION 1.20
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES xemacs-base
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    term.elc tgud.elc tshell.elc

  DATA_FILES etc/e/README etc/e/emancs etc/e/emancs.ti etc/e/eterm etc/e/eterm.ti
  DATA_DEST "e"

  EXTRA_SOURCES QUESTIONS README.term TODO.term

  EXPLICIT_DOCS term.texi
)
