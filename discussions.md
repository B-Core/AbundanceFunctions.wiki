creason [11:03 AM] 
@janice @estabroj, as Julja mentioned, I'm just starting an RNAseq project (with Zebrafish). Since it's still fresh in your minds, could you give me a quick walkthrough of our workflow?

estabroj [11:07 AM] 
@creason absolutely :slightly_smiling_face: @janice sent me a markdown file that did a really nice job of explaining the workflow. I have since updated the workflow with the updated code from GitLab. I can send you the markdown she sent me and turn my code into a markdown so you can follow along the Morrison RNAseq analysis I just finished. :slightly_smiling_face:

creason [11:08 AM] 
Awesome! @ariel.balter would that be beneficial for you too?

ariel.balter [11:08 AM] 
Yes!

Pinned by you 
Yesterday at 11:28 AM Pinned by you
janice [11:10 AM] 
https://ohsu.box.com/s/g1yf63xnh5ok5t6hab4kjwwh70b3qvsk

estabroj [11:11 AM] 
added and commented on this Markdown (raw) snippet: analysisR.md
Some of the function calls and source code are deprecated. I will upload a new markdown citing the new code from GitLab in a bit :slightly_smiling_face:

janice [11:11 AM] 
I put my very outdated markdown into RSchweitzer’s Notes directory. box link above (edited)

ariel.balter [11:11 AM] 
Hey kool! Box didn’t used to render .md files.

estabroj [11:12 AM] 
It was still really helpful for me to look through so I could get my head wrapped around the basic workflow :slightly_smiling_face:


janice [11:12 AM] 
I thought that was nifty

[11:14]  
oh and do you need the star aligning flowchart as well?

creason [11:14 AM] 
Sorry if I'm being a little dense, but do you also have documentation for the workflow prior to alignments? I wasn't sure if we have a standard protocol for read processing, star parameters, etc.

[11:14]  
haha! Yes!

janice [11:32 AM] 
okay. I’m trying to give this so it’s not completely confusing. . . .

[11:34]  
GenomicsFunctions repo has mouse/human_nofastqc_rnaseq_STAR.sh

janice [11:35 AM] 
uploaded this image: rnaseqSTAR.png

ariel.balter [11:35 AM] 
Nice!

creason [11:36 AM] 
Yes, very nice!

janice [11:36 AM] 
I can go over that center box of variables, which is everything that needs to be changed. (edited)

creason [11:37 AM] 
Did we decide to save code in client folder or can we create a new branch of the repo?

janice [11:39 AM] 
I think a new branch for the Abundance/Associations functions but all you need from Genomics Functions is this single bash script mouse/human_nofastqc_rnaseq_STAR.sh. Which is customized to the location of your files in your client folder so I’m not sure if branching is necessary (edited)

creason [11:40 AM] 
It sounds like I will need to modify for Zebrafish though

janice [11:40 AM] 
Because you’ll have a new reference?

creason [11:41 AM] 
Yes, am I correct in assuming `mouse/human_nofastqc_rnaseq_STAR.sh` is only set up for mouse and human?

janice [11:41 AM] 
Maybe ask what @abaratt did for his chickens:chicken: (edited)

[11:41]  
SRugonyi

creason [11:42 AM] 
Ok, I was also just asking about the branch thing because even if something isn't needing to be modified, it would provide a snapshot of the code for that project

[11:42]  
Maybe I need to ask to the rest of the group

janice [11:44 AM] 
I agree. Like I said it is only for that single script though. So if you can branch for that one script (vs the repo, I don’t think I used anything else in GenomicsFunc) it would probably make sense.

creason [11:45 AM] 
Oh, ok. I see what your saying

janice [11:45 AM] 
You will also need condor_cmd.sh in UtilityFunctions

creason [11:52 AM] 
Can I get help with `setfacl`, I haven't had to set acl's before

janice [11:53 AM] 
so  . . .
1) Edit the …_nofastqc_rnaseq_STAR.sh to your project directory structure. It helps to look at the older projects like (RSchweitzer or morrision(?) @estabroj ) to see the organization of the directories. It’s very specific and kind of a pain but made sense once I did it.
2) make your todo.txt with something like this `ls data/fastq|sed -e 's/.fastq.gz//' > todo.txt`
3) Then this  `./code/condor_cmd.sh patterja RSchweitzer_RNA160803RS /.../RSchweitzer_RNA160803RS/code/mouse_nofastqc_rnaseq_STAR.sh 15 '34 GB' todo.txt 86400  > RSchweitzer_condor.cmd` will make your submit script

