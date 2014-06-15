Instead of using the broken Creole [TOC
macro](https://confluence.atlassian.com/display/BITBUCKET/Add+a+table+of+contents+to+a+wiki),
we are generating the TOC with a pre-commit hook, as follows:

    #!/usr/bin/env ruby

    require 'json'

    tmap = IO.popen(%w[git ls-files *.md]) { |h|
      r = h.readlines.map(&:strip)
      raise "git failed" unless Process.wait2(h.pid)[1].success?
      r
    }.map { |f|
       [f,
       begin
         head = IO.popen(["pandoc", f, "-t", "json"]) { |h|
           r = JSON.load(h)[1][0]
           raise "pandoc failed on #{f}" unless Process.wait2(h.pid)[1].success?
           r
         }
         if head["t"] == "Header" and head["c"][0] == 1
           head["c"][2].map { |w| w["t"] == "Space" ? " " : w["c"] }.join
         end
       end]
    }

    open("TOC.md", "w") { |h|
      tmap.each { |f,t|
        f = f.sub(/\.md$/, "")
        h << "- [#{f}](#{f})" << (t ? ": #{t}" : "") << "\n"
      }
    }

    system *%w[git add TOC.md]

To install it, save it as *.git/hooks/pre-commit* and make it
executable. It requires ruby and pandoc.
