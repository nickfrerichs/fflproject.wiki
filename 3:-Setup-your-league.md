### Prepare the first league.

##### On a new install, you'll be prompted to set up a super admin account.  It can also be used as a league admin/owner, but doesn't have to be.  However, an email address can only be assigned to a single account so you may want to use an email other than your primary account if you will be keeping a separate super admin account.

1. Login as the super admin, create a League.

2. Click "Manage League" to get the invite URL, this can be followed by the super admin, emailed to another user, or log out and setup a new non-super admin account.

3. Once at least one owner has joined via the invite URL, the super admin can go back to manage leagues and assign league admins.

4. Finally, the league admin should now:
    * set max active teams
    * set max players on roster
    * define positions
    * define scoring

    PLAYERS WON'T SHOW UP IN SEARCH RESULTS UNTIL YOUR LEAGUE HAS POSITIONS DEFINED

5. Disable Offseason (Admin > League > League Settings)
    * (Offseason is meant as a way for a league admin to put the league into maintenance mode, using it is optional) 

### Draft
##### Live draft
* Admin > Season > Draft > Create new draft order
* Admin > Season > Draft > Draft Settings
    * Set a Draft date/time in the future.
* League owners should set their watch list ahead of the draft time.
* At draft time: User > Season > Draft > Live draft
    * League admin should click "start draft", if auto-start is enabled it should start as long as one owner is present.

##### Manual / offline / old fashioned draft. 
This is not built into the site, however league admins can manage team rosters as a manual way to conduct a draft. 

### Create a League Schedule
* Admin > League > Schedule Templates > Manage Game Types
    * Game types are used to track statistics. For example, my league uses Reg, Post, Sacko (title), Champ (title).
    * Each game in the schedule should have a corresponding game type.
    * Set a default game type, this will be used if you use a Schedule Template 
* Admin > League > Schedule Templates
    * Define a new template to match the number of teams in your league.
    * BUG/OVERSIGHT: Currently all leagues share management of schedule templates, if you have multiple leagues with multiple league owners, this may or may not cause problems.
* Admin > Season > Schedule
    * (Manage Schedule) Here you can add games to specific weeks, then assign teams to match up against each other.
    * (Create schedule from template) Use an existing template to assign teams a number and generate the whole thing.

#### Owners should now be able to set lineups.  Live scoring should work as well.

### Other things you might want to do
* Admin > Waiver Wire / Trades > (make settings / deadline changes here)
* Admin > League > Divisions - These are optional, really only affect the grouping of teams on the standings page.
* Admin > Content > * - Edit various pages for your league (news, playoffs, rules)