creason [11:54 AM] 
@janice, are the projs on CompBio still? Should I start this project on BioCoders?

janice [11:54 AM] 
@creason did you mean to put that in #all_things_biocoders with the permission discussion?

creason [11:54 AM] 
No, I just figured I would ask you guys

janice [11:55 AM] 
I’ve never set acls either

creason [11:55 AM] 
But I guess it depends on where your current projects are

[11:55]  
We should be starting projects on biocoders right?

janice [11:55 AM] 
¯\_(ツ)_/¯


estabroj [11:56 AM] 
Also @creason, you will likely need to pull the ensembl gtf file and fasta files for Zebra fish, unless we already have them. I generated the star index for my fasta manually. I had to for Rat.

creason [11:56 AM] 
I may have set them up already...I can't remember

[11:56]  
I needed them for another zebrafish project

[11:57]  
It sounds like the permissions on biocoders is already having problems...I don't even want to get involved with that

janice [11:58 AM] 
the BioCoders and CompBio conflicting versions of everything is screwing a bunch of my code up actually. My .bash_profile is a mess

creason [11:59 AM] 
Mine is too

[12:00]  
I have multiple versions of my .bash_profile saved too, because I'm so worried about things breaking and then having to spend half the day fixing paths

janice [12:00 PM] 
I know. I have done this multiple times.

creason [12:00 PM] 
I spend so much time on google compute, that it's always a rude awakening when I have to do work on exacloud

janice [12:09 PM] 
@estabroj Would you mind sharing your updated markdown too?

estabroj [12:10 PM] 
Of course! I am putting the final touches on it now :slightly_smiling_face:

ariel.balter [12:32 PM] 
I have been putting my projects in BioCoders. I was able to set acls so that no one but me and the client (and Julja) can see the files. But I’m very much not good at acls.

creason [1:09 PM] 
@ariel.balter How do I set acls/permissions for projects in biocoders?

ariel.balter [2:11 PM] 
I did, from in BioCoders/ProjectCollaborations:

```
setfacl -m group:AlumkalLab:rx- AlumkalLab
setfacl -m user:burchard:rwx AlumkalLab
```

[2:12]  
But first I think I did like 700 or something.

ariel.balter [3:20 PM] 
Did you try it?

creason [3:21 PM] 
Yes, it's working, thank you

ariel.balter [3:22 PM] 
Great!


----- February 3rd -----
ariel.balter [10:20 AM] 
Could someone hook me up with some RNA seq data to play with?

janice [10:20 AM] 
You should ask Julja for a client data set, maybe?

[10:22]  
If you don’t want to do that you could probably duplicate some of these analysis we’ve done already …

ariel.balter [10:22 AM] 
That would be the best—then I would know what I’m supposed to see!

creason [10:23 AM] 
@janice He might be able to use the sim data you use

ariel.balter [10:23 AM] 
I’m asking Julja if you can share with me.

creason [10:23 AM] 
sim data could be used by anyone, so its easy

janice [10:23 AM] 
hmm. You could probably do that but it’s kind of odd/special. It’s these qiagen tagged RNAseq, which is more of a targeted panel (edited)

ariel.balter [10:23 AM] 
She says I can use DE_RNA160603

estabroj [10:53 AM] 
added and commented on this Plain Text snippet: AbundanceExampleWorkflow.Rmd

```
---
title: "JM_RNA151015 Trial RNAseq Analysis"
author: "Joey Estabrook"
date: "February 2, 2017"
output: html_document
1 Comment Click to expand inline 476 lines
```

Here is the markdown to the abundance workflow that uses the updated Abundance and Association functions from GitLab.

janice [10:54 AM] 
nice! Thanks @estabroj


estabroj [10:55 AM] 
No problem :slightly_smiling_face:

creason [11:11 AM] 
@janice Can you explain this line in the condor.submit script

`arguments=$(Process):patterja:/home/../projs/RSchweitzer_RNA160803RS:todo.txt:no:no`

janice [11:14 AM] 
That line gets parsed by the  . . .nofastqc_rnaseq_STAR.sh

[11:14]  
by this sed mushiness:

