
### Remove blank lines

```perl
perl -pe 's//\n/'
perl -lne 'print if length' 
```

| Task | One Liner |
| ----- | ------- |
| Remove blank lines | perl -pe 's//\n/' <br/> perl -lne 'print if length'  |
| Number of words on each line | perl -alne 'print scalar @F' |
| Sum of all the fields on a line | perl -MList::Util=sum -alne 'print sum @F' |
| Prepend timestamps to stdout | tail -f logfile \| perl -ne 'print scalar localtime, " ", $_' |
| Generate and print | perl -le 'print a..z' <br/> perl -le 'print "a"x50' |
| Conversion & Substitution | perl -pe 's/foo/bar/' <br/> #upper case <br/> perl -nle 'print uc' <br/> #strip leading whitespaces <br/> perl -ple 's/^\s+//' |
| Selective printing | perl -ne 'print if 1..10' <br/> perl -ne '!/regex/ && print <br/> #First Field of every word <br/> perl -alne 'print $F[0]' |
|Handy Regex | #check if a word appears twice in the string <br/> /(word).*\1/ <br/> #increase all numbers by 1 in the string <br/> $str =~ s/(\d+)/$1+1/ge <br/> #Extract all matches <br/> @matches = $text =~ /regex/g; |
| Module Version | perl -MModule -le 'print $Module::VERSION' | 