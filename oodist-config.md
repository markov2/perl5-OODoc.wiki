# Configuration of the oodist script

The oodist command has a few command-line parameters, but most of the facts are configured via the <code>Makefile.PL</code> script which
produces a <code>MYMETA.json</code> file which is actually being used.  The fields in that structure are description on this page.

## Global setup
```perl
my %oodist = (
    %general_options,
    include  => %project_relations,
    use      => %used_relations,
    parser   => \%parser_options,
    tests    => \%test_options,
    release  => \%release_options,
    raw      => \%raw_release_options,
    generate => [ \%format, ... ],
);

WriteMakefile
   ..,
   META_MERGE => {
      ...,
      x_oodist => \%oodist,
   };
```

## General options

```perl
    first_year       => 2003,                  # Year of first release, for copyright statement
    email            => 'perl@example.com',    # contact email address for this project
    license_holder   => undef,                 # defaults to author name
```
When producing a copyright statement, the year range will be created as "$first_year - $this_year".  This also works with "2012-2015,2019" which will end-up as "2012-1015,2019-2025".

## Project Relations (optional)

```perl
    include          => [
        '../OODoc-Template',
    ],
```
List of repository roots for modules which belong to the documentation tree of this module.
Each included distribution needs to support OODoc v3.

## Used Relations (optional)

```perl
    use              => [                      #O  List of repo roots, which are not recursively
        '../Log-Report',                       #O     included in the documentation.
    ],
```
List of repository roots, which are included in the documentation: the "includes" defined in these distributions are not recursively included in the output documentation.

Each included distribution needs to support OODoc v3.

## Parser configuration

```perl
    parser => {
        syntax       => 'markov',              # name or class.  'markov' supports plain pod as well
        skip_links   => [                      # list of classes linked to, but not parsed for the docs
        ],
        pmhead       => 'PMHEAD.txt',          # lines to add to each stripped pm file
        select       => undef,                 # filter filenames, default pod's and pm's in lib/
    },
```
<code>skip_links</code> is a list of packages which will have a manual
page, but cannot be loaded under their name.  Sub-packages are excluded
as well.  For instance, XML::LibXML has many manual-pages without
a package with the same name.

The <code>pmhead</code> can refer to a file which contains the template for data to be headed to the top of each pm-file which had its documentation script.  Quite some meta-data is provided for your template, currently undocumented.  There is a good default.

## Test configuration (optional)

```perl
    tests => {
    },
```
When missing, tests will never be run during the release process.  There are no options yet.

## Release configuration (optional)
```perl
    release => {
        publish      => "$publish/source",
        readme       => undef,
    },
```
The directory where to <code>publish</code> the built distribution, to be uploaded to PAUSE.  When the directory does not yet exist, it is created. The distribution file is named <code>$dist-$version.tar.gz</code>.

You may provide the filename of a pre-produced README file, which will be added to the distribution. 