At this time, the dependencies required by `SBGAT_core` should all be installed on your system. It is thus time to retrieve SBGAT.

Open a terminal window and `cd` to the folder where you would like SBGAT_core to be downloaded. Once you are there, clone the SBGAT directory by running

`git clone https://github.com/bbercovici/SBGAT.git`

This will effectively download the entirety of the SBGAT GitHub repo and create a folder named "SBGAT"

### Switching branches
As of know, SBGAT's code is under heavy refactoring and development. For this reason, you will have to switch branches from `master` to `refactoring` to get access to SBGAT_core. This can be achieved by running the following commands within the SBGAT folder.
<pre>
`git checkout -b refactoring`
`git pull origin refactoring`
</pre>
If this phase is successful, the SBGAT directory structure should look like this:
<pre>
-SBGAT/
   -- build/
   -- README.md
   -- resources/
   -- SBGAT_core/
      --- build/
      --- include/
      --- source/
      --- CMakeLists.txt

</pre>

### Compiling SBGAT_core
`cd` to SBGAT_core. 

> If `SBGAT_core/build/` does not exist, create it using `mkdir`
