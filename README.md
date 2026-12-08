# lurking-walrus/homebrew-tap

Homebrew formulae for [JobiWobi](https://jobiwobi.com).

```sh
brew install lurking-walrus/tap/jobiwobi
jobiwobi login
```

`Formula/jobiwobi.rb` is generated for every CLI release by the JobiWobi release
workflow. The release pushes it to a `release/*` branch, and
`.github/workflows/release-pr.yml` opens a pull request that merges on its own
once CI passes. Don't edit it by hand: the next release overwrites it.

## License

The formula files in this repository are licensed under the [MIT License](LICENSE). The software they install has its own license; see each project for its terms.
