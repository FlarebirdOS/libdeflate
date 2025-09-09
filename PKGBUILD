pkgname=libdeflate
pkgver=1.24
pkgrel=1
pkgdesc="Heavily optimized library for DEFLATE/zlib/gzip compression and decompression"
arch=('x86_64')
url="https://github.com/ebiggers/libdeflate"
license=('MIT')
depends=('glibc')
makedepends=(
    'cmake'
    'ninja'
)
source=(https://github.com/ebiggers/libdeflate/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(a0dda1c4b804742066db07b9510876edd09cc0ca06cdc32c5dfe1b2016a26463)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D LIBDEFLATE_BUILD_STATIC_LIB=OFF
        -D LIBDEFLATE_BUILD_TESTS=ON
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
