# CMake build for xorgproto, coexisting alongside meson.build and Autotools.
#
# Targets:
#   xorgproto::xorgproto    INTERFACE target exposing all X.Org protocol headers (including generated X11/Xpoll.h)
#                           and target property XORGPROTO_INCLUDE_DIR for tools such as libX11's makekeys.
#
# Options:
#   XORGPROTO_LEGACY        Install legacy protocol headers and pkg-config files (default OFF, mirrors -Dlegacy)
#   XORGPROTO_INSTALL       Install headers, docs, pkg-config files, and CMake package
#                           (defaults to PROJECT_IS_TOP_LEVEL)

cmake_minimum_required(VERSION 3.27...4.3)

# Single source of truth for version: project() in meson.build.
file(READ "${CMAKE_CURRENT_LIST_DIR}/meson.build" _xorgproto_meson)
if(NOT _xorgproto_meson MATCHES "project\\([^)]*version[ \t]*:[ \t]*'([0-9]+\\.[0-9]+(\\.[0-9]+)?)'")
    message(FATAL_ERROR "Could not read xorgproto version from meson.build")
endif()
set(_xorgproto_version "${CMAKE_MATCH_1}")
unset(_xorgproto_meson)

project(xorgproto
    VERSION ${_xorgproto_version}
    DESCRIPTION "X Window System unified protocol definitions"
    HOMEPAGE_URL "https://gitlab.freedesktop.org/xorg/proto/xorgproto"
    LANGUAGES C)

include(CheckIncludeFile)
include(CheckStructHasMember)
include(CMakePackageConfigHelpers)
include(GNUInstallDirs)

option(XORGPROTO_LEGACY "Install legacy X.Org protocol headers and pkg-config files" OFF)
option(XORGPROTO_INSTALL "Install xorgproto headers, pkg-config files, and CMake package" ${PROJECT_IS_TOP_LEVEL})

# --- Generate X11/Xpoll.h (mirrors include/X11/meson.build) ----------------------------------------------------------

set(_xpoll_headers "")
foreach(_hdr IN ITEMS sys/param.h sys/types.h sys/time.h sys/select.h)
    string(MAKE_C_IDENTIFIER "XORGPROTO_HAVE_${_hdr}" _var)
    string(TOUPPER "${_var}" _var)
    check_include_file("${_hdr}" ${_var})
    if(${_var})
        list(APPEND _xpoll_headers "${_hdr}")
    endif()
endforeach()

check_struct_has_member("fd_set" "fds_bits" "${_xpoll_headers}" XORGPROTO_FD_SET_HAS_FDS_BITS LANGUAGE C)
if(XORGPROTO_FD_SET_HAS_FDS_BITS)
    set(USE_FDS_BITS "fds_bits")
else()
    check_struct_has_member("fd_set" "__fds_bits" "${_xpoll_headers}" XORGPROTO_FD_SET_HAS___FDS_BITS LANGUAGE C)
    if(XORGPROTO_FD_SET_HAS___FDS_BITS)
        set(USE_FDS_BITS "__fds_bits")
    else()
        message(FATAL_ERROR "Could not determine fd_set bit-array member name (neither fds_bits nor __fds_bits)")
    endif()
endif()

configure_file(
    "${CMAKE_CURRENT_LIST_DIR}/include/X11/Xpoll.h.in"
    "${CMAKE_CURRENT_BINARY_DIR}/include/X11/Xpoll.h"
    @ONLY)

# --- Target ----------------------------------------------------------------------------------------------------------

add_library(xorgproto INTERFACE)
add_library(xorgproto::xorgproto ALIAS xorgproto)

