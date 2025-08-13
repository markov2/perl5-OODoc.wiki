# Welcome to the perl5-OODoc wiki

This distribution comes with two faces:
  1. the <code>OODoc.pm</code> Perl library, which purely focuses on extracting and then formatting manual pages; and
  2. the <code>oodist</code> script, which helps you producing good Perl modules including the documentation.

## The oodist script

The (complex) configuration for oodist is read from <code>MYMETA.json</code>.  To get it there, you need to add it to the
<code>Makefile.PL</code> and then run <code>make</code>.

To start with using OODoc for your project with use of oodist, take the following steps:
  1. edit Makefile.PL
  2. merge the content with the output of "oodist --config3" on top of the file
  3. merge the content with the output of "oodist --merge3" in the WriteMakefile
  4. change the "oodist" part to your liking: [[oodist config]]
  5. save, "make"

Now, the <code>oodist</code> script is ready to be used.
