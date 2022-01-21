# Simple tests

## Hello world!

Example taken from the [MPI-tutorial](https://mpitutorial.com/tutorials/mpi-hello-world/)

mpirun seems to work in principle:

    [23:27] /mnt/batch/tasks/fsmounts/shared/mpitest/mpitutorial/tutorials/mpi-hello-world/code 
    ubuntu@xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000000 mpirun -n 2 -hostfile hostfile ./mpi_hello_world
    Hello world from processor xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000000, rank 0 out of 2 processors
    Hello world from processor xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000001, rank 1 out of 2 processors

or using more threads:

    [23:34] /mnt/batch/tasks/fsmounts/shared/mpitest/mpitutorial/tutorials/mpi-hello-world/code 
    ubuntu@fadb87733ddc4f4a849b79b02f0458d7000000 mpirun -n 4 --use-hwthread-cpus -hostfile hostfile ./mpi_hello_world
    Hello world from processor xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000000, rank 1 out of 4 processors
    Hello world from processor xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000000, rank 0 out of 4 processors
    Hello world from processor xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000001, rank 3 out of 4 processors
    Hello world from processor xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000001, rank 2 out of 4 processors
