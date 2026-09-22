# Getting the Park Back

Spoilers. All of them.

## The lockout

After the grid locks, `access`, `fences`, `tour`, `sensors`, `cameras`, `power`, `locks`, `cryo`, `phones` and `kill` are denied. The first two attempts print `ACCESS: PERMISSION DENIED.` The third prints `ACCESS: PERMISSION DENIED....and....` and then it starts: the window with the head, the finger, the voice, and the console filling with the same line forever.

Closing the window opens two more, up to ten. `please` gets you a personal answer and one more window.

You can still investigate: `who`, `ps`, `keychecks`, `ls`, `cat`, `find`, `log`, `status`. And you can still `shutdown`.

## Ending one: the film

```
shutdown
y
```

The daemons halt one by one. The last line reminds you that "all fences" includes the raptor pen. The screen goes black. Press a key.

You're in the maintenance shed with Ellie Sattler, in front of the breaker panel.

1. **Charge the primer.** Click PUMP four times.
2. **Throw the main.** The lever, then the lamp comes on.
3. **Flip the six breakers**, one at a time, any order.

Power comes back. The machine cold-starts. You're back on the desktop, and the log tells you two things: every fence is de-energized, and the visitor center door locks are released. Then the sensors report the raptor pen empty, and the motion sensors put three contacts in the visitor center's east wing, moving toward the control room.

Lex's turn. Open `fsn` (it opens by itself, too). Navigate to `/usr/jpsys/security/visitor_center`, press Tab to select `door_locks`, Enter, and click **ENGAGE LOCKS**. `locks engage` from the console also works, but where's the fun.

The raptors are contained. Now the fences:

```
fences reset
```

Twelve circuits come up, one every half second. The park is nominal. The incident report opens.

## Ending two: the back door

Nedry typed his commands on workstation 3 while everyone was in the room, and the audit log kept them.

```
keychecks
```

Look at the list. One of those lines is not a command. Type it, exactly, at the prompt while the grid is locked.

The keycheck bypass accepts it, whte_rbt.obj is terminated, cameras, sensors, phones and locks come back on their own. The fences don't:

```
fences reset
```

Park nominal. Report. Different recovery path in the report, and the T-Rex may or may not still be out depending on how fast you were.

## The incident report

Time to recovery in park time, how many times you were denied, the path you took, what the park lost (EXP-04, JP-12 and its driver, the embryos, the boat's cargo, the lawyer, and Ray Arnold if you went through the shed), and two quotes. RUN AGAIN restarts. KEEP EXPLORING leaves you in the restored park.
