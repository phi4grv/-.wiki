* https://purelyfunctional.tv/article/wrangling-clojure-stacktraces/
* http://kendru.github.io/restful-clojure/2014/02/19/getting-a-web-server-up-and-running-with-compojure-restful-clojure-part-2/
* https://funcool.github.io/clojurescript-unraveled/
* https://github.com/weavejester/environ
* https://github.com/AvisoNovate/config
* https://github.com/bbatsov/clojure-style-guide
* http://www.flyingmachinestudios.com/programming/how-clojure-babies-are-made-lein-run/
* https://github.com/MichaelDrogalis/dire
* https://github.com/ztellman/potemkin
* http://www.lispcast.com/json-serialization-api-clojure
* https://adambard.com/blog/greatest-clojure-hits
* http://eli.thegreenplace.net/2017/reducers-transducers-and-coreasync-in-clojure/?utm_source=dlvr.it&utm_medium=facebook
* https://lambdaisland.com/guides/clojure-repls/clojure-repls

* Boot
  * https://www.braveclojure.com/appendix-b/

* ClojureScript
  * https://github.com/magomimmo/modern-cljs
  * http://blog.cognitect.com/blog/2017/5/22/restate-your-ui-using-state-machines-to-simplify-user-interface-development

* Coding Style
  * https://github.com/bbatsov/clojure-style-guide
  * https://stuartsierra.com/2016/01/09/how-to-name-clojure-functions
  * http://dev.clojure.org/display/community/Library+Coding+Standards

* Concurrency
  * http://danlebrero.com/2017/06/12/delay-clojure-forgotten-concurrency-primitive/
  * https://purelyfunctional.tv/guide/clojure-concurrency-the-ultimate-guide/

* Config
  * http://realworldclojure.com/application-configuration/?utm_source=dlvr.it&utm_medium=facebook

* Date and Time
  * https://github.com/dm3/clojure.java-time

* Leiningen
  * deploy to local file
    * https://gist.github.com/stuartsierra/3062743
    ```
    * To get the Lein 2 equivalent of @stuartsierra's command above without using Maven:
    Add to project.clj:
    :repositories [["project" {:url "file:repo" username "" :password ""}]]
    Run lein deploy [repo] [artifact] [version] [jar-path]
    lein deploy project local/bar 1.0.0 bar.jar
    
    Then you can add the dependency to project.clj as:
    [local/bar "1.0.0"]
    ```

* Liberator
  * https://www.ykode.com/2014/12/05/jumpstart-clojure-api.html
  * https://github.com/sattvik/liberator-transit

* Logging
  * https://8thlight.com/blog/kevin-buchanan/2014/12/08/organizing-your-clojure-environment-and-logs-with-leiningen.html
  * https://github.com/malcolmsparks/clj-logging-config
  * https://github.com/ptaoussanis/timbre
  * https://github.com/cloojure/demo/tree/master/timbre

* Onyx
  * http://www.stuttaford.me/2016/01/15/how-cognician-uses-onyx/
  * https://dataissexy.wordpress.com/2016/08/03/using-onyx-template-to-craft-a-kafka-streaming-application-part-2-clojure-onyx-kafka-streaming-data/

* Quote
  * https://8thlight.com/blog/colin-jones/2012/05/22/quoting-without-confusion.html

* Repl
  * http://dev.solita.fi/2014/03/18/pimp-my-repl.html
  * https://lambdaisland.com/guides/clojure-repls/
  * https://github.com/binaryage/dirac/blob/master/docs/about-repls.md

* Rest
  * https://kendru.github.io/restful-clojure/2015/03/13/securing-service-restful-clojure-part-4/

* Ring
  * http://www.learningclojure.com/2013/01/getting-started-with-ring.html

* Tool.Deps
  * http://www.functionalbytes.nl/clojure/nodejs/figwheel/repl/clojurescript/cli/2017/12/20/tools-deps-figwheel.html
  * https://gist.github.com/robert-stuttaford/b03de6eade713cea49c0411e6f817813
  * https://github.com/cognitect-labs/test-runner
  * https://twitter.com/robstuttaford/status/964551517180227584

### CQRS
* https://github.com/metosin/kekkonen
* http://yuppiechef.github.io/cqrs-server/
* http://verraes.net/2014/05/functional-foundation-for-cqrs-event-sourcing/
* https://github.com/teaforthecat/bones

