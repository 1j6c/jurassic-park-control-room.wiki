# File System

The console and the 3D navigator share one fake IRIX disk. `ls`, `cd`, `cat`, `find` work the way you expect. Hidden files need `ls -a`.

```
/
├── bin/                  the usual: sh csh ls cat ps kill who login su fsn winterm toolchest ...
├── dev/                  console, ttyq1, ttyq3, dsk/
├── etc/
│   ├── passwd            everyone on the island, one extra
│   ├── motd              "Welcome to Jurassic Park."
│   ├── hosts             jpsys, ws3 (nedry), lab, dock, shed
│   └── fstab
├── tmp/
│   ├── cc.4127.o         an object file from Nedry's compile
│   └── soda.txt          the vending machine situation
├── usr/
│   ├── jpsys/            the park control system
│   │   ├── control/      jpctl.cfg, grid.status (live)
│   │   ├── security/     fences.cfg (live), keychecks.log, visitor_center/door_locks, genetics_lab/door_locks, cryogenics/vault
│   │   ├── tour/         tour.prog, vehicles.db (live)
│   │   ├── db/           species.db, sensors.db, guests.db
│   │   └── bin/
│   ├── nedry/            his home. whte_rbt.obj, phones.c, todo.txt, core, Mail/inbox, and one hidden file
│   ├── people/           arnold, hammond, muldoon, wu, malcolm, grant, lex, tim, and 1j6c
│   ├── lib/
│   └── sbin/
└── var/
    └── adm/SYSLOG        the live system log, everything that scrolled past in the console
```

Files marked *live* are generated when you read them: they show the current state of the park.

`cat` on `whte_rbt.obj` prints 1.8 megabytes of garbage with a few words buried in it. `door_locks` under `visitor_center` is a control, not just a file: open it in `fsn` and you get buttons.

`find <name>` searches the whole tree. `find notes` is a decent start.