```
# arguments
var=$1
eval `echo $var| sed -e 's/^\([^:]\{1,\}\)\:\([^:]\{1,\}\)\:\([^:]\{1,\}\)\:\([^:]\{1,\}\):\([^:]\{1,\}\):\([^:]\{1,\}\)$/n=\1 u=\2 mydir=\3 fil=\4 pr=\5 strand=\6/'`
myfile="$mydir/$fil" #listfile of samples, one per line
mynum=`expr $n + 1`
```

creason [11:15 AM] 
Yes, I'm modifying that script now to work with zebrafish and in biocoders. I just wanted to ask since I haven't gone through that script extensively yet

[11:16]  
So it's process:user:project folder:file with list of samples:pairedend:stranded?

janice [11:17 AM] 
yupyup. It’s kind of confusing at first and there are a lot components of it that are dead/not used (picard mark dups, read group headers, etc)

[11:17]  
yes

creason [11:17 AM] 
Ok, that's where I was getting confused

[11:17]  
What does process get used for?

janice [11:18 AM] 
It counts the number of lines in your list of samples/todo.txt

[11:18]  
and takes it line by line

creason [11:19 AM] 
Oh!! I get it

janice [11:20 AM] 
with these guys
```
myfile="$mydir/$fil" #listfile of samples, one per line
mynum=`expr $n + 1
```
(edited)

[11:24]  
you don’t have paired end data right?

creason [11:24 AM] 
no, single

janice [11:24 AM] 
I think that parts broken too

creason [11:24 AM] 
And this script expects a certain file structure within the project dir, is that correct? (edited)

janice [11:28 AM] 
yup. I think the only thing that doesn’t get checked in the bash wrapper is the data/fastq directory

creason [11:29 AM] 
Yea, that's where my questions were leading to, how do I need to set up the data dir?

janice [11:31 AM] 
`data/fastq/` should have sym links to all your fastq files because the actual fastqs from mpssr are usually buried in projectdir/lane/blah/blah or for example `/home/…/projs/RSchweitzer_…/data/RNA160803RS/160923_D00735_0144_ACA81HANXX/RNA160803RS/.._0336_P7_1-S_Ovation_S19_L004_R1_001.fastq.gz` (edited)

creason [11:33 AM] 
ok, thank you


[11:37]  
Oh that was my other question, if there are multiple fastq files for a given sample, do they need to be `cat` together into a single fastq file?

janice [11:39 AM] 
good question. That’s what I have done in the past back in the day when I thought I needed  multi-lane sequencing, with `gzip -c`.

[11:42]  
Yeah I would cat them together. The only benefit I would see in keeping them separate is that it would align faster but STAR is super fast so that won’t be problem

creason [11:44 AM] 
Yea, I was more thinking about the disk space used

janice [11:44 AM] 
Good point! Here I am hogging terabytes with my SMMART_FusionDetection directory

[11:47]  
It’s not my fault though some of these methods create multiple pileups, fasta files for self homology, etc. I can’t just delete them!

[11:48]  
It might be better to merge bams than it is to have multiple fastqs. ask Julja.

ariel.balter [11:55 AM] 
hey @janice — if you use `sed -E` then you don’t have to escape all the parens!!!

```
sed -e 's/^([^:]{1,})\:([^:]{1,})\:([^:]{1,})\:([^:]{1,}):([^:]{1,}):([^:]{1,})$/n=\1 u=\2 mydir=\3 fil=\4 pr=\5 strand=\6/'`
```
(edited)

[11:56]  
A bit easier on the eyes :slightly_smiling_face:

creason [11:56 AM] 
I think that's John's code

janice [11:56 AM] 
oh my gosh. I *hate* that sed command.

creason [11:56 AM] 
haha

janice [11:56 AM] 
I think it’s John’s code but Julja sed command

ariel.balter [11:56 AM] 
You posted it. It’s your responsibility now.

creason [11:56 AM] 
Ah

[11:57]  
haha

janice [11:58 AM] 
Yeah I’ll work on updating the star pipeline once I get the clinical workflow going. It definitely could use some updating.

creason [12:00 PM] 
Need to dockerize and [insert favorite workflow language]-ize! (edited)


ariel.balter [12:01 PM] 
^^^ LOL


----- February 6th -----
creason [9:56 AM] 
Is this `gene2ENSfile="/Path/to/gtfs/gene2ensembl.gz"` unique to each organism?

janice [10:06 AM] 
yes

creason [10:07 AM] 
How do I find it for my organism?

