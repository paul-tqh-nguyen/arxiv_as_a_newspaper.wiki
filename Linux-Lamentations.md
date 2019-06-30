# [Linux](https://en.wikipedia.org/wiki/Linux) Lamentations

This section includes tips for solving common [Linux](https://en.wikipedia.org/wiki/Linux) issues that have shown to come up when using our tools.

## `Permission denied` via `chmod` issues

If you see any issues like this arise:

```
bash: ./arxiv_as_a_newspaper.py: Permission denied
```

Try running this command from a directory that sees `arxiv_as_a_newspaper.py`:

```
chmod +x arxiv_as_a_newspaper.py
```

See also these resources on [chmod](https://en.wikipedia.org/wiki/Chmod):
* https://ss64.com/bash/chmod.html
* https://linux.die.net/man/1/chmod
* https://catcode.com/teachmod/

