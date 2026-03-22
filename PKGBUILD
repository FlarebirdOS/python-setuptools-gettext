pkgname=python-setuptools-gettext
pkgver=0.1.16
pkgrel=1
pkgdesc="Setuptools plugin for building .mo files"
arch=('x86_64')
url="https://github.com/breezy-team/setuptools-gettext"
license=('GPL-2.0-or-later')
depends=(
    'python'
    'python-setuptools'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-wheel'
)
source=(https://github.com/breezy-team/setuptools-gettext/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(c2fce2534e34405b48b022e9868ed8d94aa08dd313a55f66c48abf71cd84b15c)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
