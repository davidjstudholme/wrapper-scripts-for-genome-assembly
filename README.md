# wrappers-for-genome-assembly
Wrapper scripts for implementing Unicycler, Trycycler, etc.

## Scripts and prerequisites

| Script | Purpose |
| --- | --- |
| [do_unicycler.pl](do_unicycler.pl) | Project-specific read preparation and Unicycler wrapper |
| [prepare_nanopore_files.pl](prepare_nanopore_files.pl) | Locate and combine Nanopore runs |
| [do_trycycler.pl](do_trycycler.pl) | Trycycler and alternative assembly workflow wrapper |

These Perl scripts import BioPerl modules and invoke external bioinformatics programs. They contain project-specific paths, filename patterns and assumptions about input reads. Review these before execution; the scripts are historical research utilities, not a general-purpose packaged pipeline.

## Related resources

- [Bacterial genome assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes)
- [Alternative X. vasicola pv. musacearum assemblies](https://github.com/davidjstudholme/xvm-genome-assembly)

See [LICENSE](LICENSE) for the repository licence.
