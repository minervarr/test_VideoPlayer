# glue/linux: WORKING COPY of the Linux (Wayland) glue of the Vulkan canvas engine.
#
# This is NOT part of the essential repository (src_VkCanvasLbLaw): per-platform window/input/surface
# code is glue. The recipe that explains it lives in doc_VkCanvasLbLaw/recipes/RECIPE_LINUX_WAYLAND.tex;
# an application copies this directory into its own Linux platform repository (or points
# VK_CANVAS_GLUE_DIR at it while developing) and adds it AFTER the engine and app_shell:
#
#   add_subdirectory(<src_VkCanvasLbLaw>)                      # vk_canvas_engine, vk_canvas_text, ...
#   add_subdirectory(<src_VkCanvasLbLaw>/app_shell app_shell)  # app_shell (portable)
#   add_subdirectory(<glue>/linux linux)                       # vk_canvas_wayland, app_shell_wayland
#
# Targets: vk_canvas_wayland (window, input, surface), app_shell_wayland (the Host implementation),
# idle_sample (reference app measuring idle cost).
#
# platform/linux — raw-Wayland desktop backend, built as the static library
# `vk_canvas_wayland`. Unlike the Win32 backend (a single .cc consumers
# compile directly), this is a library because the xdg-shell protocol glue is
# GENERATED at build time by wayland-scanner from the system wayland-protocols
# XML — still the raw protocol, just its C marshalling stubs.
#
# Consumers: add_subdirectory this AFTER vk_canvas core (the lib links
# vk_canvas_engine) and link `vk_canvas_wayland`. Dependencies are the Wayland
# equivalents of user32.dll — no toolkits:
#   wayland-client   wire-protocol marshalling
#   wayland-cursor   cursor-theme loader (part of the wayland package)
#   xkbcommon        keymap interpretation (what TranslateMessage did on Win32)

find_library(VCE_WAYLAND_CLIENT_LIB NAMES wayland-client REQUIRED)
find_library(VCE_WAYLAND_CURSOR_LIB NAMES wayland-cursor REQUIRED)
find_library(VCE_XKBCOMMON_LIB      NAMES xkbcommon      REQUIRED)
find_path(VCE_WAYLAND_INCLUDE_DIR NAMES wayland-client.h REQUIRED)

find_program(VCE_WAYLAND_SCANNER wayland-scanner REQUIRED)
# pkg-config's `pkgdatadir` for wayland-protocols, without pkg-config: the dir
# is wherever the XML we generate from lives. find_path returns the prefix
# containing the relative name, i.e. <prefix>/stable/xdg-shell/xdg-shell.xml.
find_path(VCE_WAYLAND_PROTOCOLS
    NAMES stable/xdg-shell/xdg-shell.xml
    PATHS /usr/share/wayland-protocols /usr/local/share/wayland-protocols
    DOC "wayland-protocols datadir (what `pkg-config --variable=pkgdatadir wayland-protocols` gave)")
set(_gen_dir ${CMAKE_CURRENT_BINARY_DIR}/protocols)

# Every protocol we bind is generated the same way: a client header + the
# marshalling stubs, both from the system XML. Adding one is a single call.
#   xdg-shell     — the window itself (stable)
#   idle-inhibit  — "don't blank the screen while this surface is up", for
#                   fullscreen art (unstable v1; the only version that exists)
function(vce_wayland_protocol name xml)
    add_custom_command(
        OUTPUT ${_gen_dir}/${name}-client-protocol.h
        COMMAND ${CMAKE_COMMAND} -E make_directory ${_gen_dir}
        COMMAND ${VCE_WAYLAND_SCANNER} client-header ${xml}
                ${_gen_dir}/${name}-client-protocol.h
        DEPENDS ${xml}
        COMMENT "wayland-scanner: ${name} client header")
    add_custom_command(
        OUTPUT ${_gen_dir}/${name}-protocol.c
        COMMAND ${CMAKE_COMMAND} -E make_directory ${_gen_dir}
        COMMAND ${VCE_WAYLAND_SCANNER} private-code ${xml}
                ${_gen_dir}/${name}-protocol.c
        DEPENDS ${xml}
        COMMENT "wayland-scanner: ${name} marshalling stubs")
    # The generated .c includes the generated header.
    set_source_files_properties(${_gen_dir}/${name}-protocol.c PROPERTIES
        OBJECT_DEPENDS ${_gen_dir}/${name}-client-protocol.h)
