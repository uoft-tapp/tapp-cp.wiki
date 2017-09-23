## discussion of 2017 post mortem. How do cool kids do this? 

### Arseniy email response

Lloyd,

I love the list! Thank you for compiling it.

A couple of thoughts:

HTTPS: unfortunately, there is no silver bullet there. From my experience, the only surefire way is to have an HTTPS-enabled staging environment and manually test against it :(

Relative paths: definitely something that should be noted in the requirements / standards for development! With so many parts being moved by JavaScript, there definitely should be a configurable system for protocol + hostname + port + base path (this setup may also help the HTTPS issue).

Modern APIs vs old browsers: modern APIs, where possible, are available for use in older browser via polyfills (libraries that provide backported implementations). GitHub's fetch polyfill seems to be the industry standard for fetch API. If the project requirements include support for older browsers, polyfills are definitely something to include!

### 23/09/2017 update to [Some dogs React badly if you sue them](https://github.com/uoft-tapp/tapp-cp/wiki/Summer2017PostMortem#some-dogs-react-badly-if-you-sue-them)

Facebook is [relicensing](https://code.facebook.com/posts/300798627056246/relicensing-react-jest-flow-and-immutable-js/) React and Immutable.js under the MIT license so it looks like this is no longer an issue!