**The following information is probably only useful for me as I am the only person who can publish the library to this project's Github Pages.**

The [build file](https://github.com/eugenkiss/kotlinfx/blob/master/build.gradle) contains a section on publishing. The way publishing is done is inspired by the following two blog posts:

* http://blog.kaltepoth.de/posts/2010/09/06/github-maven-repositories.html
* http://downright-amazed.blogspot.de/2011/09/hosting-maven-repository-on-github-for.html

The short story is that the gh-pages branch is used as a Maven repository. It is assumed that KotlinFX's gh-pages branch is cloned into a folder `KotlinFX-pages` that is a sibling of the main project folder `KotlinFX`. Executing the gradle task `publishgh` leads to the following succession of events:

* KotlinFX is exported as a Maven library into that Maven respository.
* A bash script is executed that creates HTML index files to enable viewing the repository in a browser.
* The changes are added to git, the previous commit is overwritten and the changes to `KotlinFX-pages` are force pushed to github.

Why overwriting the previous commit? Having a history of the maven repository is simply not useful and this way the repository size won't be bloated with superfluous binary files.

If a snapshot is deployed the previous snapshot in the local the Maven repository should be deleted beforehand so as to not bloat the repository.