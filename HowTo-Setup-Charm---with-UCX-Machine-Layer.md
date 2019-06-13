This wiki post shows the installation and configuration steps needed to set up Charm++ to run with UCX machine layer

## References
https://github.com/UIUC-PPL/charm/blob/master/doc/charm%2B%2B/manual.rst

##Configuration
1. Clone the latest Charm++ from the master.

% git clone https://github.com/UIUC-PPL/charm
% cd charm 
% ls
 
CHANGES         LICENSE  README.ampi    README.charm4py  build       contrib   doc       package-tarball.sh  smart-build.pl  tests
CMakeLists.txt  README   README.bigsim  a.tgz            charm.spec  coverage  examples  relink.script       src

2. Download UCX from the openusx git:https://github.com/openucx/ucx
Follow the instruction to install UCX on your machine.

3. Compile Charm++ with UCX Machine layer.

Look for the text "Charm++  built successfully."

# ./build charm++ ucx-linux-x86_64 -j16 --no-shared --with-production 2>&1 | tee ../charm-6.8.2-hpcx-2.4.0-pre-ucx-intel-2018.5.274-no-avx.build.log
 
...
gmake[1]: Leaving directory `/global/software/centos-7/sources/NAMD_2.13_Source/ucx/ucx-linux-x86_64/tmp/libs/ck-libs/NDMeshStreamer'
../../../../bin/charmc -optimize -production   -o ../../../../lib/libmoduleCkIO.a ckio.o fs_parameters.o
ar: creating ../../../../lib/libmoduleCkIO.a
echo "-llustreapi" > ../../../../lib/libmoduleCkIO.dep
gmake[1]: Leaving directory `/global/software/centos-7/sources/NAMD_2.13_Source/ucx/ucx-linux-x86_64/tmp/libs/ck-libs/io'
touch charm++
-------------------------------------------------
charm++ built successfully.

4. Try out a sample program like ucx-linux-x86_64/tests/charm++/simplearrayhello

# cd ucx-linux-x86_64/tests/charm++/simplearrayhello/
 
# make -j
../../../bin/charmc  -c hello.C
../../../bin/charmc  -language charm++ -o hello hello.o
 
# mpirun -n 2 ./hello
 
Charm++> Running in non-SMP mode: 2 processes (PEs)
Converse/Charm++ Commit ID: release-2-13-beta-2-27-g4095ae2
Warning> Randomization of virtual memory (ASLR) is turned on in the kernel, thread migration may not work! Run 'echo 0 > /proc/sys/kernel/randomize_va_space' as root to disable it, or try running with '+isomalloc_sync'.
CharmLB> Load balancer assumes all CPUs are same.
Charm++> Running on 1 hosts (2 sockets x 14 cores x 2 PUs = 56-way SMP)
Charm++> cpu topology info is gathered in 0.002 seconds.
Running Hello on 2 processors for 5 elements
[0] Hello 0 created
[0] Hello 1 created
[0] Hello 2 created
[0] Hi[17] from element 0
[0] Hi[18] from element 1
[0] Hi[19] from element 2
[1] Hello 3 created
[1] Hello 4 created
[1] Hi[20] from element 3
[1] Hi[21] from element 4
All done
[Partition 0][Node 0] End of program

5. Run some pingpong test

# cd ../pingpong/
 
# make -j
../../../bin/charmc   pingpong.ci
touch cifiles
../../../bin/charmc  -I../../../src/conv-core pingpong.C
../../../bin/charmc  -language charm++ -o pgm pingpong.o

6. Allocate 2 notes on an HPC cluster and try the pgm (pingpong)
For example:

# salloc -N 2 -p thor
# mpirun -map-by node -n 2 -x UCX_NET_DEVICES=mlx5_0:1 ./pgm