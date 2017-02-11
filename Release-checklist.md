## Requirements
 - github.com/mitchellh/gox
 - github.com/tcnksm/ghr

## Steps
1. Bump version in wuzz.go (see http://semver.org/)
2. Create tag (`git tag -a v0.1.0 -m 'version 0.1.0'`)
3. Push changes (`git push v0.1.0`)
4. Check if travis passed (https://travis-ci.org/asciimoo/wuzz)
5. Create binaries (`gox -output 'dist/{{.Dir}}_{{.OS}}_{{.Arch}}'`)
6. Publish binaries (`ghr -u your_github_account v0.1.0 dist/`)