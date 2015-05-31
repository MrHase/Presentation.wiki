### Building poppler-qt5 on OSX with homebrew

To be able to build ''Presentation'', we need QT5 and Poppler to render PDF-Pages properly. 
In order to get things done under OSX, we need to build Poppler and it's wrapper for QT5.
The easiest way is to use the package manager homebrew for OSX. 

These are the instructions:
* Install homebrew by: 
```bash 
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
```
* Install qt5 with homebrew: 
```bash
brew install qt5
```
* THIS IS OLD AND NEEDS TO BE CLEANED IN THE FUTURE
 Install poppler with qt5 support. This is the tricky part, cause we need to change the recipe that is used by homebrew to install poppler. 
  * Edit the recipe with: 
  ```bash 
  brew edit poppler
  ```
  * Add the following lines to the script in the corresponding areas:
  ```ruby
   ...
   option 'with-qt5', 'BUild qt5 backend'
   ...
   depends_on 'qt5' if build.with? 'qt5'
   ...
   if build.with? 'qt5'
       ENV['POPPLER_QT5_CFLAGS'] = `#{HOMEBREW_PREFIX}/bin/pkg-config QtCore QtGui --libs`.chomp
       ENV.append 'LDFLAGS', "-Wl,-F#{HOMEBREW_PREFIX}/lib"
    end
   ...
   args << ( build.with?('qt5') ? '--enable-poppler-qt5' : '--disable-poppler-qt5' )
  ``` 

* Install poppler with qt5 support. This is the tricky part, cause we need to change the recipe that is used by homebrew to install poppler.
 * Edit the recipe with: 
  ```bash 
  brew edit poppler
  ```
 * Afterwards paste the following code to the recipe
```ruby
require 'formula'

class Poppler < Formula
  homepage 'http://poppler.freedesktop.org'
  url 'http://poppler.freedesktop.org/poppler-0.29.0.tar.xz'
  sha1 'ba3330ab884e6a139ca63dd84d0c1c676f545b5e'

  bottle do
    sha1 "b83e3b7fe032d69343367ceb481a0387e447e565" => :yosemite
    sha1 "c1693c4f5dddc088b6ea53640610918416d7e08c" => :mavericks
    sha1 "36ca1676e824fe8532ad6c6e826685c0e39ac808" => :mountain_lion
  end

  option "with-qt", "Build Qt backend"
  option "with-qt5", "Build Qt5 backend" #added to support qt5
  option "with-little-cms2", "Use color management system"

  deprecated_option "with-qt4" => "with-qt"
  deprecated_option "with-lcms2" => "with-little-cms2"

  depends_on 'pkg-config' => :build
  depends_on 'cairo'
  depends_on 'fontconfig'
  depends_on 'freetype'
  depends_on 'gettext'
  depends_on 'glib'
  depends_on 'gobject-introspection'
  depends_on 'jpeg'
  depends_on 'libpng'
  depends_on 'libtiff'
  depends_on 'openjpeg'

  depends_on "qt" => :optional
  depends_on "qt5" => :optional         #added to support qt5
  depends_on "little-cms2" => :optional

  conflicts_with 'pdftohtml', :because => 'both install `pdftohtml` binaries'

  resource 'font-data' do
    url 'http://poppler.freedesktop.org/poppler-data-0.4.7.tar.gz'
    sha1 '556a5bebd0eb743e0d91819ba11fd79947d8c674'
  end

  def install
    args = %W[
      --disable-dependency-tracking
      --prefix=#{prefix}
      --enable-xpdf-headers
      --enable-poppler-glib
      --disable-gtk-test
      --enable-introspection=yes
    ]

    if build.with? "qt"
      args << "--enable-poppler-qt4"
    #edded to support qt5
    elsif build.with? "qt5"
      args << "--enable-poppler-qt5"
      ENV.append_path "PKG_CONFIG_PATH" , "#{HOMEBREW_PREFIX}/opt/qt5/lib/pkgconfig"
    else
      args << "--disable-poppler-qt4 --disable-poppler-qt5"
    end

    args << "--enable-cms=lcms2" if build.with? "little-cms2"

    system "./configure", *args
    system "make install"
    resource('font-data').stage { system "make", "install", "prefix=#{prefix}" }
  end
end
```
* Now we are able to build poppler with qt5 support by: 

```bash
brew install poppler --with-qt5 -v
```
* If things are set up correctly, poppler will be built correctly 