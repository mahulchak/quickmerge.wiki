# Contig breaking: why and how?

Why should you break a nicely assembled contiguous stretch of sequence and why is this included in _quickmerge_ wiki? If you read our NAR paper that describes _quickmerge_, you must have noticed that the merged assembly sometimes inherits assembly errors from the component assemblies. These situations, counter-intuitively,can reduce the N50 of your merged assembly (they almost never artificially inflate the N50 of the merged assembly). 

So if you can identify where such discordance between the two assemblies are located, you can break such contigs at the points where the discordance begins. Ideally, I would like to include this functionality in _quickmerge_ so that you won't have to do it manually. Unfortunately, under my current workload situation I will need more than 24 hours a day to work on it. In the meantime, I wrote a quick contig breaker program, which one could use to break a contig.

## What you need for contig breaking?

 You'll need two utilities from my [Assembly-utils](https://github.com/mahulchak/Assembly-utils) repo, called [xtrac-contig.cpp](https://github.com/mahulchak/Assembly-utils/blob/master/xtrac-contig.cpp) and [editSeq.cpp](https://github.com/mahulchak/Assembly-utils/blob/master/editSeq.cpp).

## Steps for contig breaking:
### Contig extraction
Add the name of the contig you want to break in a text file ("ctg_name.txt"). Include the '>' character. E.g. 
`>chrName`
Then run _xtrac-contig_ -

`xtrac-contig ctg_name.txt assembly.fasta`

The extracted contig will be in a file called "asm.new.fasta". xtrac-contig can extract any number of contigs you want but here we will stick with just one.

### Break the contig in parts
Lets say the misassembly occurs at position 1001 of your contig. Then you can break it using the _editSeq_ utility in the following way -

`editSeq asm.new.fasta 1001 1001 N`

_editSeq_ will generate three files, with your broken contig parts in p1 and p2 files. _editSeq_ can do a lot of things, including removal/extraction of a chunk of sequence from the middle of a contig. What I described above is only one of its functions. Currently _editSeq_ works on a single contig/scaffold at a time but I will update it in near future so that it can work on multiple sequences.