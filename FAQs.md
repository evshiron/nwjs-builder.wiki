
> Using manually downloaded nw.js binaries?

The caches are stored in ~/.nwjs-download/caches/. You may want to download a nw.js binary, prepend "binary-" to its filename and copy it to the caches directory. This should do the trick.

Reference: https://github.com/evshiron/nwjs-download/blob/master/lib/util.js#L108
