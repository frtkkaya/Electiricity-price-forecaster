# Electiricity-price-forecaster

Everything from our side is on GitHub in the branch map-3.0: first-person arms (2.2), sounds (2.3) and the grey-box map (3.0).
Please commit and push your changes, but don't merge map-3.0 yet. We probably both changed the gun code, and git can't combine BP_CinderCharacter and IMC_Cinder.
We'll put your changes into map-3.0 first and test everything. After that, you only have to merge map-3.0 into main.
Then close Unreal and build the project again before you open it. The first start takes longer.


Our changes are on GitHub in the branch aiming: aiming, ammunition, gun parts, the workbench, and wear and jams (steps 1.7 to 1.11). All automatic tests pass, but nobody has played it yet.

When you put it into map-3.0, 20 files will conflict, most of them gun code. Let Claude read the last commit message of aiming first. It has notes for the difficult places.

- Keep BP_CinderCharacter and IMC_Cinder from aiming, not from map-3.0. The notes say how to add looking at the gun again.
- Y is now the flashlight, and N is for looking at the gun (F on your side until now).
