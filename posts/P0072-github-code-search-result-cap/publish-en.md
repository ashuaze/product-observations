### 1/4

1/4 You're replacing an old API. GitHub Code Search gives you five pages of hits. Can you use them as the migration checklist? GitHub caps web code search at 100 results per query and documents gaps in what it indexes.
https://docs.github.com/en/search-github/github-code-search/about-github-code-search

### 2/4

2/4 Use web search to find examples and get oriented. For a checklist of literal matches, pin a commit and run git grep over its tracked files. Record the commit, pattern, and paths so someone else can reproduce the list.

### 3/4

3/4 A literal scan can still miss a runtime call. It can also count comments and tests. Before calling the migration done, decide whether you need a list of files containing the old name or evidence that callers have moved.

### 4/4

4/4 When you cap a results list, show the cap and offer a way to narrow the query. For an inventory, show which files the scan covers and whether it finished. That gives the reader enough context to use the count.
