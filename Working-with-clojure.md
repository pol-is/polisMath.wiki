As mentioned in the README, [leiningen](https://github.com/technomancy/leiningen) 2 is required for running polismath, and recommended for using clojure in general.

Feel free to add anything here that might be helpful.

For help with specific text editors (that is, the best ones) see [[Clojure & Vim]].

## Profiles

You can set up a global profile in `~/.lein/profiles.clj` that will make libraries accessible when you run `lein repl` and the like. Additionally, you can specify project specific profiles in a `project.clj` file within your clojure projects. Here is my global profile, for what it's worth:

    {:user {:plugins [[criterium "0.4.1"]
                      [lein-git-deps "0.0.1-SNAPSHOT"]
                      [lein-exec "0.3.1"]
                      [com.cemerick/pomegranate "0.2.0"]
                      [org.clojure/tools.trace "0.7.6"]
                      [incanter "1.5.4"]
                      [org.clojure/data.csv "0.1.2"]
                      [prismatic/hiphip "0.1.0"]]}}

### A few notes about these items

* **Lein exec** - lets you execute clojure files as though they were scripts. Without this, you have to actually set up a whole project, which is rather annoying if you are just messing around with things. The alternative is writing a -main function in some file/namespace within a project. Calling `lein run -m modulename` will let you run the main function of that module. With the lein exec plugin, you can just do `lein exec filename.clj`. It's a nice complement.

* **Criterium** - Profiling is rather tricky in the JVM in general, and in clojure especially. Criterium helps you deal with some of these issues, and gives you more accurate profiling info than the time function(/macro?).

* **lein-git-deps** - Really handy for pulling things in directly from a git repo

* **trace** - Nice tool for debugging clojure code