janice [10:09 AM] 
I think that’s in the markdown analysis.R.md

creason [10:10 AM] 
I have the gtf and the taxid

janice [10:14 AM] 
hmmm. I thought it was but maybe not? I think the current file is from here ftp://ftp.ncbi.nih.gov/gene/DATA/ and the readmes aren’t too clear about different files for species

creason [10:14 AM] 
Yes, I found that one as well

[10:14]  
But wasn't sure if I needed to look for a species specific one

[10:14]  
Or if I need to create it

[10:15]  
If it's not species-specific, then we should probably put it in a central location (so that I can use it :P)

janice [10:16 AM] 
```
===========================================================================
gene2ensembl                                    recalculated daily
---------------------------------------------------------------------------
           This file reports matches between NCBI and Ensembl annotation
           based on comparison of rna and protein features.

           Matches are collected as follows.
           For a protein to be identified as a match between RefSeq and
           Ensembl, there must be at least 80% overlap between the two.
           Furthermore, splice site matches must meet certain conditions:
           either 60% or more of the splice sites must match, or there may 
           be at most one splice site mismatch.

           For rna features, the best match between RefSeq and Ensembl is 
           selected based on splice site and overlap comparisons. For coding 
           transcripts, there is no minimum threshold for reporting other than 
           the protein comparison criteria above. For non-coding transcripts, 
           the splice site criteria are the same as for protein matching, but 
           the overlap threshold is reduced to 50%.

           Furthermore, both the rna and the protein features must meet these 
           minimum matching criteria to be considered a good match.  In 
           addition, only the best matches will be reported in this file.  
           Other matches that satisified the matching criteria but were
           not the best matches will not be reported in this file.

           A summary report of species that have been compared is contained
           in another FTP file, README_ensembl (see next item).

           More notes about this file:

           tab-delimited
           one line per match between RefSeq and Ensembl rna/protein
           Column header line is the first line in the file.
```

creason [10:18 AM] 
```
7955    Danio rerio Annotation Release 105    GRCz10    87    GRCz10    20161210
```
Looks like I'm on the list

[10:19]  
Can I request someone who has used the file before to put it somewhere in BioCoders?

janice [10:19 AM] 
Yup where is it again?

creason [10:19 AM] 
The file? No idea

[10:19]  
Oh, do you mean the ftp site?

janice [10:19 AM] 
ah that would be helpful

[10:20]  
one sec

creason [10:20 AM] 
I assumed we had a local copy somewhere, but I could just download it

janice [10:24 AM] 
`...BioCoders/DataResources/AnnotationSources/ncbi`

creason [10:24 AM] 
thank you!

[10:25]  
Another question: is `AbundanceFunctions/ReadAndParse.R"` deprecated?

janice [10:25 AM] 
no prob. fyi. it was (and also is) in here `…CompBio/genomic_resources/anno_sources/ncbi/`

[10:26]  
not sure but a good place to see if it is the mindmap that mark made that I can’t ever seem to remember where it is (edited)

creason [10:27 AM] 
Ok, I'll look for it

creason [1:55 PM] 
What is this for?
```
useme.cols: '(C|D)' -- custom regex for processed data to retain and normalize
```

janice [1:56 PM] 
what line approx? (edited)

creason [1:57 PM] 
In your analysis.R file?

[1:57]  
Line 50

[1:57]  
`useme.cols = 'RS'`

janice [2:00 PM] 
so this part
```
readpattern='0336.*Ovation'
useme.cols = 'RS'
label.from.colname='^.*RS_([^R]+).*$'![][]
```
are kind of setting up for the sample groups and labels you will see in

[2:00]  
 ```
STAR.data = read_STAR(useme.cols=useme.cols,label.from.colname=label.from.colname,annCol.label=annCol.label,annCol.names=annCol.names,annCol.normBy=NULL,annCol.lmBy=annCol.lmBy,readpattern=readpattern,unstranded.col = list(gene.counts = c(1:4),SJ.counts = c(1:3,7)))
```

[2:00]  
your STAR.data object

[2:01]  
I don’t remember exactly. Maybe @estabroj might be able to get you more details but it sets up the sample names so your plots later have the correct labels too and the colors are grouped correctly

creason [2:02 PM] 
Yea, I've been struggling with that section more much than I should be...

janice [2:03 PM] 
It was confusing for me, so I didn’t annotated it very well, so it’s probably why it’s confusing for you (sorry). I would try creating the STAR.data object and look at your matrix labels maybe to see you got the right grouping and labels?

