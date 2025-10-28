pkgname=drkonqi
pkgver=6.5.0
pkgrel=1
pkgdesc="The KDE crash handler"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'elfutils'
    'gcc-libs'
    'gdb'
    'glibc'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'ki18n'
    'kidletime'
    'kio'
    'kirigami'
    'kitemmodels'
    'knotifications'
    'kservice'
    'kstatusnotifieritem'
    'kwallet'
    'kwidgetsaddons'
    'kwindowsystem'
    'polkit-qt'
    'python'
    'python-psutil'
    'python-pygdbmi'
    'python-sentry_sdk'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'syntax-highlighting'
    'systemd-libs'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(3106a2b268f6718f36907d36faca25f11945839a16ff6b8b74a13cd708ef8cb1)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D WITH_PYTHON_VENDORING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
