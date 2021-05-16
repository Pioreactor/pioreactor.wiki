#### Checklist before a new release:
- [ ] Has the `version.py` been bumped?
- [ ] has the `CHANGELOG` been updated? 
- [ ] Have you tested the new version on local machines and with beta users?
- [ ] Is there any chance that a users deployment will break? Eg: enter into a state where `pio` cannot be run?


1. Once `master` is in a state that's ready to be distributed, [create a new release](https://github.com/Pioreactor/pioreactor/releases/new).
2. In both the `tag` and `name` to the contents of `version.py`. (Cameron: don't prepend a `v`)
3. Copy-paste the latest entry from the `CHANGELOG`. 
4. `Publish Release`