creason [2:04 PM] 
Ok, thanks :slightly_smiling_face:

janice [2:05 PM] 
Like I think `label.from.colname='^.*RS_([^R]+).*$'![][]` was trying to extract a unique read identifier from all the `RNA160803RS_0336_P7_1-S_Ovation_S19_L004_R1_001.fastq.gz`

creason [2:06 PM] 
Yes, that's what I gathered. Just trying to make sure I'm applying it right to my dataset

janice [2:07 PM] 
And since there were like 4 conditions for this data set (ovation vs truseq, 0336 vs IY27, S13-S20) I kinda needed the whole thing

creason [3:29 PM] 
@estabroj Can you shed some light on this section:
```
# set up to read in STAR alignments
readdir = '/Path/to/JM_RNA151015JM/results'
readpattern='^RNA1'
useme.cols = 'RN'
label.from.colname='^.*JM_(.+)_R1_001' #this is unique

annCol.names='group'
annCol.lmBy='pressure'
annCol.label ='^.*JM_(.+)_R1_001'
samps = dir(path=readdir, pattern=readpattern)
# trimmed sample labels
samp.labels = gsub(label.from.colname,'\\1', samps)  
```

[3:30]  
I'm still really confused about `label.from.colname`, `annCol.names`, `annCol.lmBy`,  and `annCol.label`

janice [3:30 PM] 
those are part of the attribs of STAR.data

creason [3:30 PM] 
It seems like the point is to group your samples by condition/treatment/etc, is that right?

janice [3:31 PM] 
if that exists still, right?

creason [3:31 PM] 
yes

estabroj [3:31 PM] 
Yeah of course! Sorry I wasn’t able to respond earlier. Yes exactly.

creason [3:31 PM] 
No worries, I've been going back and forth between this project and another, so I've been a little slow to figure it out

estabroj [3:34 PM] 
You will be able to add additional conditions after you read in the STAR data, but for now, label.from.colname is set to regex out a unique identifier for each fastQ file. If you look at the samples in the JM_RNA151015JM directory. I have it set up so the label.from.colname retains the replicate number and a way for me to differentiate from conditions. These identifies need to match up with the samples that you have listed in your experimental_design.txt file.

creason [3:35 PM] 
Ok, that's what I figured

estabroj [3:37 PM] 
The annCol.names  is setting the name of the list that your samples will be read in as. This can be whatever makes sense for your analysis. The annCol.lmBy is a named row in your experimental_design.txt that you want to base your lm on. If you want to add co-variates to that analysis you can later on when you regressMatrix.

creason [3:40 PM] 
Ok, so I think that's where I'm still confused

[3:40]  
What's the difference between `annCol.names` and `annCol.lmBy`

[3:40]  
Maybe I need an example

janice [3:41 PM] 
I think . . .
```
annCol.names=[1,1,2,2,3,3]
annCol.lmBy=[A,B,A,B,A,B]
```
?

[3:41]  
something like that

creason [3:41 PM] 
I tried doing something like that with annCol.names and it gave me an error saying the vector length wasn't right

janice [3:42 PM] 
oh right one of those is a unique identifier

creason [3:43 PM] 
So I'll explain my design, and maybe you guys can direct me. I'm working with 4 genotypes of zebrafish: wild type, mutant 1, mutant 2, overexpressor 1. There's 3 reps of each.

[3:45]  
So would I use annCol.names to bin the samples into those genotypes?

estabroj [3:49 PM] 
added this Plain Text snippet
I used annCol.names to provide a unique identifier for each sample. I then generated my experimental_design.txt based on those unique identifiers. For example. For the JM_RNA15 proj I mentioned above. My experimental design would be:
sample  511_S1_L001 511_S1_L002 513_S2_L001
pressure    60  60  60
replicate   No  Yes No
ID  511 511 513
Add Comment

estabroj [3:53 PM] 
Do you plan on normalizing your data in one batch?

creason [3:54 PM] 
Probably, but the samples were split over 3 lanes, so I may need to take that into account. For now, I'm just trying to get through the code once and see how the data look

[3:55]  
I haven't been told of any other batch effects that would be present

estabroj [3:58 PM] 
Ok sounds good. I wouldn’t worry about the annCol.names. If you look at the markdown file, when we read in the experimental_design.txt after performing the normalization, we assign those groups to the matrix. This is performing the same function as the annCol.names.

