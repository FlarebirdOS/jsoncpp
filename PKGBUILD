pkgname=jsoncpp
pkgver=1.9.6
pkgrel=1
pkgdesc="C++ library for interacting with JSON"
arch=('x86_64')
url="https://github.com/open-source-parsers/jsoncpp"
license=(
    'MIT'
    'custom:Public_Domain'
)
depends=('gcc-libs')
makedepends=(
    'meson'
    'python'
)
source=(https://github.com/open-source-parsers/jsoncpp/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2)

prepare() {
    cd ${pkgname}-${pkgver}

    echo "${pkgver}" > version
}

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        --default-library
        shared
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}


}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}

    # Remove broken cmake config https://github.com/open-source-parsers/jsoncpp/issues/1568
    rm -r ${pkgdir}/usr/lib64/cmake
}
