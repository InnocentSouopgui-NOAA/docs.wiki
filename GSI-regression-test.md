# Instructions from David Huber

1. The GSI has to be built twice and the head must be named "develop"
# I forgot the submodule part above)

     git clone git@github.com:noaa-emc/gsi --recurse-submodules develop
     cd develop/ush
     ./build.sh
     ./build.sh

1a. The second time, a ctests directory will be created in build/

1b. The tests are regression tests, so it will run the "test"
directory again "develop" to see if any values changed.  You can trick
it by building it twice, in which case it considers develop/ to be the
test and develop version.

2. These tests are run via slurm, so you will need to modify the
appropriate parameters (looking into this now)

-------------------

2a. You can either modify regression/regression_var.sh or set the
following environmental variables before running ctest:

    accnt=(slurm account)
# You will probably be fine without changing this; the default is the standard noaa stmp space
    ptmp=(location with temporary write access)

3. Load a cmake module (3.20+)
4. Navigate to build/
5. You can launch any number of tests via ctest
5a. List test names with ctest -N
5b. Launch a single test with ctest -R <name of the test>
5c. If you want to run just the global test, I believe it is called global_4denvar
5d. To launch multiple tests at once, run ctest -j <X>


If the job fails to launch, the log files will end up in some weird
places.  I don't recall these, but let me know and I can help look.

If the jobs do run successfully or fail during the run, the individual
logs will be in ${stmp}/<test name>/<test name><proc><updat/contrl>

Where <proc> can be loproc or hiproc (meaning a low or high number of processors were used)
updat is the "test" version and control is the "develop" version.