endfunction()

vce_wayland_protocol(xdg-shell
    ${VCE_WAYLAND_PROTOCOLS}/stable/xdg-shell/xdg-shell.xml)
vce_wayland_protocol(idle-inhibit-unstable-v1
    ${VCE_WAYLAND_PROTOCOLS}/unstable/idle-inhibit/idle-inhibit-unstable-v1.xml)
vce_wayland_protocol(keyboard-shortcuts-inhibit-unstable-v1
    ${VCE_WAYLAND_PROTOCOLS}/unstable/keyboard-shortcuts-inhibit/keyboard-shortcuts-inhibit-unstable-v1.xml)

add_library(vk_canvas_wayland STATIC
    wayland_platform.cc
    wayland_display.cc
    wayland_input.cc
    wayland_window.cc
    ${_gen_dir}/xdg-shell-protocol.c
    ${_gen_dir}/idle-inhibit-unstable-v1-protocol.c
    ${_gen_dir}/keyboard-shortcuts-inhibit-unstable-v1-protocol.c
)
target_sources(vk_canvas_wayland PRIVATE
    ${_gen_dir}/xdg-shell-client-protocol.h
    ${_gen_dir}/idle-inhibit-unstable-v1-client-protocol.h
    ${_gen_dir}/keyboard-shortcuts-inhibit-unstable-v1-client-protocol.h)

target_include_directories(vk_canvas_wayland
    PUBLIC  ${CMAKE_CURRENT_SOURCE_DIR} ${VCE_WAYLAND_INCLUDE_DIR}
    PRIVATE ${_gen_dir})

# PUBLIC: the headers consumers include (<wayland-client.h> via
# wayland_display.hh) and the link libs both propagate.
target_link_libraries(vk_canvas_wayland
    PUBLIC vk_canvas_engine
           ${VCE_WAYLAND_CLIENT_LIB}
           ${VCE_WAYLAND_CURSOR_LIB}
           ${VCE_XKBCOMMON_LIB})

# ── app_shell Host for Wayland (was app_shell/os/wayland_host.cc, target app_shell_wayland) ──────────────
if(NOT VK_CANVAS_DIR)
    set(VK_CANVAS_DIR ${CMAKE_CURRENT_LIST_DIR}/../../../src_VkCanvasLbLaw CACHE PATH
        "src_VkCanvasLbLaw source root")
endif()
if(TARGET app_shell)
    add_library(app_shell_wayland STATIC wayland_host.cc)
    target_link_libraries(app_shell_wayland PUBLIC app_shell)
    # wayland_host.cc includes file_byte_reader.hh (app_shell/os, desktop asset reader) and the
    # backend headers of this directory.
    target_include_directories(app_shell_wayland PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}
        ${VK_CANVAS_DIR}/app_shell/os)

    # Reference sample for the on-demand frame contract: a complete Wayland app (Host +
    # FrameScheduler + Renderer) used to measure idle cost (doc_VkCanvasLbLaw PERFORMANCE.md).
    # It sits beside <build>/assets so FileAssetReader finds the shaders.
    if(TARGET vk_canvas_engine)
        add_executable(idle_sample idle_sample.cc)
        target_link_libraries(idle_sample PRIVATE app_shell app_shell_wayland
            vk_canvas_wayland vk_canvas_engine)
        set_target_properties(idle_sample PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
        if(TARGET compile_canvas_shaders)
            add_dependencies(idle_sample compile_canvas_shaders compile_canvas_compute_shaders)
        endif()
    endif()
endif()
