Asset management is what turns _our_ `.coffee`, `.less` and `.png` files into `.js`, `.css` and `.png` files on the server.

## Deciding upon an asset management system

We need:

* Changing URLs. For instance, any `foo.png` file we use should translate to a URL the client sees as, say, `foo-abcdef1234567890.png`. That's how we can help clients cache files while we reserve the right to modify those files.
* CoffeeScript compilation.
* Less CSS compilation.
* Bundling of many CoffeeScript files into single-file packages. That keeps the network chugging smoothly.
* Web server compatibility. We should be able to serve these files on Amazon S3 or nginx. That saves us from relying on Play to answer these mundane requests.
* Minifying of JavaScript and CSS--in production, not in development.
* Debuggability--in development, not necessarily production. (In the case of CoffeeScript, it could be argued that non-minified files are debuggable enough. But separate files are better.)
* The ability to refer to a .png file within .less files. (It would be useful, though perhaps not essential, to have the same ability in .coffee files.)
* Simple development workflow
* Simple deployment workflow

### Play's Asset Manager

Play fails these:

* Changing URLs: it doesn't do them. Instead, it gives files "ETag", which is a vastly inferior caching mechanism. Clients need to ask the server whether their assets are still valid, each time the asset is used.
* The ability to refer to a .png file within .less files
* Bundling/minifying CoffeeScript.
* Web server compatibility. Web servers are expected to ask Play to serve up the files. This is a waste of Play threads.

### Jammit

Jammit is a nontrivial Ruby gem and program. It relies on Yaml configuration files.

In its Ruby incarnation, it fails at having a simple development workflow and simple deployment workflow. Instead we would need a "code-compile-run" loop in development and an extra SBT step in production (probably using JRuby).

### Custom code

SBT allows plugins for this sort of thing, and people have written CoffeeScript/Less plugins. For our specific needs, we'd need to write something custom.