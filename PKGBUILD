pkgname=squashfuse
pkgver=0.6.1
pkgrel=1
pkgdesc="FUSE filesystem to mount squashfs archives"
arch=('x86_64')
url="https://github.com/vasi/squashfuse"
license=('LicenseRef-squashfuse')
depends=(
    'fuse'
    'glibc'
    'lz4'
    'zlib'
    'zstd'
    'xz'
)
makedepends=('git')
source=(git+ssh://git@github.com/vasi/squashfuse#tag=${pkgver})
sha256sums=(7949d6bf8b603a3206b6fa8b6aed20265e1c695ff2d09fe3f434e2e86a307df8)

prepare() {
    cd ${pkgname}

    autoreconf -vif
}

build() {
    cd ${pkgname}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install

    # install missing headers
    install -Dm644 *.h -t ${pkgdir}/usr/include/squashfuse
}
