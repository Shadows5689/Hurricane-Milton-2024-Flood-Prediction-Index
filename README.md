# Hurricane-Milton-2024-Flood-Prediction-Index
This repository has the dataset used to calculate and disseminate data from Hurricane Milton in Oct. 2024 from 06OCT24 to 12OCT24. There were significant impacts to surrounding coastal environments and homes as well as a profuse amt. of rainfall and storm surge across central Florida. Elevation data is included to help ref. heights across Florida.

1. Start by selecting the initialization time you want to pull down from Herbie, this will be annotated in the "RUN=".
         --Select a time in UTC (Zulu) for desired event time
               --Example: If you wanted to look at Hurricane Helene which was active between September 23rd, 2024 at 00Z or 00:00 UTC
                  and September 29th, 2024 at 00Z or 00:00 UTC with PEAK Intensity along the coastline occuring on
                  September 27th, 2024 between 00Z and 06Z or 00:00 UTC and 06:00 UTC.
                           ^ Then you would select the initialization time as September 23rd, 2024 on or slightly after 00Z.
3. Select the resolution if you wish to change it from 0.25 under the PRODUCT= "...". If not leave as is. This can be 
4. Select the appropriate timeline for your event in the RUN= "..." line of code
      EX: Hurricane Katrina (2005, Aug 23-31) 
RUN = "2005-08-12 12:00"       # Initialization time in UTC
   *** Reminder ***
   Try not to select too far back in time if possible for RUN. The further you go the higher the likelyhood of missing variables / data in the dataset (ds). You can select whatever timeline you want but keep in mind it may be missing data so thoroughly inspect the ds.
5. The "fxx" line in the H = Herbie(RUN...fxx=0) is the forecast time step so 0 is the first time step I.e. the beginning of the RUN you selected 12:00UTC / 12Z in this case but if you selected say fxx=1 it would be the next timestep for the model run (most likely 6 hrs but could be 12 hrs or 24hrs later just depends on the product and model selected).
6. 