#### Event Souring
* http://blog.zilverline.com/2012/07/04/simple-event-sourcing-introduction-part-1/
* https://github.com/cer/event-sourcing-examples
* https://github.com/rill-event-sourcing/rill
* https://www.infoq.com/articles/microservices-aggregates-events-cqrs-part-2-richardson
* https://skillsmatter.com/skillscasts/3836-event-store-as-a-read-model

### Cucumber
* https://robots.thoughtbot.com/writing-better-cucumber-scenarios-or-why-were

### Database
* http://aosabook.org/en/500L/an-archaeology-inspired-database.html

### Datomic
* http://nomadpreneur.blogspot.com.au/2013/02/getting-started-with-lein-datomic.html
* http://www.flyingmachinestudios.com/programming/building-a-forum-with-clojure-datomic-angular/
* https://aan.io/datomic-n00biness/
* https://github.com/jamesmartin/datomic-tutorial
* https://github.com/pointslope/docker-datomic-example
* http://yellerapp.com/posts/2015-03-09-datomic-migrations.html
* http://www.slideshare.net/StampedeCon/datomic-a-modern-database-stampedecon-2014
* http://vvvvalvalval.github.io/posts/2016-07-24-datomic-web-app-a-practical-guide.html
* https://github.com/zcaudate/adi
* Transaction functions
   * https://github.com/Datomic/day-of-datomic/blob/master/tutorial/transaction_function_exceptions.clj#L15
   * https://github.com/Datomic/datomic-java-examples/blob/master/src/java/datomic/samples/TxFunctions.java

### Deploy
* https://cemerick.com/2010/08/24/hosting-maven-repos-on-github/

### Docker
* http://www.rkn.io/2014/09/13/clojure-docker/
* Wrapping Clojure Tooling in Containers: https://www.youtube.com/watch?v=FtkHgQSSb3c
* http://stackoverflow.com/questions/22422820/connecting-to-a-headless-nrepl-running-in-a-docker-container-from-another-contai

### Event Sourcing
* http://blog.zilverline.com/2012/07/04/simple-event-sourcing-introduction-part-1/
* http://www.jayway.com/2013/04/02/event-sourcing-in-clojure/

### Monitoring
* https://metrics-clojure.readthedocs.io/en/latest/

### Spec
 * Util for clojure.test: https://gist.github.com/jmglov/30571ede32d34208d77bebe51bb64f29
 * Example: https://gist.github.com/ghoseb/9f81ca592a56c23a4f7564e813d23ea5
 * http://blog.cognitect.com/blog/2016/10/5/interactive-development-with-clojurespec

 * Multi-spec: https://gist.github.com/ikitommi/fcab336d1a14f44bcc7ec45b86b1a73f
#### Generator
  * http://blog.cognitect.com/blog/2016/8/10/clojure-spec-screencast-customizing-generators

### Test
* https://github.com/gphilipp/bdd-guide-clojure
* https://github.com/punkisdead/lein-cucumber
* http://alexander-hill.tumblr.com/post/85931712980/end-to-end-testing-a-clojure-http-server
* http://blog.josephwilk.net/clojure/isolating-external-dependencies-in-clojure.html
* https://8thlight.com/blog/eric-smith/2016/10/05/a-testable-clojurescript-setup.html
* https://engineering.fundingcircle.com/blog/2016/01/11/tdd-in-clojure/
* http://dev.solita.fi/2017/04/10/making-software-testing-easier-with-clojure.html?utm_source=dlvr.it&utm_medium=twitter
* Webdriver: https://github.com/igrishaev/etaoin

#### Property based test
* http://blog.altometrics.com/2016/06/property-based-testing-with-clojure-and-datomic-part-1/
* http://blog.cognitect.com/blog/2016/7/26/clojure-spec-screencast-testing
* http://yellerapp.com/posts/2015-04-13-effective-test-check.html
* https://fsharpforfunandprofit.com/posts/property-based-testing-2/

### Vim
* http://astashov.github.io/blog/2014/07/30/perfect-clojurescript-development-environment-with-vim/
* [Vim-sexp cheatsheet](https://gist.github.com/cszentkiralyi/a9a4e78dc746e29e0cc8)
* Examples
  * https://github.com/daveray/vimfiles/blob/master/after/ftplugin/clojure.vim

### Pair
* http://collectiveidea.com/blog/archives/2014/02/18/a-simple-pair-programming-setup-with-ssh-and-tmux/
* [CVim](https://github.com/1995eaton/chromium-vim)