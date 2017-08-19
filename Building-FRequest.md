# Building FRequest

FRequest is quite easy to build if you use QtCreator. Follow the steps bellow.

## Tools & Libraries needed
* Qt 5.7.0 or above ([download here](https://www.qt.io/download-open-source/) the community edition)
* Qt Creator 4.1.0 or above (usually bundled with Qt above)
* A GIT client
* MinGW or Clang C++ compiler (usually bundled with Qt above)

## Steps for building
FRequests depends on two repositories, so you need to clone these first with GIT:

1. https://github.com/random-guy/CommonLibs - clone to a **CommonLibs** folder.

2. https://github.com/random-guy/CommonUtils - clone to a **CommonUtils** folder.

After that you need to clone the FRequest repository:

https://github.com/random-guy/FRequest - clone to a **FRequest** folder.

The final structure should be the following:

<pre>
-- Root Dir

  -- CommonLibs

  -- CommonUtils

  -- FRequest
</pre>

After that open Root Dir/FRequest/FRequest.pro with QtCreator. Just click in build and it should compile without any problem.