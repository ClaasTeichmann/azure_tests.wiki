# Probleme

## Example läuft nicht auf mehreren Prozessoren

### Problem

PALM hängt wenn man mehrere Prozessoren nutzt.

### Lösung (funktioniert nicht)

[Quelle](https://palm.muk.uni-hannover.de/trac/ticket/1380#no1)
Für das _hostfile_ _auto_ einfügen (warum auch immer).

    %hostfile            auto
    %execute_command     mpirun --report-bindings -n {{mpi_tasks}} -hostfile hostfile ./palm

### Problem

PALM läuft nur auf einem Prozessor pro Node.

### Lösung

Den Execude-command folgendermaßen anpassen:

    

### Fehlermeldung


	STDOUT
	
	Warning: Permanently added '10.0.0.4' (ECDSA) to the list of known hosts.
	[xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000001:06315] MCW rank 0 is not bound (or bound to all available processors)
	[xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000000:02033] MCW rank 1 is not bound (or bound to all available processors)
	--------------------------------------------------------------------------
	WARNING: Open MPI accepted a TCP connection from what appears to be a
	another Open MPI process but cannot find a corresponding process
	entry for that peer.
	
	This attempted connection will be ignored; your MPI job may or may not
	continue properly.
	
	  Local host: xxxxxxxxxxxxxxxxxxxxxxxxxf0458d7000001
	  PID:        6322
	--------------------------------------------------------------------------
	

