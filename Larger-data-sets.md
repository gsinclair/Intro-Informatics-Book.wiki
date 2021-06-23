It is convenient keeping testing and judging data for all problems in one JSON file, but if larger data sets were to be included, that would be a nuisance. So I think a separate file is necessary.
* DATA.txt contains all small data sets for all problems (this is the status quo as of software version 1.2)
* DATA-sep.txt contains large data sets for all problems

When a user calls `l.test(305)`, the normal small correctness tests would be run, with helpful info in the event of WA or whatever. Then the larger tests would be run, but of course there's no point dumping loads of data to the screen in the case of an error, so something like this might be the UI.

    Test (4): (1000 elements, random heights)      ... AC
    Test (5): (1000 elements, large gap on one side)   ... WA

We don't want large data sets being loaded into memory and staying there, so:
 * the main JSON would have a key "largetest": True or something, which means...
 * the software knows to load DATA-sep.txt to retrieve the test data, and then...
 * ensure that gets garbage collected

This _may_ be overthinking it.

Also, I think I'll write some code to generate the entire DATA-sep.txt file. Obviously the data itself needs to be generated, but an additional reason is that hand-crafting JSON data is painful.