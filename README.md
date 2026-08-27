# COMMANDS
ClearPath MCP automatic commands on multiple wait for files


How to find files, only the names on a determined pack:

```
    FILE (USERCODE)LB/=/LIBNAME/= ON PACKNAME {sh name}
```

```
  RUN COMMANDS;TASKVALUE=<MIX>;FILE COMANDOS=ARC/...;
```

## Getting the sources off the MCP machine

`control_batfiles.bat` drives FTP through `control_getfiles`, which is not tracked:
it carries the host, usercode and password of the machine the sources live on.
Copy `control_getfiles.example` (and `symbol_getfiles.example` where present) to the
name without the suffix and fill in your own values.

## License

MIT — see [LICENSE](LICENSE).
