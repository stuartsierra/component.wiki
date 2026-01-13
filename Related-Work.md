Work by others which is similar to, but not based on, Component. Different approaches, different solutions.

## Contents

* [Similar libraries in Clojure/ClojureScript](#clojure)
* [Ports to other languages](#ports)

<a name="clojure"></a>

## Component-like libraries in Clojure/ClojureScript

[dar-clojure/container](https://github.com/dar-clojure/container) - Dependency injection container

[darkleaf/di](https://github.com/darkleaf/di) - a dependency injection framework that allows you to define dependencies as cheaply as defining function arguments

[dubiousdavid/system](https://github.com/dubiousdavid/system) -  Start and stop services in a particular order

[ferdinand-beyer/init](https://github.com/ferdinand-beyer/init) - application initialization and dependency injection, inspired by Integrant, Component, Dagger 2, Guice, Spring, and CDI.

[hiredman: ur component.clj](https://gist.github.com/hiredman/075b45eaeb01e4b526ce6f8854685487) - "a minimal re-implementation of component to show just how little there is"

[james-henderson/yoyo](https://github.com/james-henderson/yoyo) - starting, reloading (via clojure.tools.namespace) and stopping Clojure systems in a functional style; [yoyo announcement](https://groups.google.com/d/topic/clojure/PvCc5sSeSRY/discussion); [yoyo comparison with Component](https://github.com/james-henderson/yoyo/blob/master/articles/side-by-side.org)

[juxt/clip](https://github.com/juxt/clip) - Dependency injection for Clojure and Clojurescript. Components can be async.

[juxt/jig](https://github.com/juxt/jig) - application harness for interactive development

[lukaszkorecki/oreo](https://github.com/lukaszkorecki/oreo) - combines Component and Aero to declaratively define your system, configuration, and components in a single config.edn file.

[mccraigmccraig/clomponents](https://github.com/mccraigmccraig/clomponents) - component management for Clojure apps

[palletops/leaven](https://github.com/palletops/leaven) - component composition library for Clojure and ClojureScript; [Leaven release announcement](https://groups.google.com/d/topic/clojure/A4xIitQWloU/discussion)

[piotr-yuxuan/closeable-map](https://github.com/piotr-yuxuan/closeable-map) - a map that implement Closeable by recursively calling `.close` on its values

[Prismatic/plumbing](https://github.com/Prismatic/plumbing) - dataflow-structured function composition; [Graph blog post](http://blog.getprismatic.com/graph-abstractions-for-structured-computation/)

[puppetlabs/trapperkeeper](https://github.com/puppetlabs/trapperkeeper) - services framework for Clojure / JVM applications; [Puppet Labs blog post](http://puppetlabs.com/blog/new-era-application-services-puppet-labs)

[reborg/scccw/components.md](https://github.com/reborg/scccw/blob/master/COMPONENTS.md) - a simple, convention-based, Clojure project organization; not a library or framework; [components.md announcement](https://groups.google.com/d/topic/clojure/hYFEpJ6w80k/discussion)

[ShaneKilkelly/clj-omni](https://github.com/ShaneKilkelly/clj-omni) - Simple, global service locator for Clojure

[strojure/fitter](https://github.com/strojure/fitter) - System component management library

[teknql/systemic](https://github.com/teknql/systemic) - similar to mount

[tolitius/mount](https://github.com/tolitius/mount) - mount is an alternative to the component approach with notable differences

[vmarcinko/teuta](https://github.com/vmarcinko/teuta) - dependency-injection container; [Teuta blog post](http://pannoniancoder.blogspot.com/2013/10/introducing-teuta-laughingly-simple.html)

[weavejester/integrant](https://github.com/weavejester/integrant) - Micro-framework for data-driven architecture

[zcaudate/hara](https://github.com/zcaudate/hara) - Clojure utility library, including a reimplementation of components; [hara.component blog post](http://z.caudate.me/hara-component-just-a-bit-more-structure/)

[zcaudate: The Abstract Container Pattern](http://web.archive.org/web/20170713150333/http://z.caudate.me/the-abstract-container-pattern/) by [Chris Zheng](https://github.com/zcaudate) and [discussion](https://groups.google.com/d/topic/clojure/IpO-kHBO40Q/discussion) on the Clojure mailing list

<a name="ports"></a>

## Component-like libraries ported to other languages

Haskell: [Bento](https://hackage.haskell.org/package/bento-0.1.0/docs/Bento.html) - Haskell library for stateful components inspired by this Component

JavaScript: [ecosystem](https://www.npmjs.com/package/ecosystem) - JavaScript/Node.js library based on Component

Python: [python-components](https://github.com/lucassant95/python-components) - lightweight Python framework for managing the lifecycle and dependencies of stateful components, inspired by this Component

Racket: [Component](https://docs.racket-lang.org/component/) - Racket Scheme library for stateful components inspired by this Component

TypeScript: [thi.ng/system](https://github.com/thi-ng/umbrella/tree/develop/packages/system) - TypeScript dependency-injection / lifecycle container for stateful app components