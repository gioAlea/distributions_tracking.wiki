Put ANY command in a background by putting a '&' at the end of the command line

`os.system("./SixTrack > log.log &")`



[CERN Batch System](http://information-technology.web.cern.ch/book/cern-batch-service-user-guide/getting-started-batch-system/batch-concepts-and-cern-batch-system)

Data files written locally by the job should be copied out to CERN storage (typically EOS or Castor).

`export RFIO_USE_CASTOR_V2=YES`

`export STAGE_HOST=castoratlas`

`export STAGE_SVCCLASS=atlt3`

`export CURRENT_DIR=pwd`


[Submitting jobs: bsub](http://www.csc.fi/english/pages/murska_guide/batch_jobs/commands/bsub)
[Batch System basic commands](http://www-ucjf.troja.mff.cuni.cz/~reznicek/bphys/BatchSystemHowTo.html)

* `bsub -q1nd [-R "type==SLC3&&swp>400&&pool>1000"] PythiaB.sh 017505 100`

1nd is a name of a queue, to which the job is sent; 
PythiaB.sh 017505 100 is the name of the script with parameters to be executed; 
-R "..." parameter can be used to specify special requirements on batch machine system

* `bjobs [-l] [-w] [jobID]`
shows information about your jobs (including the jobID numbers)

* `bqueues [-l] [-w]`
this will show information about queues like number of all jobs (not only yours) submited to every queue, how many jobs are running, how many are waiting to be run etc.

* `bkill 522345`
kills your job with jobID=522345

When your jobs is finished:
* you get an e-mail on your cern mail address
 * successfuly finished job is usually marked as Done
 * while crashed job is marked as Excited


