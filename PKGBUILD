pkgname=(
  mesa
  opencl-mesa
  vulkan-asahi
  vulkan-dzn
  vulkan-freedreno
  vulkan-gfxstream
  vulkan-intel
  vulkan-nouveau
  vulkan-radeon
  vulkan-swrast
  vulkan-virtio
  vulkan-mesa-layers
)
pkgbase=mesa
pkgver=25.2.2
pkgrel=1
pkgdesc="Open-source OpenGL drivers"
arch=('x86_64')
url="https://www.mesa3d.org/"
license=("MIT AND BSD-3-Clause AND SGI-B-2.0")
makedepends=(
  'clang'
  'directx-headers'
  'expat'
  'gcc-libs'
  'glibc'
  'libdrm'
  'libelf'
  'libglvnd'
  'libpng'
  'libva'
  'libvdpau'
  'libx11'
  'libxcb'
  'libxext'
  'libxml2'
  'libxrandr'
  'libxshmfence'
  'libxxf86vm'
  'llvm'
  'llvm-libs'
  'lm-sensors'
  'rust'
  'spirv-llvm-translator'
  'spirv-tools'
  'systemd-libs'
  'vulkan-loader'
  'wayland'
  'xcb-util-keysyms'
  'zlib'
  'zstd'

  # shared between mesa and lib32-mesa
  'cbindgen'
  'clang'
  'cmake'
  'elfutils'
  'glslang'
  'libclc'
  'meson'
  'python-mako'
  'python-packaging'
  'python-ply'
  'python-pyyaml'
  'rust-bindgen'
  'wayland-protocols'
  'xorgproto'

  # mesa-only deps
  'valgrind'
)
options=('!lto')
source=(https://mesa.freedesktop.org/archive/${pkgbase}-${pkgver}.tar.xz
    0001-Revert-virgl-Avoid-possible-double-free-when-destroy.patch)
sha256sums=(43d7abcd4aa8049d8fd75538344a374104765e81e17b4a6314cee2c0160e4412
    d917b24fcbc00776cb2b24aae2030f1cc456c6d3885392530ee508d108097aa8)

prepare() {
    cd ${pkgbase}-${pkgver}

    patch -Np1 -i ${srcdir}/0001-Revert-virgl-Avoid-possible-double-free-when-destroy.patch

    echo "${pkgver}-${pkgrel}" > VERSION
}

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -D android-libbacktrace=disabled
        -D b_ndebug=true
        -D gallium-drivers=r300,r600,radeonsi,nouveau,virgl,svga,llvmpipe,softpipe,iris,crocus,i915,zink,d3d12,asahi,freedreno
        -D gallium-extra-hud=true
        -D gallium-mediafoundation=disabled
        -D gallium-rusticl=true
        -D gles1=disabled
        -D html-docs=disabled
        -D intel-rt=enabled
        -D libunwind=disabled
        -D microsoft-clc=disabled
        -D sysprof=false
        -D valgrind=enabled
        -D video-codecs=all
        -D vulkan-drivers=amd,gfxstream,intel,intel_hasvk,nouveau,swrast,virtio,microsoft-experimental,asahi,freedreno
        -D vulkan-layers=device-select,intel-nullhw,overlay,screenshot,vram-report-limit
    )

    # Build only minimal debug info to reduce size
    CFLAGS+=" -g1"
    CXXFLAGS+=" -g1"

    # Inject subproject packages
    export MESON_PACKAGE_CACHE_DIR=${srcdir}

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_mesa() {
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libelf'
        'libglvnd'
        'libx11'
        'libxcb'
        'libxext'
        'libxshmfence'
        'libxxf86vm'
        'llvm-libs'
        'lm-sensors'
        'spirv-tools'
        'wayland'
        'zlib'
        'zstd'
    )

    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir} --no-rebuild

    _pick opencl ${pkgdir}/usr/lib64/libRusticlOpenCL*
    _pick opencl ${pkgdir}/etc/OpenCL/vendors/rusticl.icd

    _pick vkasahi ${pkgdir}/usr/share/vulkan/icd.d/asahi_icd.*.json
    _pick vkasahi ${pkgdir}/usr/lib64/libvulkan_asahi.so

    _pick vkd3d12 ${pkgdir}/usr/share/vulkan/icd.d/dzn_icd.*.json
    _pick vkd3d12 ${pkgdir}/usr/lib64/libvulkan_dzn.so
    _pick vkd3d12 ${pkgdir}/usr/lib64/libspirv_to_dxil.*
    _pick vkd3d12 ${pkgdir}/usr/bin/spirv2dxil

    _pick vkfdreno ${pkgdir}/usr/share/vulkan/icd.d/freedreno_icd.*.json
    _pick vkfdreno ${pkgdir}/usr/lib64/libvulkan_freedreno.so

    _pick vkgfxstr ${pkgdir}/usr/share/vulkan/icd.d/gfxstream_vk_icd.*.json
    _pick vkgfxstr ${pkgdir}/usr/lib64/libvulkan_gfxstream.so

    _pick vkintel ${pkgdir}/usr/share/vulkan/icd.d/intel{,_hasvk}_icd.*.json
    _pick vkintel ${pkgdir}/usr/lib64/libvulkan_intel{,_hasvk}.so

    _pick vknvidia ${pkgdir}/usr/share/vulkan/icd.d/nouveau_icd.*.json
    _pick vknvidia ${pkgdir}/usr/lib64/libvulkan_nouveau.so

    _pick vkradeon ${pkgdir}/usr/share/vulkan/icd.d/radeon_icd.*.json
    _pick vkradeon ${pkgdir}/usr/lib64/libvulkan_radeon.so
    _pick vkradeon ${pkgdir}/usr/share/drirc.d/00-radv-defaults.conf

    _pick vkswrast ${pkgdir}/usr/share/vulkan/icd.d/lvp_icd.*.json
    _pick vkswrast ${pkgdir}/usr/lib64/libvulkan_lvp.so

    _pick vkvirtio ${pkgdir}/usr/share/vulkan/icd.d/virtio_icd.*.json
    _pick vkvirtio ${pkgdir}/usr/lib64/libvulkan_virtio.so

    _pick vklayer ${pkgdir}/usr/lib64/libVkLayer_*.so
    _pick vklayer ${pkgdir}/usr/bin/mesa-*-control.py
    _pick vklayer ${pkgdir}/usr/share/vulkan/{ex,im}plicit_layer.d

    # indirect rendering
    ln -sr ${pkgdir}/usr/lib64/libGLX_{mesa,indirect}.so.0
}

