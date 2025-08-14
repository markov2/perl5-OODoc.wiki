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
    generate => [ \%format, \%export, ... ],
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

        # Passed to OODoc::Parser::Markov->finalizeManual()
        skip_auto_p  => 0,                     # do not automatically mark call parameters
        skip_auto_m  => 0,                     # do not automatically link packages
        wrap_c    => [ qw/undef true false/ ]  # which words to automatically wrap in C<>
    },
```
<code>skip_links</code> is a list of packages which will have a manual
page, but cannot be loaded under their name.  Sub-packages are excluded
as well.  For instance, XML::LibXML has many manual-pages without
a package with the same name.

The <code>pmhead</code> can refer to a file which contains the template for data to be headed to the top of each pm-file which had its documentation script.  Quite some meta-data is provided for your template, currently undocumented.  There is a good default.

### Specific for the "markov" parser

The parser will simplify your syntax a bit, by automatically wrapping some words in "C<>".  Also, it knows which call parameters you
use, so it will automatically wrap them in "P<>".  It cannot safely detect option names, so you must wrap them in "P<>" yourself.
Package names found in the text (presuming they contain at least on "::" separator) will be linked automatically as well.
The manual page of OODoc::Parser::Markov section DETAILS gives the full story.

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

## Raw release configuration (optional)

```perl
    raw  => {                                  #O Keep development sources as package
        publish      => "$publish/raw",        #  where a $dist-$version-raw.tar.gz is produced
    },
```
When configured, the release process will create an archive in the <code>publish</code> directory, which contains the content of <code>MANIFEST</code> and <code>MANIFEST.extra</code>.  The name of this file is <code>$dist-$version-raw.tar.gz</code>.

When you use a version control system, then this archive is not adding anything.  This option is just backwards compatibility with
the time before git/github.
    raw      => \%raw_release_options,

## Generate format POD
```perl
    generate => [
      { format       => 'pod3',
        podtail      => 'PODTAIL.txt',
      },
    ]
```
Documentation is extracted from the source pm-files, and then reformatted into plain POD included in the distribution.  The pod files are converted into manual-pages on the destination system. At the moment, there are three ways to generate the POD, which are actually producing close to the same output.

The podtail file is a template which is added to each produced pod file.  It contains copyright statements and any other chapter you like.  A long list of variables (not documented here yet) can be filled in.

## Generate format HTML
```perl
    generate => [
     { format       => 'html',
        webpages     => "$publish/html",        # where the pages are created
        templates    => './html',               # templates to be used
        docroot      => '/oodoc/html',          # the root for each generated website link
        publish      => "$publish/htmlpkg",     # where a $dist-$version-html.tar.gz is produced
        stylesheet   =>'/oodoc/html/oodoc.css', # use the generic style sheet (under docroot)
      }, ]
```
Produce static pages with the documentation, plus a <code>jump.cgi</code> website script to handle links.  The <code>docroot</code>
usually is the default <code>/</code>.  Without <code>publish</code> directory, that pacakge is not produced.

To start, you need to copy the <code>html/</code> sub=directory of the OODoc distribution, and adapt it to your needs.

## Generate export
```perl
    generate => [
      { export       => 'website',             # Name of export
        serializer   => 'json',                # Serializer to produce export
        markup       => 'html',                # markup to be used for the output texts
        publish      => "$publish/doctree",    # where the $dist-$version-$name.json will be produced
        include_manuals => undef,              # array of package prefixes
      }, ],
```
When you create an export of the parsed documentation, you can use the <code>--exports</code> or <code>--export $name</code> to <code>oodist</code>.  The output is generated in the C<publish> directory (default the current directory).  You may specify an ARRAY of manuals which are to be included in the result.

At the moment, only serializer <code>json</code> with texts in markup <code>html</code> is implemented.