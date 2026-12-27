# Fortrania

Fortrania translates FORTRAN 77 to C#, and this organization holds it
together with the libraries translated with it.

Every translated library here is unofficial. It is not a product of the
authors of the original, who neither made it nor support it, and each
repository says whose work it translates and under which terms.

## What is here

| Repository | What it is |
|---|---|
| [dc-fortrania](https://github.com/fortrania/dc-fortrania) | the translator: a .NET tool, a build package that translates as a project builds, and the small managed runtime the translated code runs on |
| [dc-fortrania-spice](https://github.com/fortrania/dc-fortrania-spice) | SPICE for .NET: an unofficial port of NASA's SPICE Toolkit to managed C#, translated from its FORTRAN 77 sources |

## What it depends on

What Fortrania stands on that is made elsewhere, and is no part of this
organization:

| Repository | What it is | What needs it |
|---|---|---|
| [dc-numerics](https://github.com/dracocephalum/dc-numerics) | `Dracocephalum.Numerics`: kernels for work over many elements at once, with a chosen accuracy of arithmetic and the same results on every processor, and the functions of mathematics the platform has not | the runtime, and so every translated program: the product of matrices and such functions as `ERF` are its |

It is written in C# from the start and is not a translation, which is
why it is kept apart: this organization holds the translator and what is
translated with it.

## What the translator is checked with

Two more repositories hold other authors' work as it was published, kept
as fixed sets to fetch. Each is unofficial: its author neither made the
copy nor has any part in it, and each says where it is from and under
which terms. Neither is a library of this organization.

| Repository | Kind | What it is |
|---|---|---|
| [nist-fcvs21](https://github.com/fortrania/nist-fcvs21) | conformance | FCVS 2.1, the FORTRAN 77 compiler validation suite of NIST: 192 programs that test a compiler statement by statement |
| [burkardt-fortran](https://github.com/fortrania/burkardt-fortran) | corpus | the part of John Burkardt's Fortran 90 codes that is under the MIT license: 264 test programs with the libraries they use |

- **Conformance** asks whether the translator passes a suite written to
  check the language's standard. **A corpus** asks whether real
  programs, written for use and not as tests, give what a reference
  compiler's builds of them give.
- **Both are run from the translator's repository**, by workflows
  started by hand: the translation of each program is run beside the
  reference compiler's build of it, and what the two print is compared.
- **The copies are never changed for a run.** What a run needs that the
  authors did not write is kept as patches in the translator's
  repository, and each copy's README says where.

## How it is arranged

How the repositories are grouped and named, and what may be added, is in
[the organization's rules](https://github.com/fortrania/.github/blob/main/docs/organization.md).

## Where to ask

Questions and faults go to the issues of the repository they are about,
and only there. The authors of a library that was translated have no part
in its translation and are not to be asked about it.