package_opencl-mesa() {
    pkgdesc="Open-source OpenCL drivers"
    depends=(
        'clang'
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libelf'
        'llvm-libs'
        'spirv-llvm-translator'
        'spirv-tools'
        'zlib'
        'zstd'

        'libclc' # For /usr/share/clc/
    )

    mv opencl/* ${pkgdir}
}

package_vulkan-asahi() {
  pkgdesc="Open-source Vulkan driver for Apple GPUs"
  depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vkasahi/* ${pkgdir}
}

package_vulkan-dzn() {
    pkgdesc="Open-source Vulkan driver for D3D12"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vkd3d12/* ${pkgdir}
}

package_vulkan-freedreno() {
    pkgdesc="Open-source Vulkan driver for Adreno GPUs"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vkfdreno/* ${pkgdir}
}

package_vulkan-gfxstream() {
    pkgdesc="Open-source Vulkan driver for Graphics Streaming Kit"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
    )

    mv vkgfxstr/* ${pkgdir}
}

package_vulkan-intel() {
    pkgdesc="Open-source Vulkan driver for Intel GPUs"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vkintel/* ${pkgdir}
}

package_vulkan-nouveau() {
    pkgdesc="Open-source Vulkan driver for Nvidia GPUs"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vknvidia/* ${pkgdir}
}

package_vulkan-radeon() {
    pkgdesc="Open-source Vulkan driver for AMD GPUs"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libelf'
        'libx11'
        'libxcb'
        'libxshmfence'
        'llvm-libs'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vkradeon/* ${pkgdir}
}

package_vulkan-swrast() {
    pkgdesc="Open-source Vulkan driver for CPUs (Software Rasterizer)"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'llvm-libs'
        'spirv-tools'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

  mv vkswrast/* ${pkgdir}
}

package_vulkan-virtio() {
    pkgdesc="Open-source Vulkan driver for Virtio-GPU (Venus)"
    depends=(
        'expat'
        'gcc-libs'
        'glibc'
        'libdrm'
        'libx11'
        'libxcb'
        'libxshmfence'
        'systemd-libs'
        'vulkan-loader'
        'wayland'
        'xcb-util-keysyms'
        'zlib'
        'zstd'
    )

    mv vkvirtio/* ${pkgdir}
}

package_vulkan-mesa-layers() {
    pkgdesc="Mesa's Vulkan layers"
    depends=(
        'gcc-libs'
        'glibc'
        'libdrm'
        'libpng'
        'libxcb'
        'wayland'
        'python'
    )

    mv vklayer/* ${pkgdir}
}



