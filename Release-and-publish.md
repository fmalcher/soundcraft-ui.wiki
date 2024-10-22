Build, test and dry-run, then check the output!

```
nx build mixer-connection
nx test mixer-connection
npm run release -- --dryRun
```

Release (auto or minor)

```
npm run release
npm run release -- --release-as minor
```

**For patch releases, manually take care of the correct headline level (`###`)** 

re-format `CHANGELOG.md` (`-` instead of `*`)

```
npx nx format
```

commit changes and create tag

```
git add -A
git commit -m "chore(release): X.Y.Z"
git tag -a vX.Y.Z -m "vX.Y.Z"
```


Push

```
git push --follow-tags origin main
```

Build for publishing and publish to NPM:

```
nx build mixer-connection
node tools/scripts/publish.mjs mixer-connection X.Y.Z latest <OTP>
```


- [Create release on GitHub](https://github.com/fmalcher/soundcraft-ui/releases/new) with existing new tag
- use `vX.Y.Z` as release title
- use section from [CHANGELOG.md](https://github.com/fmalcher/soundcraft-ui/blob/main/CHANGELOG.md) (without headline) as the description