estabroj [3:59 PM] 
added this Plain Text snippet
## custom: reannotate from metadata
md.dt = fread(md.file)
# map annotation to read matrix
idx2 = match( colnames(STAR.data$LoM.raw[[1]][[myreads]]), names(md.dt) )
idx1 = which(!is.na(idx2)); idx2 = idx2[idx1]
Add Comment Click to expand inline 17 lines

janice [4:03 PM] 
what is md.file? metadata.file==experimental design file? (edited)

[4:06]  
md.file=metadata=annCol=experimental design?

creason [4:06 PM] 
md.file==experimental design file

estabroj [4:07 PM] 
yup :slightly_smiling_face:

janice [4:07 PM] 
that’s not confusing at all

estabroj [4:07 PM] 
haha not at all :slightly_smiling_face:


----- February 7th -----
creason [8:29 AM] 
How much memory is needed for the producing the qc plots? I keep getting a segment fault

estabroj [8:46 AM] 
Hmmm. Strange. I have been running mine locally and haven’t encountered any memory issues.

janice [9:28 AM] 
what is your R_LIBS_USER?

creason [9:29 AM] 
`..../CompBio/lib/R/library/`

janice [9:32 AM] 
try including the tempwork and RestoreInProgress stuff `"/home/exacloud/lustre1/CompBio/lib/R/library:/home/exacloud/tempwork/CompBio/lib/R/library:/home/exacloud/tempwork/RestoreInProgress/CompBio/lib/R/library"`

creason [9:32 AM] 
Is R_LIBS and R_LIBS_USER mostly the same?

janice [10:20 AM] 
I think so.


----- February 8th -----
creason [10:19 AM] 
So, I've got the qc plots...and I have no idea how to interpret them

janice [10:21 AM] 
video conference with @theresa. I could stumble through it but it always makes _so_ much sense when she explains them to me.

[10:21]  
and then I lose it

creason [10:22 AM] 
Ok, thanks :slightly_smiling_face:

janice [10:23 AM] 
was your segment fault some kind of binning error?

creason [10:24 AM] 
It was due to the large number of splice junctions

[10:24]  
Although the weird thing was R never used more than ~1.5Gb of RAM


----- Yesterday February 16th, 2017 -----
creason [2:21 PM] 
Anyone have time for some tech support? I've ran the basic regression based on group for my data, but am not really sure what needs to happen next. I do have the analysis.R examples, but was hoping I could get more information about what the next steps are doing

janice [2:24 PM] 
I would probably have more questions than answers

creason [2:25 PM] 
haha, no worries. I meant to ask Theresa before she left, but didn't find time

janice [2:26 PM] 
Arie might be able to help

[2:26]  
or Julja

creason [2:53 PM] 
Yes, but I thought someone with less experience with the workflow might be able to explain it down to my level of understanding :stuck_out_tongue:

janice [2:55 PM] 
i know exactly what you mean.

creason [2:55 PM] 
@estabroj, how comfortable are you with the abundance workflow?

ariel.balter [2:56 PM] 
Where is that flowchart Theresa made?

[2:57]  
I’m not finding it in the gitlab repo.

creason [2:57 PM] 
I think it's in box

estabroj [2:57 PM] 
Opps sorry I have been out of the conversation, I wasn’t getting slack notifications for some reason. I am pretty comfortable with it and am happy to help with any questions you have.

[2:58]  
So you have done QC and determined best normalization method. Have you performed pathway enrichment?

ariel.balter [2:58 PM] 
I don’t see it here. https://ohsu.app.box.com/files/0/f/18232556954/AbundanceFunctions

[2:58]  
I”m thinking of the one with A B C

creason [2:59 PM] 
That's for the association functions

[2:59]  
Here: https://ohsu.app.box.com/files/0/f/18232421945/AssociationFunctions

ariel.balter [2:59 PM] 
Oh. Darn. It would be nice to have one for Abundance. Her slide show had the order of events.

creason [3:01 PM] 
So I have made the QC plots. I haven't determined the best normalization method to use, because I was wrapped with the data looking odd in how they clustered. So for now, I have split the samples into two groups and reran the bias reduction and qc plots. I also ran the basic regression by group. Now I'm not really sure what to do

[3:02]  
QC plots are here: https://ohsu.app.box.com/files/0/f/18639689964/Plots

