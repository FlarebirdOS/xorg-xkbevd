pkgname=xorg-xkbevd
pkgver=1.1.6
pkgrel=1
pkgdesc="XKB event daemon"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('LicenseRef-xkbevd')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
    'libxkbfile'
)
makedepends=('xorg-util-macros')
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(d9b401f84cf8568342ff63b1ffc6aecd3877579256d89fe6408645e2741b073e)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
