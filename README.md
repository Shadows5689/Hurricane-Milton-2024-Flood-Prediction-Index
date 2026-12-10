# Hurricane-Milton-2024-Flood-Prediction-Index
This repository has the dataset used to calculate and disseminate data from Hurricane Milton in Oct. 2024 from 06OCT24 to 12OCT24. There were significant impacts to surrounding coastal environments and homes as well as a profuse amt. of rainfall and storm surge across central Florida. Elevation data is included to help ref. heights across Florida.

1. Start by selecting the initialization time you want to pull down from Herbie (inside Wx parameters, so not any GFS wave parameters), this will be annotated in the "RUN=".
         --Select a time in UTC (Zulu) for desired event time
               --Example: If you wanted to look at Hurricane Helene which was active between September 23rd, 2024 at 00Z or 00:00 UTC
                  and September 29th, 2024 at 00Z or 00:00 UTC with PEAK Intensity along the coastline occuring on
                  September 27th, 2024 between 00Z and 06Z or 00:00 UTC and 06:00 UTC.
            Then you would select the initialization time as September 23rd, 2024 on or slightly after 00Z.
2.  Now select the same intialization time for GFS Wave Watch III (titled gfs_wave) as in Step 1 to ensure they match exactly. ** Reminder ** gfs_wave has synoptic hours for GFS Wave Watch III products (I.e. 06, 12, 18, 00) 
3. The script will run and pull in variables used in the Flood Prediction Index (FPI) those included but may not have been used in the calculation of the FPI: APCP, PRATE, HTSGW, PERPW, DIRPW, SWELL, SWPER, SWDIR, PRMSL, ABSV, and CRAIN for defintion of each of these variables please refer to the table in MS1_cleaned.
4. For 'fxx=' in GFS Wx use the intial forecast hour (fxx=0) for 'fxx=' in GFS Wave use the priority hours for global model synoptics which is either 00Z or 12Z, here we used 12Z because using 00Z didn't show a correct change in tme step (use fxx=12) if starting from a different time period for GFS Wx this may need to be adjusted to (fxx=0)
5. Next inspect the dimensions (dims) for all the grib files it downloads, If the dims don't match go look at the model resolution under 'PRODUCT=' at the top this shouldn't have been modified but it needs to be "pgrb2.0p25"  for both GFS Wx and GFS Wave.
6. Once dims match, 
