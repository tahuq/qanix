# qanix design notes

These design notes explain why qanix keeps its escape seqs report sorted, small and free of runtime dependencies.

Goal: escape seqs for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Line continuation with leading whitespace is a Python configparser feature, so this case is handled explicitly.
