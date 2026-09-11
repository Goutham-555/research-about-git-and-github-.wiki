1. source code control system is written in SNOBOL4 in 1973.
later its version 4 is rewritten in c in 1977.

2.A characteristic feature of SCCS is the sccsid string that is embedded into source code, and automatically updated by SCCS for each revisionThis example illustrates its use in the 

 static char sccsid[] = "@(#)ls.c        8.1 (Berkeley) 6/11/93";

3.version 4 used text based history file format where as earlier used binary based history file format.

4.nterleaved deltas is a way of storing all versions of a file together in one archive.

Instead of saving Version 1, Version 2, Version 3 separately, SCCS weaves their lines together and uses small control markers to say which version each line belongs to.

<img width="996" height="750" alt="image" src="https://github.com/user-attachments/assets/bafcd9f4-0363-4db8-bec4-0ce05808cc63" />

<img width="996" height="750" alt="image" src="https://github.com/user-attachments/assets/eb166a6d-c4b0-4bf7-a34f-e863a81c390b" />
