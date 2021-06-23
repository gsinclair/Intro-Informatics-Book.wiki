It is convenient keeping testing and judging data for all problems in one JSON file, but if larger data sets were to be included, that would be a nuisance. So I think a separate file is necessary.
* DATA.txt contains all small data sets for all problems (this is the status quo as of software version 1.2)
* DATA-sep.txt contains large data sets for all problems

When a user calls `l.test(305)`, the normal small correctness tests would be run, with helpful info in the event of WA or whatever. Then the larger tests would be run, but 