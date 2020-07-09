<h2 align="center"> Welcome to Atarashi’s documentation! </h2>
<h2 align="center"> Atarashi ~ 新しい （あたらしい）</h2>

<p align="center"><i>Atarashi scans for license statements in open-source software.</i></p>
<p align="center">✨ 🍰 ✨</p>


Atarashi is an exploratory project aimed at researching and Implementing the best license scanning agent that can later be integrated with FOSSology.

> [Explore FOSSology](https://github.com/fossology/fossology)

## GOAL :dart: 

The main goal is to detect one or more license/s in a `text-file/source-file`.  For this, we consider a collection of all the available license text files. The idea of detection is to actually determine the particular licensing of a file(which license it belongs to) rather than computing the number of licenses used.

Therefore, we have a text file `f` and a set of licenses `L`, containing license texts `l_i`. (Obviously markdown cannot do subscript/index notation at normal letters.

In order to determine license relevant texts and also particular licenses, there will be:
- A collection of all words W found in A l_i e L (allquantor ... element of)
- A collection of all words V used on normal English language, taken from some data material from the Internet


## OPEN SOURCE LICENSE :page_facing_up: 

Open source is the free distribution of source code available for redistribution and modification as per the restrictions provided by the source code’s original author. Unlike other software and programs, FOSS has different definitions. The source code is freely available on the open-source platforms and makes it prone to the ill use of a person’s original work.

Read more about open source: https://opensource.org/ 

Here the OSS license comes into play. It restricts the usage, distribution, and modification of the author’s work according to his will. There are licenses that are specially designed to deal with these kinds of works known as Open Source Licenses.

Atarashi follows a non-rule based approach and works standalone as a command-line license scanner and can be integrated with the FOSSology’s original software.

> Atarashi advantage is an improved precision which provides an easier way to add new license text and reference. Currently, it implements multiple text statistics and information retrieval algorithms.


**New to FOSSology and open source licensing?**

We’ve compiled a list of helpful resources to get you started.

Please visit https://github.com/fossology/fossology/wiki/New-at-FOSSology%2C-You-Could-... 

***

**Want to Know more about our Agents**
* Have a look at [Our Agents: Briefly Explained](https://github.com/fossology/atarashi/wiki/Our-Agents:-Briefly-Explained)

***

## USER DOCUMENTATION :technologist: 

* [Contacts, Informations and Discussion Forums](https://github.com/fossology/atarashi/wiki/Contact-and-Info)
* [Atarashi Installation Guide](https://github.com/fossology/atarashi/wiki/Atarashi-Installation-Guide)
    * [Install Using pip](https://github.com/fossology/atarashi/wiki/Atarashi-Installation-Guide#1-install-atarashi-using-pip)
    * [Install Using Source](https://github.com/fossology/atarashi/wiki/Atarashi-Installation-Guide#2-install-atarashi-using-source)
* [Usage Guide](https://github.com/fossology/atarashi/wiki/Usage-Guide)
    * [Example Usage](https://github.com/fossology/atarashi/wiki/Usage-Guide#example-usage)
    * [Running Docker Image](https://github.com/fossology/atarashi/wiki/Usage-Guide#running-docker-image)
    * [Test](https://github.com/fossology/atarashi/wiki/Usage-Guide#test)

## DEVELOPER DOCUMENTATION :technologist: 
 
* [Generate Documentation](https://github.com/fossology/atarashi/wiki/Generate-Documentation)
* [Contribute to Atarashi](https://github.com/fossology/atarashi/wiki/Contribute-to-Atarashi)
    * [Contributing Guidelines](https://github.com/fossology/atarashi/blob/master/CONTRIBUTING.md)
    * [Python Virtual Environment](https://github.com/fossology/atarashi/wiki/Contribute-to-Atarashi#1-setting-up-a-python-virtual-environment)
* [Reporting Bugs](https://github.com/fossology/atarashi/blob/master/CONTRIBUTING.md#reporting-bugs)
* [Coding Style](https://www.python.org/dev/peps/pep-0008/)
* [Git Commit Conventions we follow](https://github.com/fossology/atarashi/blob/master/CONTRIBUTING.md#git-commit-conventions)
* [Evaluate Agent](https://github.com/fossology/atarashi/wiki/Evaluate-Agent)


## META INFORMATION :information_source: 

* [About](https://fossology.github.io/atarashi/)
* [Release Notes](https://github.com/fossology/atarashi/releases)
* [License](https://github.com/fossology/atarashi/blob/master/LICENSE)

> Atarashi is licensed under the GNU General Public License v2.0
 

## ACKNOWLEDGEMENT :memo: 

The references and documentation style is taken directly from [FOSSology’s wiki](https://github.com/fossology/fossology/wiki)

I thank all the developers, contributors and maintainers of FOSSology as well as Atarashi for their valuable contribution to the project. 
