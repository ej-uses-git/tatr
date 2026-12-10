# Make the grep command configurable for `tatr-ref`

- STATUS: CLOSED
- PRIORITY: 100
- TAGS: scope

Maybe some sort of a config file in home folder. It must be per user, not per repo. You may need to use https://github.com/tsoding/shlex.h for this.

---

Also put the suffix in there (the default value for the `-s` flag of `tatr-new`)

---

We could maybe even use environment variables instead of config files? Though, for example, git can do both envars and config.

---

Configured, with a `TATR_GREP_OPTIONS` environment variable.
Splits the variable by whitespaces, and appends the options into the `grep` command.
Still - could potentially use a config option if there ends up being a config file.
