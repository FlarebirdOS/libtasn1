pkgname=libtasn1
pkgver=4.20.0
pkgrel=1
pkgdesc="The ASN.1 library used in GNUTLS"
arch=('x86_64')
url="https://www.gnu.org/software/libtasn1/"
license=(
    'GPL-3.0-or-later'
    'LGPL-2.1-or-later'
    'GFDL-1.3-or-later'
)
depends=('glibc')
source=(https://ftp.gnu.org/gnu/${pkgname}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(92e0e3bd4c02d4aeee76036b2ddd83f0c732ba4cda5cb71d583272b23587a76c)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    CODE_COVERAGE_LDFLAGS=${LDFLAGS} make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    make -C doc/reference DESTDIR=${pkgdir} install-data-local
}
