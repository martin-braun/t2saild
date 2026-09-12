# Maintainer: Martin Braun <martin-braun@w9mail.com>
pkgname=t2saild
pkgver=0.1.2
pkgrel=1
pkgdesc="Shell daemon for T2 Mac battery sail control with OpenRC service definition"
arch=('x86_64')
url='https://github.com/martin-braun/t2saild'
license=('GPL3')
depends=('linux-t2' 'findutils' 'util-linux' 'cpupower')
source=('t2saild' 't2saild.initd' 't2saild.confd' 'Makefile')
sha256sums=('fb5d8944854d5418573dbb9ef4353b645a321e7345b27d9dde8c939ba0b73620'
            '93d0af471ca3fe59020e92c8d396f4099d4f9cdf1a520108d4396eea2e334c7d'
            'ff83ed04732db0c535bd92fc7b709c7b62e911716fff0bcf6d49e5ff89d338fa'
            '5e54861c28779de1e6f24a023a847f29830f7bb15287b92fcb91834fb44a01da')
backup=('etc/conf.d/t2saild')

package() {
    make DESTDIR="$pkgdir" install
}
