
### Remove blank lines

```perl
perl -pe 's//\n/'
perl -lne 'print if length' 
```

### Number of words on each line
```perl
perl -alne 'print scalar @F'
```
### Sum of all the fields on a line 
```perl
perl -MList::Util=sum -alne 'print sum @F'
```

### Prepend timestamps to stdout 
```perl
tail -f logfile | perl -ne 'print scalar localtime, " ", $_'
```

### Generate and print 
```perl
perl -le 'print a..z'
perl -le 'print "a"x50' 
```

### Conversion & Substitution 
```perl
perl -pe 's/foo/bar/' 

perl -nle 'print uc'          # upper case

perl -ple 's/^\s+//'          # strip leading whitespaces 
```
### Selective printing 
```perl
perl -ne 'print if 1..10' 
perl -ne '!/regex/ && print
perl -alne 'print $F[0]'      # first field of every word 
```
### Handy Regex 
```perl

/(word).*\1/                  # check if a word appears twice in the string
$str =~ s/(\d+)/$1+1/ge       # increase all numbers by 1 in the string 
@matches = $text =~ /regex/g; # extract all matches 
```

### Module Version
```perl
perl -MModule -le 'print $Module::VERSION' 
```