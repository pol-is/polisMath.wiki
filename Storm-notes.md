Here are some resources for getting to grips with storm. These are the ones that I've found most helpful, roughly in the best order to dig in for the sake of conceptual understanding.

* [storm-deploy](https://github.com/nathanmarz/storm-deploy) - easy deployment ([details/wiki](https://github.com/nathanmarz/storm-deploy/wiki))
* [storm-starter](https://github.com/nathanmarz/storm-starter/blob/master/src/clj/storm/starter/clj/word_count.clj) - The hello world word count app in storm
* [Apache Incubator Project Docs](http://storm.incubator.apache.org/documentation/Documentation.html) - oy... quero github wiki...
* [Concepts](http://storm.incubator.apache.org/documentation/Concepts.html) - overview of how storm structures distributed computation
* [Parallelism in storm](http://storm.incubator.apache.org/documentation/Understanding-the-parallelism-of-a-Storm-topology.html) - and how to manage it
* [Clojure DSL](http://storm.incubator.apache.org/documentation/Clojure-DSL.html)

There is a _lot_ of stuff over there on the storm wikis. This is really only the tip of the iceberg; storm is definitely a complex piece of machinery. So, please feel free to add any additional wiki pages, blog posts, explicit information etc. that you find useful.

## Details on deploying a storm cluster

First, see the lovely `storm-deploy` above. There were some notes that weren't clear from it's readme. It's possible not all these details are relevant, but I'm putting them down in case they're helpful later.

* The `aws-user-id` is actually the "Account ID" on the top of the page you get to by clicking on your name, then dropping down to "My account", or on some screens, going to the sidebar and going to "Account settings". It's a number. It didn't contain dashes/spaces for me, in contrast with what was suggested in the guide.
* Created a new key with `ssh-keygen` in terminal and put it to `~/.ssh/aws_id_rsa`. To upload, go to "Key Pairs" underneath "NETWORK & SECURITY" from the cloud home (er... EC2 dash/ other possibly...). Actually though, when I created a "Stack", it took me to this page, and let me set this as the default key (though I had to reload the new stack layer page I think).
* Sweet; after creating the stack with Java server settings, I was able to ssh into it with ubuntu@54.191.27.95. As you might guess, I chose the most recent Ub.
