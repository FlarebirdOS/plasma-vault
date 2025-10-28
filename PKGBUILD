pkgname=plasma-vault
pkgver=6.5.0
pkgrel=1
pkgdesc="Plasma applet and services for creating encrypted vaults"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'fuse'
    'gcc-libs'
    'glibc'
    'gocryptfs'
    'kconfig'
    'kcoreaddons'
    'kdbusaddons'
    'ki18n'
    'kio'
    'kirigami'
    'kitemmodels'
    'kservice'
    'kwidgetsaddons'
    'libksysguard'
    'libplasma'
    'networkmanager-qt'
    'plasma-activities'
    'plasma-workspace'
    'qt6-qtbase'
    'qt6-qtdeclarative'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(ba691af0a6a8b0e999607d9424ebba4d50ca4304a0713037ca9c217fd3ab4894)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
