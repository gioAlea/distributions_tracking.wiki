Usage of the mask file:

1) copy the jobref503_withbb_coll.mask file contained in the sixjobs/mask folder of SixDesk workspace


2) substitute the %NPART and %SEED variables in the mask files for example NPART = 1e11; SEED = 10

b)      in general it is not good to cycle the machine from an IP where the nominal closed orbit is not zero (I mean from the crossing angle as in IP5) because sometimes MADX does not manage to find the closed orbit in the presence of multipole errors, idem for sixtrack. I would therefore strongly advocate that you do not cycle from IP5 (normally everything is settled in MAD and sixtrack for IP3)

c)       T(ON_A2s =  1 ; ON_A2r =  1 ; ON_B2s =  1 ; ON_B2r =  1; …. should be zero). Secondly the beam-beam effect itself induces beta-beating, afortiori with 1E12 particle/bunch. Just switch it off (on_BBcharge=0 just before the last twiss).

Your problem comes from the fact that on_B2s (quadrupole error) is redefined to 1 later in the mask file (make a search you will find two other locations)

 

To summarise

a)      switching off the crossing angle (on_x’s=on_sep’s=0)

b)      switching off the bb (on_bb_charge=0)

c)       switching off the normal and skew quadrupole errors (on_a2s/r=on_b2s/r=0 EVERYWHERE)

 

Your optics is perfectly matched in the end

 

If you apply only c), then you will get a very slight mismatch only. If you apply only b), this is bad because beam-beam effects w/o crossing angle is huge. So for your exercise I would only apply c).

 

Something that I noticed however is that you have switched off the on_sep’s BEFORE calling the macro CALCULATE_XSCHEME (make a diff between your mask file and the original mask file). As a result, although you want an halo collision at 5 sigma in IP2, the on_sep2 remain equal to zero and you get head-on collision in Alice as well. Please keep the on_sep equal to 1, then the macro CALCULATE_XSCHEME will recalculate the on_sep according to the number of sigma you want for the collsion, i.e. head-on in IP1,5,8 (halo1/5/8=0) and 5 sigma in IP2. Then for the check of above (point a above) simply comment the few following lines which comes afterwards in the mask file.

 

!on_x1=on0_x1; on_sep1=on0_sep1;

on_x2=on0_x2; on_sep2=on0_sep2; on_alice=on0_alice;

on_x5=on0_x5; on_sep5=on0_sep5;

on_x8=on0_x8; on_sep8=on0_sep8; on_lhcb =on0_lhcb;
