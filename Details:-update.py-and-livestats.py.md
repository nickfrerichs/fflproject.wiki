## update.py

##### update.py can be run manually or scheduled and does the following:
* Update NFL players `--players`
* Update the NFL schedule `--schedule`
* Calculate/update fantasy league standings `--standings`
* Calculate/update player stats summaries`--stats_summary`

#### examples
View help for a list of available arguments
```
python update.py -h
```

##### NFL data
Add new players to FFLProject database:
```
python update.py --players
```
Assign photos to players
```
python update.py --players --photos
```
Update NFL schedule for a specific week, or use "all" for the entire year.
```
python update.py --schedule --year 2016 --week all --weektype reg
```

##### Fantasy League Management
It doesn't hurt anything to re-run any commands for a given week.  In call cases, data is cleared out and re-calculated.
 
After a week is complete, update league standings
```
python update.py --year 2015 --week 1 --weektype reg --standings
```

Calculate player summary stats (needed to calculate player stats faster).
```
python update.py --year 2015 --week 1 --weektype reg --summmary
```

## livestats.py

##### livestats.py runs while games are in progress to calculate fantasy stats, though you can calculate stats for past games too

Update livestats for the current week:
```
python livestats.py
```
Update livestats for a specific week in the past.  Since they are not live, use `--all` and `--recalc_all`
```
python livestats.py --year 2015 --week 1 --weektype reg --all --recalc_all
```