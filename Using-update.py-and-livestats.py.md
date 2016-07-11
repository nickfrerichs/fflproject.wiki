#### update.py

update.py is used to update data:
*update NFL players
*the NFL schedule
*fantasy league standings
*summarize player stats

View help for a list of available arguments
```
python update.py -h
```

Update players using:
```
python update.py --players
```
Assign photos to players
```
python update.py --players --photos
```
Update nfl schedule for a specific week, or use "all" for the entire year.
```
python update.py --schedule --year 2016 --week all --weektype reg
```

After a week is complete:

Update league standings

```
python update.py --year 2015 --week 1 --weektype reg --standings
```

Calculate player summary stats (needed to calculate player stats faster).
```
python update.py --year 2015 --week 1 --weektype reg --summmary
```

#### livestats.py

Update livestats for the current week:
```
python livestats.py
```
Update livestats for a specific week in the past.  Since they are not live, use `--all` and `--recalc_all`
```
python livestats.py --year 2015 --week 1 --weektype reg --all --recalc_all
```