Welcome to the enterprise-rails wiki!


## Content Management System

#### Install mongodb on MacOsX

1. brew update
2. brew install mongodb

Refer to: https://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/

#### Install LocomotiveCMS on MacOSX

* Install wagon (locomotiveCMS command line interface)

- brew update
- brew install imagemagick

- Edit .bash_profile to sdd Imagemagick to PATH

>     export IMAGEMAGICK_HOME=/usr/local/Cellar/imagemagick/6.9.2-6/bin
>     export PATH=$PATH:$IMAGEMAGICK_HOME/bin

- Check to make sure Imagemagick is installed correctly

>    which convert -v

>    Version: ImageMagick 6.9.2-6 Q16 x86_64 2015-11-15 http://www.imagemagick.org

>    Copyright: Copyright (C) 1999-2015 ImageMagick Studio LL

>    License: http://www.imagemagick.org/script/license.php

>    Features: Cipher DPC Modules 

>    Delegates (built-in): bzlib freetype jng jpeg ltdl lzma png tiff xml zlib

* Install locomotiveCMS Engine (locally) 

>    See http://doc.locomotivecms.com/get-started/install-engine-locally#mac

>    Note: LocomotiveCMS is not yet supported on Rails 4.x. You will need to install Rails 3.2.19 

>    See: https://github.com/locomotivecms/engine/issues/746





   



