
### Running studies in batch and/or parallel

In summary a study can be run in the following steps:

1. Create a study by set_env and after creating the mask file in the mask directory do a run_mad6t. Repeat as often as necessary until check_mad6t is successful and the mad6t output has been verified.

1. For a large study use run_six in a batch job by for example:  ` bsub -q1nd 'cd w1/sixjobs;run_six job_tracking LSF'`

1. to submit all cases of the study job_tracking in workspace w1 using LSF. The progress of the command can be monitored by `tail -f sixdesk.log` or `bpeek "LSFJobID"`

1. Use run_status or run_status job_tracking, as frequently as convenient until all cases are complete or all batch jobs have terminated. The command correct_cases can be used if the database appears to be inconsistent (but only after all LSF jobs have terminated). It checks each case and updates the complete/incomplete status. If there are incomplete cases with LSF do a run_missing_jobs. With BOINC use a run_incomplete_cases to speed up the completion of the study or to handle the tail of incomplete cases. When all cases have been completed do a

1. run_join10 or bsub -q1nd 'cd w1/sixjobs;run_join10 job_tracking' followed by a run_post or bsub -q1nd 'cd w1/sixjobs;run_post job_tracking'

###Wiki###
[SixDesk Developers wiki](https://twiki.cern.ch/twiki/bin/view/LHCAtHome/SixDesk)