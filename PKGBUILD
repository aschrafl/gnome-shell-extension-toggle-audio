pkgname=gnome-shell-extension-toggle-audio
_pkgname=toggleAudio-blackeyeprojects.de
pkgver=1.2
pkgrel=1
pkgdesc="Toggles between 2 pre-defined audio sources, labeled as 'headphone' and 'speaker'."
arch=('any')
url="https://github.com/Blackstareye/toggleAudio-blackeyeprojects.de"
license=('GPL')
depends=('gnome-shell')
makedepends=('glib2')
source=("${url}/archive/refs/tags/v${pkgver}.tar.gz"
        "gnome-50.1.patch")
sha256sums=('8304c034eb6ade65ed2815b05106a81e7ab1fe01de4930941bcf9c7632bcd46b'
            'SKIP')

prepare() {
    cd "${_pkgname}-${pkgver}"
    patch -Np1 -i "${srcdir}/gnome-50.1.patch"
}

build() {
    cd "${_pkgname}-${pkgver}"
    if [ -d schemas ]; then
        glib-compile-schemas schemas/
    fi
}

package() {
    cd "${_pkgname}-${pkgver}"
    
    _uuid="toggleAudio@blackeyeprojects.de"
    _extdir="${pkgdir}/usr/share/gnome-shell/extensions/${_uuid}"
    
    install -d "${_extdir}"
    
    cp -r * "${_extdir}/"
    
    # Remove development or unnecessary scripts from the installation directory
    rm -rf "${_extdir}/export" "${_extdir}/debugHelper" "${_extdir}/old" "${_extdir}/scripts"
}
