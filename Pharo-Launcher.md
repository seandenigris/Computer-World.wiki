# Installing (Mac)

- Download [the latest dmg](https://ci.inria.fr/pharo/view/Launcher/job/Launcher-Mac/lastSuccessfulBuild/artifact/latest.dmg)
- Mount via option-click (because it's not signed)
- Copy to /Applications
- Install Smallworld: 
```smalltalk
	repoFolder := repoRoot / 'Small World' / 'repository'.
	Metacello new
		baseline: 'SmallWorld';
		repository: 'filetree://', repoFolder fullName;
		load
```