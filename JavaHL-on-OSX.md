Apple used to provide the SVN command line client with XCode (it still might) but it never provided the JavaHL library or any of the language bindings, so it is best to get Subversion from a package manager.

I use and recommend [Homebrew](http://brew.sh). If you are doing software development on OSX, having this installed will make it easy for you to get a lot of tools you will eventually need. Once you have Homebrew installed, installing JavaHL is pretty simple:

    brew install subversion --with-java


After the installation, you need to run these commands which put a link to the JavaHL library into the folder that the JVM looks for JNI libraries.  This causes it to automatically be seen by the JVM when you run Eclipse.

    sudo mkdir -p /Library/Java/Extensions
    sudo ln -s /usr/local/lib/libsvnjavahl-1.dylib /Library/Java/Extensions/libsvnjavahl-1.dylib


If you use MacPorts or another package manager, there would be similar ways to do this.