target_include_directories(xorgproto INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>"
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")

set_target_properties(xorgproto PROPERTIES
    EXPORT_NAME xorgproto
    XORGPROTO_INCLUDE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/include"
    XORGPROTO_GENERATED_INCLUDE_DIR "${CMAKE_CURRENT_BINARY_DIR}/include")

# --- Install ---------------------------------------------------------------------------------------------------------

if(NOT XORGPROTO_INSTALL)
    return()
endif()

install(FILES
    include/X11/ap_keysym.h
    include/X11/DECkeysym.h
    include/X11/HPkeysym.h
    include/X11/keysymdef.h
    include/X11/keysym.h
    include/X11/Sunkeysym.h
    include/X11/Xalloca.h
    include/X11/Xarch.h
    include/X11/Xatom.h
    include/X11/Xdefs.h
    include/X11/XF86keysym.h
    include/X11/Xfuncs.h
    include/X11/Xfuncproto.h
    include/X11/X.h
    include/X11/Xmd.h
    include/X11/Xosdefs.h
    include/X11/Xos.h
    include/X11/Xos_r.h
    include/X11/Xproto.h
    include/X11/Xprotostr.h
    include/X11/Xthreads.h
    include/X11/Xw32defs.h
    include/X11/XWDFile.h
    include/X11/Xwindows.h
    include/X11/Xwinsock.h
    "${CMAKE_CURRENT_BINARY_DIR}/include/X11/Xpoll.h"
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/X11")

install(FILES
    include/X11/dri/xf86dri.h
    include/X11/dri/xf86driproto.h
    include/X11/dri/xf86dristr.h
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/X11/dri")

install(FILES
    include/X11/fonts/font.h
    include/X11/fonts/fontproto.h
    include/X11/fonts/fontstruct.h
    include/X11/fonts/FS.h
    include/X11/fonts/fsmasks.h
    include/X11/fonts/FSproto.h
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/X11/fonts")

install(FILES
    include/GL/glxint.h
    include/GL/glxmd.h
    include/GL/glxproto.h
    include/GL/glxtokens.h
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/GL")

install(FILES include/GL/internal/glcore.h
        DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/GL/internal")

set(_xorgproto_ext_headers
    include/X11/extensions/ag.h
    include/X11/extensions/agproto.h
    include/X11/extensions/applewmconst.h
    include/X11/extensions/applewmproto.h
    include/X11/extensions/bigreqsproto.h
    include/X11/extensions/bigreqstr.h
    include/X11/extensions/composite.h
    include/X11/extensions/compositeproto.h
    include/X11/extensions/cup.h
    include/X11/extensions/cupproto.h
    include/X11/extensions/damageproto.h
    include/X11/extensions/damagewire.h
    include/X11/extensions/dbe.h
    include/X11/extensions/dbeproto.h
    include/X11/extensions/dmx.h
    include/X11/extensions/dmxproto.h
    include/X11/extensions/dpmsconst.h
    include/X11/extensions/dpmsproto.h
    include/X11/extensions/dri2proto.h
    include/X11/extensions/dri2tokens.h
    include/X11/extensions/dri3proto.h
    include/X11/extensions/EVI.h
    include/X11/extensions/EVIproto.h
    include/X11/extensions/ge.h
    include/X11/extensions/geproto.h
    include/X11/extensions/lbx.h
    include/X11/extensions/lbxproto.h
    include/X11/extensions/mitmiscconst.h
    include/X11/extensions/mitmiscproto.h
    include/X11/extensions/multibufconst.h
    include/X11/extensions/multibufproto.h
    include/X11/extensions/panoramiXproto.h
    include/X11/extensions/presentproto.h
    include/X11/extensions/presenttokens.h
    include/X11/extensions/randr.h
    include/X11/extensions/randrproto.h
    include/X11/extensions/recordconst.h
    include/X11/extensions/recordproto.h
    include/X11/extensions/recordstr.h
    include/X11/extensions/render.h
    include/X11/extensions/renderproto.h
    include/X11/extensions/saver.h
    include/X11/extensions/saverproto.h
    include/X11/extensions/secur.h
    include/X11/extensions/securproto.h
    include/X11/extensions/shapeconst.h
    include/X11/extensions/shapeproto.h
    include/X11/extensions/shapestr.h
    include/X11/extensions/shm.h
    include/X11/extensions/shmproto.h
    include/X11/extensions/shmstr.h
    include/X11/extensions/syncconst.h
    include/X11/extensions/syncproto.h
    include/X11/extensions/syncstr.h
    include/X11/extensions/xcmiscproto.h
    include/X11/extensions/xcmiscstr.h
    include/X11/extensions/xf86bigfont.h
    include/X11/extensions/xf86bigfproto.h
    include/X11/extensions/xf86bigfstr.h
    include/X11/extensions/xf86dga1const.h
    include/X11/extensions/xf86dga1proto.h
    include/X11/extensions/xf86dga1str.h
    include/X11/extensions/xf86dgaconst.h
    include/X11/extensions/xf86dga.h
    include/X11/extensions/xf86dgaproto.h
    include/X11/extensions/xf86dgastr.h
    include/X11/extensions/xf86vm.h
    include/X11/extensions/xf86vmproto.h
    include/X11/extensions/xf86vmstr.h
    include/X11/extensions/xfixesproto.h
    include/X11/extensions/xfixeswire.h
    include/X11/extensions/XI2.h
    include/X11/extensions/XI2proto.h
    include/X11/extensions/XI.h
    include/X11/extensions/XIproto.h
    include/X11/extensions/XKB.h
    include/X11/extensions/XKBproto.h
    include/X11/extensions/XKBsrv.h
    include/X11/extensions/XKBstr.h
    include/X11/extensions/XResproto.h
    include/X11/extensions/xtestconst.h
    include/X11/extensions/xtestext1const.h
    include/X11/extensions/xtestext1proto.h
    include/X11/extensions/xtestproto.h
    include/X11/extensions/Xv.h
    include/X11/extensions/XvMC.h
    include/X11/extensions/XvMCproto.h
    include/X11/extensions/Xvproto.h
    include/X11/extensions/xwaylandproto.h)

if(XORGPROTO_LEGACY)
    list(APPEND _xorgproto_ext_headers
        include/X11/extensions/evieproto.h
        include/X11/extensions/fontcache.h
        include/X11/extensions/fontcacheP.h
        include/X11/extensions/fontcachstr.h
        include/X11/extensions/lgewire.h
        include/X11/extensions/Print.h
        include/X11/extensions/Printstr.h
        include/X11/extensions/vldXvMC.h
        include/X11/extensions/windowswm.h
        include/X11/extensions/windowswmstr.h
        include/X11/extensions/xcalibrateproto.h
        include/X11/extensions/xcalibratewire.h
        include/X11/extensions/xtrapbits.h
        include/X11/extensions/xtrapddmi.h
        include/X11/extensions/xtrapdi.h
        include/X11/extensions/xtrapemacros.h
        include/X11/extensions/xtraplib.h
        include/X11/extensions/xtraplibp.h
        include/X11/extensions/xtrapproto.h
        include/X11/extensions/Xeviestr.h
        include/X11/extensions/xf86misc.h
        include/X11/extensions/xf86mscstr.h
        include/X11/extensions/xf86rush.h
        include/X11/extensions/xf86rushstr.h
        include/X11/extensions/XKBgeom.h)
    install(FILES include/X11/PM/PM.h include/X11/PM/PMproto.h
            DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/X11/PM")
endif()

install(FILES ${_xorgproto_ext_headers}
        DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/X11/extensions")

# pkg-config files (mirrors meson.build)
set(_xorgproto_pcs
    applewmproto bigreqsproto compositeproto damageproto dmxproto dpmsproto
    dri2proto dri3proto fixesproto fontsproto glproto inputproto kbproto
    presentproto randrproto recordproto renderproto resourceproto scrnsaverproto
    videoproto xcmiscproto xextproto xf86bigfontproto xf86dgaproto xf86driproto
    xf86vidmodeproto xineramaproto xproto xwaylandproto)
if(XORGPROTO_LEGACY)
    list(APPEND _xorgproto_pcs
        evieproto fontcacheproto lg3dproto printproto trapproto
        windowswmproto xcalibrateproto xf86miscproto xf86rushproto xproxymngproto)
endif()

block()
    set(prefix "${CMAKE_INSTALL_PREFIX}")
    if(IS_ABSOLUTE "${CMAKE_INSTALL_INCLUDEDIR}")
        set(includedir "${CMAKE_INSTALL_INCLUDEDIR}")
    else()
        set(includedir "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
    endif()
    foreach(_pc IN LISTS _xorgproto_pcs)
        configure_file("${CMAKE_CURRENT_LIST_DIR}/${_pc}.pc.in"
                       "${CMAKE_CURRENT_BINARY_DIR}/pkgconfig/${_pc}.pc"
                       @ONLY)
        install(FILES "${CMAKE_CURRENT_BINARY_DIR}/pkgconfig/${_pc}.pc"
                DESTINATION "${CMAKE_INSTALL_DATADIR}/pkgconfig")
    endforeach()
endblock()

# CMake package config
set(_xorgproto_package_dir "${CMAKE_INSTALL_LIBDIR}/cmake/xorgproto")
install(TARGETS xorgproto EXPORT xorgprotoTargets)
install(EXPORT xorgprotoTargets
        NAMESPACE xorgproto::
        DESTINATION "${_xorgproto_package_dir}")

configure_package_config_file(
    "${CMAKE_CURRENT_LIST_DIR}/cmake/xorgprotoConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/xorgprotoConfig.cmake"
    INSTALL_DESTINATION "${_xorgproto_package_dir}"
    PATH_VARS CMAKE_INSTALL_INCLUDEDIR)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/xorgprotoConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY AnyNewerVersion)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/xorgprotoConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/xorgprotoConfigVersion.cmake"
    DESTINATION "${_xorgproto_package_dir}")
