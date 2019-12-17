sandeep@server1[/usr/local]$ sudo wget http://circos.ca/distribution/circos-0.69-6.tgz
sandeep@server1[/usr/local]$ sudo tar -xzvf circos-0.69-6.tgz
# make symbolic link
sandeep@server1[~]$ sudo ln -s /usr/bin/env /bin/env
sandeep@server1[~]$ sudo ln -s /usr/local/circos-0.69-6/bin/circos /usr/local/bin/circos
# get a list of required perl modules
sandeep@server1[/usr/local]$ circos -modules
# install missing modules
sandeep@server1[~]$ sudo perl -MCPAN -e shell
cpan[1]> install Config::General
cpan[2]> install Font::TTF::Font
cpan[3]> install Math::Bezier
cpan[4]> install Math::Round
cpan[5]> install Math::VecStat
cpan[6]> install Params::Validate
cpan[7]> install Regexp::Common
cpan[8]> install Set::IntSpan
cpan[9]> install Statistics::Basic
cpan[10]> install Text::Format
# check again to make sure that all tests are ok
sandeep@server1[/usr/local]$ circos -modules
# test man page
sandeep@server1[~]$ circos -man
# update setting
# change "file_delim = \s" to "file_delim = \t" (line 22)
sandeep@server1[/usr/local]$ sudo emacs /usr/local/circos-0.69-6/etc/housekeeping.conf