From SixTrack manual:
>
> 3.6 Initial Conditions for Tracking
>
>[...]
>
>_idfor_
>
> Usually the closed orbit is added to the initial coordinates. This can be turned off using idfor, for instance 
> when a run is to be prolonged.
> idfor = 0 : closed orbit added
> idfor = 1 : initial coordinates unchanged
> idfor = 2 : prolongation of a run, taken the initial coordinates from unit # 13
>
> [...]
>
> _**Remarks:**_
>
> For a prolongation of a run the following parameters have to be set :
>
> in this input block : idfor = 1
>
> in the Initial coordinates input block :
>
> itra = 0
>
> take the end coordinates of the previous run as the initial coordinates (including all digits) for the new run.
> A feature is installed for a prolongation of a run by using idfor = 2 and reading the initial data from unit # 13. The end coordinates are now written on unit # 12 after each run. Intermediate coordinates are also written on unit # 12 in case the turn number nwr(4) is exceeded in the run. **The user takes responsibility to transfer the required data from unit # 12 to unit # 13 if a prolongation is requested.**

So the idea would be the following:
- generate uniform distribution of 30/60 particles in a certain sigma amplitude range
- track them via SixTrack as if there was a run prolongation
- repeat

formato: `10010 format(10x,f47.33)`

meaning 47 spaces are reserved to contain the value of each dataline

23 spaces/unity+.+33 decimals