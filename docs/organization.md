# The rules of Fortrania

What this organization decides for every repository in it: what belongs
here, how it is grouped, and what it is called. How code is written,
reviewed and delivered is each repository's `AGENTS.md` to say, and is not
repeated here.

## What it is for

Fortrania, a translator from FORTRAN 77 to C#, and the libraries
translated with it.

- **They are together because a reader of one wants the others.** Whoever
  finds a translated library wants to know what made it, and whoever
  finds the translator wants to see what it can translate.
- **They are in an organization so that the family has a registry of its
  own**, where a package that is not released yet is private by default,
  and so that a visitor sees the family and nothing else.
- **Kept out**: whatever is neither the translator nor translated with
  it. A library written in C# from the start does not belong here, even
  where it does what a translated one does.
- **One thing more is kept: a saved copy of programs the translator is
  tried on.** It is another author's work as published, held here so that
  a check has a fixed set to fetch. It is no library of the family and is
  never released as one.

## How its repositories are grouped

| Kind | Holds | Example |
|---|---|---|
| the translator | Fortrania itself | `dc-fortrania` |
| a collection | many libraries of one field, translated side by side | `dc-fortrania-numerics` |
| a repository for one library | one library large enough to stand alone | `dc-fortrania-spice` |
| a saved copy | another author's programs, as published, to try the translator on | `burkardt-fortran`, `nist-fcvs21` |

- **A library goes to a collection unless it earns a repository of its
  own.** It earns one where it is not mathematics, a model of something
  in science or engineering; where its terms need handling of their own;
  or where it is large enough to need tests and tools of its own.
- **Which collection is decided by what the library computes.**
  *Numerics* has whatever gives approximate answers in floating point:
  linear algebra, optimization, integration, differential equations,
  special functions, statistics, transforms, and also arithmetic of
  higher precision, interval arithmetic and automatic differentiation,
  which are numerical work on another kind of number. *Symbolics* has
  what computes exactly: computer algebra, combinatorics.
- **In a collection the small libraries share one assembly**, each as a
  class of its own. One assembly holds once what they all use, and one
  package is installed where a dozen would be. A library has a package of
  its own where it is large, is released at its own pace, or needs what
  the others do not: a linear-algebra library with the routines it is
  built on is the case foreseen.
- **A further collection is made when several libraries that qualify
  share a field that fits neither**, and none is made ahead of need.
  *Symbolics* itself is not made until a first library qualifies for it.
- **Not taken: a repository for each library.** It would be dozens of
  small repositories, and a new version of the translator would be a
  change in each of them, where in a collection it is one.
- **Not taken: one collection named for mathematics.** The word promises
  exact and symbolic work, which nearly none of these libraries do, and
  is easily taken for a general mathematics library that is not a
  translation.

## Names

| Named | Form | Example |
|---|---|---|
| a package | `Fortrania.` and what it holds: a collection's field, or the library a repository of its own holds; a library with a package of its own in a collection adds its name | `Fortrania.Numerics`, `Fortrania.Spice` |
| a namespace | the package's name | `Fortrania.Numerics` |
| a repository | `dc-` and its package's name, in lower case with a dash for each dot | `dc-fortrania-numerics`, `dc-fortrania-spice` |

- **Everything is scoped by `Fortrania`**, so that a name says how its
  contents came to be: translated, and not written for .NET. The prefix
  is the organization's on nuget.org, and no one else publishes under it.
- **A library never takes a name of the translator's parts**:
  `Fortrania.Runtime`, `Fortrania.Build`, `Fortrania.Cli` and
  `Fortrania.Plugins` are the translator's, and any part it gains later.
- **A name is never taken from where a library is distributed or from
  who funds or hosts it.** A repository named for a download site or for
  an agency reads as a connection with them, and there is none.
- **A saved copy is named for the work it holds, with no `dc-` and no
  `Fortrania`**: `burkardt-fortran`. Both prefixes say whose work a
  repository is, and a saved copy is not ours. It has no package and no
  namespace.
