Instead of using broken Creole [TOC macro](https://confluence.atlassian.com/display/BITBUCKET/Add+a+table+of+contents+to+a+wiki),
we are generating the TOC with following command:

```
$ git ls-files '*.md' | sed 's/\(.*\)\.md$/- [\1](\1)/' > TOC.md
```

Please run it each time when the page set changes.
