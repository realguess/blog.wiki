- [Input](#input)
- [Output](#output)
- [Pipeline](#pipeline)
- [Description](#description)


# Input

Given a list of popular [GitHub] repositories:

```
$ cat repositories.txt
d3/d3
facebook/react
facebook/react-native
h5bp/html5-boilerplate
daneden/animate.css
electron/electron
docker/docker
hakimel/reveal.js
atom/atom
impress/impress.js
```


# Output

Return the latest release version of each project, and format them in a [Markdown] list:

```
$ cat repositories.txt | http https://dasm.io/mercury/github-version-markdown-list
HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 308
Content-Type: text/plain; charset=utf-8

- **d3/d3**: 4.2.1
- **facebook/react**: 15.3.0
- **facebook/react-native**: 0.31.0-rc.1
- **h5bp/html5-boilerplate**: 5.3.0
- **daneden/animate.css**: 3.5.2
- **electron/electron**: 1.3.2
- **docker/docker**: 1.12.0
- **hakimel/reveal.js**: 3.3.0
- **atom/atom**: 1.9.2
- **impress/impress.js**: 0.6.0
```

Command `http` is from [HTTPie].


# Pipeline

The assembled pipeline, [`mercury/github-version-markdown-list`], contains the following components or pipelines:

```json
{
  "name": "mercury/github-version-markdown-list",
  "pipelines": [
    "mercury/github-repository-to-latest-release-url",
    "mercury/github-latest-release-url-to-repository-version-markdown-list"
  ]
}
```

Here is the usage for a single and multiple repositories.

For a single repository:

```
$ echo -n d3/d3 | http https://dasm.io/mercury/github-version-markdown-list
```

For multiple repositories:

```
$ cat repositories.txt | http https://dasm.io/mercury/github-version-markdown-list
```


# Description

The assembled pipeline has two smaller pipelines. Pipeline [`mercury/github-repository-to-latest-release-url`] contains the following:

```json
{
  "name": "mercury/github-repository-to-latest-release-url",
  "pipelines": [
    "sed  's|\\(.*\\)|https://github.com/\\1/releases/latest|'",
    "xargs -d '\\n' -n 1 curl -sI",
    "grep ^Location",
    "cut  -d \\  -f 2"
  ]
}
```

This is a *data integration* pipeline, which will retrieve the latest release URL from a given repository. For example, from:

```
d3/d3
```

to:

```
https://github.com/d3/d3/releases/tag/v4.1.1
```

Pipeline [`mercury/github-latest-release-url-to-repository-version-markdown-list`] contains the following:

```json
{
  "name": "mercury/github-latest-release-url-to-repository-version-markdown-list",
  "pipelines": [
    "sed 's|^.*com/|- **|'",
    "sed 's|/releases/tag/v\\?|**: |'"
  ]
}
```

This pipeline is *data transformation* and *data cleansing* pipeline. The data cleansing part is to normalize the version by dropping the prefix `v` if there's one. Given a latest release URL, the pipeline will return the repository name and its version in a Markdown list format.

For example, from:

```
https://github.com/d3/d3/releases/tag/v4.1.1
```

to

```
- **d3/d3**: 4.1.1
```

It's possible to merge the contents of both pipelines, but for purpose of demonstration of assembly feature and the categorization of data processing steps, we will keep them as two separated pipelines.

If you prefer CSV format, replace the Markdown pipeline with `mercury/github-latest-release-url-to-repository-version-csv`:

```json
{
  "name": "mercury/github-latest-release-url-to-repository-version-csv",
  "body": [
    "bin/sed 's|^.*com/|- **|'",
    "bin/sed 's|/releases/tag/v\\?|,|'"
  ]
}
```

You can attach additional converter/formatter to turn CSV data to TSV, JSON or even HTML.

Therefore, after running input data through the pipeline, the top 10 of the most starred repositories that has tagged latest release in GitHub and their versions as July 28, 2016:

- **d3/d3**: 4.2.1
- **facebook/react**: 15.3.0
- **facebook/react-native**: 0.31.0-rc.1
- **h5bp/html5-boilerplate**: 5.3.0
- **daneden/animate.css**: 3.5.2
- **electron/electron**: 1.3.2
- **docker/docker**: 1.12.0
- **hakimel/reveal.js**: 3.3.0
- **atom/atom**: 1.9.2
- **impress/impress.js**: 0.6.0


[GitHub]: https://github.com/
[Markdown]: http://daringfireball.net/projects/markdown/
[HTTPie]: https://httpie.org/
[`mercury/github-version-markdown-list`]: https://dasm.io/mercury/github-version-markdown-list
[`mercury/github-repository-to-latest-release-url`]: https://dasm.io/mercury/github-repository-to-latest-release-url
[`mercury/github-latest-release-url-to-repository-version-markdown-list`]: https://dasm.io/mercury/github-latest-release-url-to-repository-version-markdown-list