- **A saved copy may carry the name of the work's author where that is
  what the work is known by, an agency too**: `nist-fcvs21`. The rule
  above is for what is made here, a library or a translation, which a
  name must not tie to anyone else. A saved copy is the author's work
  and nothing else, so the author's name says only whose it is; its
  first lines say that it is unofficial and that the author has no part
  in it.
- **The names took this form once, before anything was released**:
  what was `Dracocephalum.Fortrania.` and `Dracocephalum.` is
  `Fortrania.`, and `dc-spice` is `dc-fortrania-spice`.
- **A namespace does not change once it is released.** A library that
  moves from a shared assembly to a package of its own keeps its
  namespace, and the assembly it left forwards its types.

## What may be in it

- **A library whose terms are plainly permissive, as its authors publish
  them.** Each component carries its own terms file and says that it is
  unofficial; the rule for what is made from another's work is in each
  repository's `agentics/rules/derived-work.md`.
- **Left out**: a library whose terms restrict what it may be used for
  or how what is made from it may be named, and one whose authors
  publish no terms at all, however freely it is passed around.
- **One version of a library, and no more.** A collection of libraries
  made elsewhere often carries copies of others, frozen at its date and
  sometimes changed. Translated here, such a collection refers to the
  library the organization already has and leaves its own copy out. A
  copy that differs is looked at before it is dropped: it may hold a
  fix the library lacks, or a change the collection leans on. Whoever
  needs the collection as it was frozen may keep its copies, which are
  then its assembly's alone and meet no other.
- **A saved copy holds only files whose own text says permissive terms**,
  and the same of every file each program is built with. It is stricter
  than a library's rule on purpose, since nothing is made of it here but
  test results:
  - **One other way in: a work its publisher released as a whole under
    a statement of its own**, published with the work, that puts it in
    the public domain or allows it to be passed on freely, where the
    files carry no terms in their text. The statement is kept in the
    copy word for word, with where it was published, and what it asks
    of whoever passes the work on is done there. The first is a
    validation suite of a government agency.
  - **Its files are as published, byte for byte**, with the address and
    the commit they were taken from, or the archive and its hash, and a
    list that says of every file left out why it was.
  - **A change is taken only as a correction of a fault, published
    under terms that allow it**, each as a commit of its own that names
    where it comes from, after a tag of the copy as published.
  - **It carries the terms its files state, or its publisher's
    statement, not the organization's usual ones**, and says in its
    first lines that it is unofficial and that its author has no part
    in it.
  - **A change that is no correction of a fault is never made in the
    copy.** Whoever runs it keeps such a change as a patch of their
    own, applied to a copy before it is run, and the copy's README says
    where the patches of the project it was made for are.
  - **A version of another author's work is left out even where its
    files say permissive terms**: a library has its own repository
    here, from its own source, or none.
- **What is left out may still be translated on a developer's machine**,
  to try the translator on it. Nothing of it is committed, and nothing
  made from it is published.

## Which way dependencies point

- **Everything builds on Fortrania's runtime, and Fortrania builds on
  none of it.** Its tests may translate a library; its packages refer to
  none.
- **A repository for one library may build on a collection, and a
  collection never on such a repository.**
- **Within a collection, a library with a package of its own may be
  built on by the others**, and builds on none of them but those it was
  written on.

## Adding a repository

The owner of the organization decides, by the headings above.

1. **Place it**: a collection, or a repository of its own, by *How its
   repositories are grouped*; and check *What may be in it* before
   anything is translated for publication.
2. **Name it**, its packages and its namespaces by *Names*.
3. **Initialize it with the toolkit the others were initialized with**,
   private at first. Its `.agentics.yaml` names this organization and
   the address of this document, and its `AGENTS.md` has the row that
   sends a reader here.
4. **Its packages are private until a release.** The organization is set
   to make them so, and every package is listed with what it may be seen
   by after the first deploy all the same.
5. **Its row in the profile**, `profile/README.md` here, when it is
   public.

A saved copy takes steps 1 and 2 and is private at first. It is not
initialized with the toolkit: it holds no code of ours to build, and its
files are not to be changed by a tool. The script that made it is in it,
and makes it again.
