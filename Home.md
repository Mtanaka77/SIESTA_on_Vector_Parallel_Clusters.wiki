[Vector-parallel Siesta 4.1b ](https://giphub.com/Mtanaka77/SIESTA_on_PC/)

Annual Report of Siesta.pdf at ~/Mtanaka77/SIESTA_on_PC/,
Parallel version, Vector-parallel version

## Ab-initio SIESTA-4.1b Molecular Dynamics on Parallel or/and Vector Machines ##

Ab initio SIESTA simulation code is implemented for electronic structure calculations and ab initio molecular dynamics simulations of molecules and solids by the spanish group, https://departments.icmab.es/ (Ref. 1, 2). It is compiled by the gfortran compiler and for MPI parallel environments. It is also compiled by Intel's vector-and-parallel compiler, where the points of arch.make in CC, FC and LIBS are written here in PDF file. But, more things have to be changed due to vectorized complexity.

### Generic Parallel SIESTA Code ###

We can compile the siesta-4.1-b4 Obj directory by gfortran with mpich, ScaLapack, and OpenBLAS for the parallel version. The file named "siesta-4.1-b4gcc.tar.gz" is unzipped, do "sh ../Src/obj_setup.sh", and copy "arch.make" of "arch.make-2" (1) or (2) scripts. The three packages including mpich above must be installed to the PC system bofore the "make" steps of SIESTA are executed.

The zipped files of mpi-4.0.2, scalapack-2.2.0, and OpenBLAS-0.3.21 (now in 2022) are downloaded at the internet sites. If they are not yet installed in one's PC, unzip and "make", and "make install" for MPI, ScaLapack and OpenBLAS directories separately. In MPICH, one may use the configure script: "./configure --prefix=/opt/mpich-4.0.2" and go to the "make" steps. In ScaLapack, "SLmake.inc" in that directory is changed to one's PC environments. In OpenBLAS, "Makefile.rule" may be configured manually before the make steps.

After the installation, one should test which choice of MPI or OMP is most efficient in the gfortran run. It is very important that generic gfortran compiler must be used throughout the configure and make steps. The PGI fortran does not compile the SIESTA code; moreover, the PGI fortran points to a special compiler in general !

### Points of Vector-Parallel Code ###

First, we download the SIESTA-4.1b code by internet. On our Linux, we do 'tar -xfzv siesta-4.1-b4.tar.gz'. Under the NEC's compiler, we invoke the 'module load intel-lx', and do 'sh ../Src/obj_setup.sh' for SIESTA Obj directory. The siesta-4.1b's MPICH+OMP script should be,

    >CC= mpiicc -O2 -qopenmp

    >FPP= $(FC) -E -P -x c

    >FC= mpiifort

    >MPI_INTERFACE = libmpi_f90.a

    >MPI_INCLUDE = .

    >FC_SERIAL= ifort

    >FFLAGS = -O2 -fPIC -qopenmp

    >LIBS = -L${MKLROOT}/lib/intel64 -lmkl_scalapack_lp64 -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lmkl_blacs_intelmpi_lp64 -mkl -qopenmp -lpthread -lm -ldl

Then, we proceed to the 'make' step. For NEC's own compiler problems, we must add additional terms. For the six files including "iokp.f", "m_mixing.F90", "m_ts_contour_neq.f90", "m_ts_electype.F90", "m_ts_weight.F90" and " ofc.f90", we change the correct statement as 'e12.6' by 'e13.6'. Next point is that we must omit the $OMP lines of "inal_H_f_stress.F" as:

    >!!$OMP parallel default(shared)

    >!!$OMP workshare

    >H_tmp = 0.0_dp

    >!!$OMP end workshare nowait

    >!!$OMP single

    >! Initialize forces and stress ...................

    >nullify(fal)

    >call re_alloc( fal, 1, 3, 1, na_u, 'fal', 'final_H_f_stress' )

    >!!$OMP end single

    >!!$OMP workshare

    >fa(1:3,1:na_u) = 0.0_dp

    >fal(1:3,1:na_u) = 0.0_dp

    >stress(1:3,1:3) = 0.0_dp

    >stressl(1:3,1:3) = 0.0_dp

    >!!$OMP end workshare nowait

    >!!$OMP end parallel

The vector lines must be changed as "novector" in the "old_atmfuncs.f" file:

    >!NEC$ novector

    >do 5 izeta=1,nzetasave(l,nsm,is)

    >norb=norb+(2*l+1)

    >indx=indx+1

    >if(norb.ge.io) goto 30

    >5 continue

They are the lines at 426, 436, 492, 502, 523, 570, 580, 605, 666, 712, 724 and 756 of "old_atmfuncs.f" file. The file "normalize_dm.F90" undergoes an error, thus we just skips as '! call die(msg)' at the line 95. We compile the rest of the code.

Finally for execution, we must write:

    >#PBS -v NQSV_MPI_VER= 2020update0

    >#PBS -v OMP_NUM_THREADS=4

    >module load intel-lx/$NQSV_MPI_VER

### Execution Scripts ###

MPI and ScaLapack by gfortran; configure, make, and make install. Not compatible with PGI fortran.

>mpich-4.0.2: ./configure --prefix=/opt/mpich-4.0.2 2>&1 | tee conf.txt

>OpenBLAS-0.3.21: in Makefile.rule, VERSION= 0.3.21 LIBNAMESUFFIX= omp ...

>ScaLapack: in SLmake.inc, CDEFS= -DAdd_ FC= mpifort CC= mpicc ...

(Old) mpich-3.2: env CC=gcc FC=/opt/mpich-3.2/bin/mpifort F77=gfortran CXX=gcpp CFLAGS=-O2 FCFLAGS=-O2 FFLAGS=-O2 CXXFLAGS=-O2 ./configure --prefix=/opt/mpich-3.2 --disable-cxx & conf.log

>#!/bin/bash

>$ mpiexec -n 6 ~/siesta-4.1-b4gcc/Obj/siesta c12h48.fdf > c12h48.out &

>exit 0


### Special Vector-Parallel SIESTA Code ###

For NEC's Intel vector-parallel compiler, however, one has the specified MPI and Scalapack packages, and needs to rewrite more steps. The arch.make script is shown as (3) of "arch.make-2", and the modified changes are summarized in "Annual Report (2021)" (PDF) of this page. The necessary changes and figures as well are shown in Japanese/English, so you may not miss the points. The files are already corrected in "arch.make" and siesta-4.1-b4-LX.tar.gz. It is unzipped, does the shell script, and the "make" step is executed in ~/siesta-4.1-b4-LX/Obj (Ref. 3). The run of CH4 molecules is tested with 48 cores in the directory ~/siesta-4.1-b4-LX/Examples/C96H384-MD35 (figures in Ref. 3).

### References: ###

1. J. M. Soler et al., J. Phys. Cond. Matt. 14, 2745 (2002).
2. A. García1 et al., Chem. Phys. 152, 204108 (2020).
3. M. Tanaka and Y. Zempo, Annual Report of National Institute for Fusion Science, R03/275 (2021) *).
[important points and figures in English, otherwise in Japanese]

