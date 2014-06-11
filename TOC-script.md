Instead of using broken Creole [TOC
macro](https://confluence.atlassian.com/display/BITBUCKET/Add+a+table+of+contents+to+a+wiki),
we are generating the TOC with [TOC-script.rb](TOC-script.rb).

Please run it in the wiki directory whenever you are to commit change
whereby the page names or page title (opening first level header) are altered;
it requires ruby and pandoc.

