[[T(VersionSix)]]

Custom times can be specified separately for processing and network activity. If you set the start time after the end time, then BOINC will be active during the night. All times use the 24 hour clock in the form *HH:MM*.
	
	#!comment
	What about the odd behaviour where suspending processing also suspends network activity?
	

# Time Restrictions #restrict
* Always
* Never
* Between HH:MM and HH:MM

# Weekly Schedule #schedule
You can override any days of the week. If you don't specify a day, that day will use the default times. Permitted values are "Always", "Never", or "HH:MM - HH:MM". [[T(VersionNew|5.10)]]
