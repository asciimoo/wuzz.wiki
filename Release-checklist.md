## Requirements
 - github.com/mitchellh/gox
 - github.com/tcnksm/ghr

## Steps
1. Update CHANGELOG.md
2. Bump version in wuzz.go (see http://semver.org/)
3. Create tag (`git tag -a v0.1.0 -m 'version 0.1.0'`)
4. Push changes (`git push v0.1.0`)
5. Check if travis passed (https://travis-ci.org/asciimoo/wuzz)
6. Create binaries (`gox -output 'dist/{{.Dir}}_{{.OS}}_{{.Arch}}'`)
7. Publish binaries (`ghr -u your_github_account v0.1.0 dist/`)