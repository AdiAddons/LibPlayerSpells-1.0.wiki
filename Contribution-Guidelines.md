Pull requests
-------------

Pull requests are the preferred way of contributing. Github has a nice [article about this](https://help.github.com/articles/about-pull-requests). Be sure to read it. Generally, you can follow these steps :

* Create a dedicated branch based on latest master for your pull request.
* Commit on this branch, or add commits by cherry-picking them.
* Submit the pull request.
* Once your branch is merged, you can delete it.
* If master changes before your branch is merged, do not merge master into it, rebase.

Changes
-------

* Do not comment code, remove it. It is Git's job to keep track of history.
* Keep the changes per commit as minimal as possible, or make several commits.
* In class files, do not forget to increase the revision number (the number just after the patch number).

Whitespaces
-----------

* Use only tabulations (width 4) to indent. Do not insert spaces in between tabulations.
* Use spaces to align similar items on consecutive lines. 
* Align numbers to the right; spaces between initial indent and numbers are allowed in this case.
* Always remove trailing whitespaces.
* Always keep an empty line at the end of the file.

Ordering
--------

* Order the spells by number (this helps spot duplicates).
* Simple numbers go first, then nested lists.
* Keep similar lines together.

Comments
--------

* Use inline comments in class files.
* Put the spell name in the comment behind the spell id.
* Put the specialization(s) for which the spell is available after the spell name, unless the spell is shared among all specs of the given class.
* For non-baseline spells, put the source (talent, pvp, artifact) in the comment.


**Example**

```lua
lib:__RegisterSpells("HUNTER", 80000, 1, {                                    -- 1 is the revision number
	COOLDOWN = {                                                          -- ascending number order
		   781, -- Disengage                                          -- indent with tabs, align with spaces
		 19434, -- Aimed Shot (Marksmanship)                          -- numbers aligned to the right
		109304, -- Exhilaration                                       -- baseline, all specs
		120360, -- Barrage (Marksmanship talent)                      -- single-spec talent
		198670, -- Piercing Shot (Marksmanship talent)                -- simple numbers go first
		212431, -- Explosive Shot (Marksmanship talent)
		257044, -- Rapid Fire (Marksmanship)
		INTERRUPT = {                                                 -- nested lists come after
			147362, -- Counter Shot (Beast Mastery, Marksmanship) -- two specs baseline
			187707, -- Muzzle (Survival)
		},
	},
}
```
Editing the Spell Lists
=======================

Every class file calls `__RegisterSpells` which takes 7 arguments, 5 mandatory and 2 optional:
* `lib` - the LibPlayerSpells object
* `class` - the English class name (as the second return value of `UnitClass`)
* `interface` - the interface version (as the fourth return value of `GetBuildInfo`)
* `revision` - the revision number for the spell data
* `spells` - the spell list
* `providers` - the mappings between the spells and their providers
* `modified` - the mappings between the spells and the modified spells

The `interface` argument should represent the game version for which the spell data was gathered.  
The `revision` argument should be incremented every time you make your changes public.  
The `spells` argument is a table containing the spells grouped into categories (see [Grouping Spells](#grouping-spells)).  
The `providers` argument is a table which holds information about the provider spells (see [Providers](#providers)).  
The `modified` argument is a table which lists the modified spells (see [Modified Spells](#modified-spells)).

Grouping Spells
---------------
A spell can belong to one or more of the following categories (in CAPS on the image): ![categories](https://cloud.githubusercontent.com/assets/363876/18459750/78c14648-796c-11e6-91b6-ae8f4dc2e9d7.png)

The grouping can be done like
```lua
[147362] = 'COOLDOWN INTERRUPT' -- Counter Shot (Beast Mastery, Marksmanship)
```
or 
```lua
COOLDOWN = {
	INTERRUPT = {
		147362, -- Counter Shot (Beast Mastery, Marksmanship)
	},
}
```
or even
```lua
COOLDOWN = {
	[147362] = 'INTERRUPT', -- Counter Shot (Beast Mastery, Marksmanship)
}
```
or a combination of the above. The order in which the groups are listed is irrelevant.

A combination of the second and third variant is generally the best for grouping multiple spells.

Dispels and crowd control spells **must** always enlist their respective superordinate group:
```lua
[3355] = 'CROWD_CTRL INCAPACITATE' -- only specifying INCAPACITATE is not enough!
```

All spells listed under AURA or DISPEL **must** provide one targeting group:
```lua
DISPEL = {
	[  370] = 'HARMFUL MAGIC', -- Purge removes magical effects from enemies
	[51886] = 'HELPFUL CURSE COOLDOWN', -- Cleanse Spirit removes curses from allies (and has a cooldown)
}
```

Every spell under the AURA group is listed by its aura ID. All other spells are listed by their actual spell ID when placed on the action bars.