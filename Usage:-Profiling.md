For profiling, we recommend you use the webgrind client which comes preconfigured
with your Kalastack and is located at http://grind.kala.

Profiling on every page has a performance impact so you must trigger what pages
you want to profile by manually appending ?XDEBUG_PROFILE to
the URL (see [xdebug documentation](http://xdebug.org/docs/profiler) for more detail) and then
checking [webgrind](http://grind.kala).

Many browsers also offer automated tools/plugins to turn profiling on and off, 
i.e. [Xdebug helper](https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc) for google Chrome.

Kalastack ships with xdebug for both debugging and profiling.
