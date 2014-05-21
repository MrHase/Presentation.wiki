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
* Install poppler with qt5 support. This is the tricky part, cause we need to change the recipe that is used by homebrew to install poppler.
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
* Now we are able to build poppler with qt5 support by: 
```bash
brew install poppler --with-qt5 -v
```
* If things are set up correctly, poppler will be built correctly 
