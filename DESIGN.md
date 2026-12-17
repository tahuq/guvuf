# guvuf design notes

These design notes explain why guvuf keeps its long score report sorted, small and free of runtime dependencies.

Goal: long score for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Symlinks can make two different paths point to one file, so this case is handled explicitly.
