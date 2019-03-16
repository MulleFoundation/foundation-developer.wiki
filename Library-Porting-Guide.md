Read [mulle-objc: present and absent language feature](https://www.mulle-kybernetik.com/weblog/2015/mulle_objc_present_and_absent.html) first.


1.  Remove the ARC. 
    1. In `-dealloc` release instance variables, that aren't backing a `@property`
    2. Outside of `init`, where you usually assign to instance variables, convert all `alloc] init]` to `alloc] init] autorelease]`. Prefer use of convenience constructors like `array` instead of `alloc] init]`.
2. Remove the blocks. Comment out all methods functions and types with the `^` parameter or `__block`
3. Remove the `.`. Translate `self.foo` to `[self foo]`
4. Search for `static` object assignments. Make these root objects with `-_becomeRootObject`.
5. Replace `@synchronized()` blocks with enclosing `NSLock` methods.
6. Remove "generic types" with `id`.
7. Inspect `+load` methods and add `+dependencies` as required to access needed classes/libraries.

TO BE CONTINUED