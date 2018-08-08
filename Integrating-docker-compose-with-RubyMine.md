Thank you Mathew for the detailed explanation of integrating docker-compose with RubyMine.
Reference to the end of this document if you run into any troubles, I'm listing the problems I've had while following these steps.

get (a fresh) tapp-cp working in development mode.
suppose you cloned it in X/tapp-cp

-1. install new, beta rubymine. on os/x I installed 2018.1

0. add Rubymine debugger helper gems to our project Gemfile
gem ‘debase’
gem ‘ruby-debug-ide’

1. fire up rubymine, open the directory X/tapp-cp
-ignore rubymine nattering at you about data sources and missing
gems. (it doesn’t know project is dockerized and is assuming you will
run ruby native)

visit
https://blog.jetbrains.com/ruby/2017/05/rubymine-2017-2-eap-1-docker-compose/

2. go into preferences and follow the recipe above for creating a new
docker-compose “remote interpreter” for service rails-app

3. create a new “run configuration” (rubymine Run menu) using the
remote you created above.

4. set a breakpoint in config/routes.rb

5. Run the debug configuration.

What’s going on here is that rubymine parses our docker-compose file
and generates itself another docker-compose file that starts up its
own debugger helper service. When you run your new “run configuration”
it actually runs a more elaborate docker-compose command that starts
up its helper in our containers on ports like 1234 and 26166 (I’m not
kidding).
Now, when you debug ruby running in the containers rubymine is
actually connecting to these debug ports and talking to its helper,
which somehow diddles with the ruby runtime under our rails app.

End of Mathew's explanation

-------------------------------------------------------------------------
Problems:
1. RubyMine complains that it can't find the 'ruby-debug-ide'
   * Manually install the ruby-debug-ide by running the following command `gem install ruby-debug-ide --pre`
   * Restart RubyMine
2. Docker-compose does not work when you try to run the program and the documentation of `docker-compose up` shows up with exit code 1
   * you will need to upgrade your docker-compose by following the instructions on [docker-compose upgrade](https://github.com/docker/compose/releases). Before upgrading, remove the existing docker-compose `sudo apt-get remove docker-compose`

