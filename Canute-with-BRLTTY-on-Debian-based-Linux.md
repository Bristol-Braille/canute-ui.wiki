# Instructions for setting up

N.B. These install instructions are a work in progress and have not been vigorously tested by BBT.

## Download the repository:

	$ git clone https://github.com/brltty/brltty.git
	$ cd brltty

Optional but recommended (where 6.3 is the latest release, or no lower than 6.1, when Canute was first supported):

	$ git checkout BRLTTY-6.3

## Configure and make:

	$ ./autogen

You may get the following:

	/usr/bin/env: ‘tclsh’: No such file or directory

In which case:

	$ $ sudo apt-get install tclsh
	$ ./autogen

Then:

	$ ./configure
	$ make

If the make command fails with errors something like:

	"Variables of the format BRLAPI_KEY_FLG_<some word> are undeclared" 

... Then you must be using a distro which is using mawk instead of gask. The solution:

	$ sudo apt-get install gawk
	$ ./autogen
	$ ./configure
	$ make

## Install:

You don't need to actually install brltty as you can also just use the run-brltty script in the top-level directory of brltty's source tree. It takes the very same options, etc, but sets things up so that what's run is what you just built (with make).

However if you do want to install then:

	$ make install

If you regret doing that...

	$ make uninstall


--------

All mistakes are BBT's, otherwise thanks goes to Dave Mielke.

See [BRLTTY](http://brltty.app/contact.html)