estabroj [3:02 PM] 
Can you send me a link to the new QC plots on box?

[3:02]  
Ha read my mind

creason [3:02 PM] 
grp2 is the group I will be focusing on

estabroj [3:03 PM] 
Ok. Let me peruse real quick. How do the grps differ?

creason [3:05 PM] 
There is some unknown factor that makes the groups fundamentally different. If you look at the all_samples qc plots, you'll see the samples cluster into separate groups (not based on genotype, treatment, or any other factor we can come up with). So I just separated the samples by how they clustered into groups

[3:05]  
grp2 is of more interest because there are 2 reps of the control and mutants of interest (edited)

[3:07]  
I forgot to upload the 8p and 8q plots; those should be uploading now

estabroj [3:08 PM] 
Aw I see. It looks loess does a nice job of normalizing for grp2.

[3:09]  
are BIO, LEF, and KRM mutants? Do they expect them to behave similarly?

creason [3:10 PM] 
It is possible for LEF and KRM to behave similarly, and it's possible that BIO would behave dissimilarly, but I can't say for sure. That's one of the questions for the experiment

[3:10]  
LEF and KRM are mutants that affect the same pathway (edited)

[3:11]  
BIO is a drug that also affects that pathway, but acts to overexpress genes in the pathway

[3:13]  
Also @estabroj, if it's easier, I can video chat too

estabroj [3:14 PM] 
sounds good. Want to jump on jabber if no one is using it right now?

creason [3:14 PM] 
We can use slack too

estabroj [3:14 PM] 
Oh really? Cool!

ariel.balter [3:24 PM] 
In `RNA160603DE_2pos_S3_L002_R1_001`, “2pos” appears to be the sample name. What are “L002”, “R1” and “001”. This nomenclature is different than the chipseq runs.

janice [3:47 PM] 
Lane2, read1, they all usually have 001

[3:47]  
if you have paired end you would have a file R2_001 as well

[3:48]  
If your sample was run over multiple lanes you would have L001, L002 etc

ariel.balter [3:48 PM] 
Then do I need to join them?

[3:48]  
Oh, and what is “S3"

janice [3:49 PM] 
dunno. I think that’s part of your sample name

[3:49]  
join which the L001, L002 or the R1, R2?

ariel.balter [3:49 PM] 
The lanes.

janice [3:50 PM] 
I don’t think so. I have in the past but @creason had multiple lanes and I think you need to check for lane batch effects . . .

ariel.balter [3:50 PM] 
I haven’t dealt with paired end data yet, but I’m guessing you align them together to improve alignment, right?

[3:50]  
Oh, that makes sense.

[3:51]  
The chipseq fastq’s are labeled by treatment. This is a little more technical.

janice [3:51 PM] 
I think that’s what alli did, might want to verify. STAR deals with paired end data differently you would give it both ends but would not merge the fastqs

ariel.balter [3:52 PM] 
Right. Same with bwa.

creason [4:03 PM] 
Sorry for the delayed response. I didn't join anything run over multiple lanes (as mine were separate samples). I did have samples that had multiple files associated with each sample, and those I concatenated. For example, one sample might look like this:
```
RNA111213HM_BIO_1_GATCAG_L001_R1_001.fastq.gz
RNA111213HM_BIO_1_GATCAG_L001_R1_002.fastq.gz
RNA111213HM_BIO_1_GATCAG_L001_R1_003.fastq.gz
```
And I concatenated those files in `RNA111213HM_BIO_1_GATCAG_L001_R1.fastq.gz`

ariel.balter [4:04 PM] 
Ok, so those are from same lane and run and all, but just split into multiple fastq’s?

creason [4:04 PM] 
Yes

ariel.balter [4:04 PM] 
Ok good. Thanks!

creason [4:06 PM] 
Same sample, same lane. The tool that converts the images into fastq files often splits them into multiple files once they reach a certain size

ariel.balter [4:06 PM] 
Ok.

creason [4:07 PM] 
And as for paired end data, usually that doesn't need to be merged as most aligners have flags to handle them as separate files

ariel.balter [4:08 PM] 
I must be wrong. I thought that bwa used them together. But I’ve never done it, so probably mistaken.

[4:09]  
Off to home...

creason [4:10 PM] 
I know at least for `bwa mem`, the pairs can stay as separate files

[4:11]  
Should just be `bwa mem [options] index read1.fq read2.fq`