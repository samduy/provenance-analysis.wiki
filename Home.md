# Motivation

* The threat of unpatched software.
* The use of open-source software/library in development increases the risk of security bugs.
* The massive `WannaCry` attack in May of 2017 due to an unpatched bug in Windows OS.
* The limitation of package manager tools in keeping track of manually installed and other types of softwares (e.g. browser extensions)

=> The need of finding a new way to keep track and maintain the latest status of all the types of software in our system.

# Goal

* Project description
```
The goal of this project is to automatically identify the provenance of each program installed in a running system. For instance, executables and libraries can be part of programs downloaded from the Web, or cloned from github, or
installed from commercial software.
The student needs to identify techniques and heuristics to identify how, from which source, and which precise version of a software was installed in both Linux and Windows systems.
```

  * **Automatically**: all of the processes should be run without or with the least human interaction. 
  * **Provenance**:
    * **How?** `Downloaded` or `Cloned`
    * **From which source?**: `from Web` or `from GitHub`, or somewhere else.
    * **Which precise version?**
  * **Executables and libraries**: type of the program. Other types such as: shell, python, scripts... can also be covered.
  * **Operating system**: both `Windows` and `Linux`.
  * **Additional**: 
    * Which is the **latest version** of a software available on the Internet?
    * Is the software still `Active` (the development, maintenance still going on)? If the software is `NOT Active` (the developer hasn't updated it for a long time), there is a big possibility that it is vulnerable to some security bugs.

# The two big challenges

## Challenge-1:

_With an arbitrary file in the system, how to know exactly the version (and related info: e.g., released date,...) of the program/package it belongs to?_

## Challenge-2:
_With a program name (or its file names), how to find information about its latest version from Internet?_

# Software classification

From this project's perspective, we classify the software in a system into the following categories. With each category, we will have diffrent approaches (techniques and heuristics) in order to tackle the big challenges mentioned above.

| Category  | OS | Type of program | Open/Closed  | How	| From	| Approach [Chall1-Chall2]  |
| :--- | :---	 | :---	| :---	   | :---	  | :---	| :---	    |
| 1-1  | Linux	 | Any	| Open	   | Downloaded	  | GitHub	| [S-A]	    |
| 1-2  | Linux	 | Any	| Open	   | Downloaded	  | Others	| [S-B]	    |
| 1-3  | Linux	 | Any	| Open	   | Cloned	  | Any		| [S-C]	    |
| 1-4  | Linux	 | Any	| Closed   | Downloaded	  | Others	| [S-B]	    |
| 1-5  | Linux	 | ELF	| Open	   | Compiled	  | Local dir	| -	    |
| 2-1  | Windows | Any	| Open	   | Downloaded	  | GitHub	| -	    |
| 2-2  | Windows | Any	| Open	   | Downloaded	  | Others	| -	    |
| 2-3  | Windows | Any	| Open	   | Cloned	  | Any		| -	    |
| 2-4  | Windows | Any	| Closed   | Downloaded	  | Others	| -	    |
| 2-5  | Windows | PE 	| Open	   | Compiled	  | Local dir	| -	    |


* Notes:
  * `Others`: Any other wesbites rather than GitHub.
  * `Local dir`: could be `Downloaded` or `Cloned` from `GitHub` or any `Other` websites.
  * Example: Browser extensions can fall into category 1-4 (or 2-4).
  * `S`: Simple approach for `Challenge-1`.
  * `A, B, C`: Approaches for `Challenge-2`.

# Scope of this semester project

In the duration of this semester project (`2017-SPRING-41`), we focus on some approaches ([A], [B], [C]) to tackle the `Challenge-2` with `Open` source softwares, the operating system is `Linux`. 

A simple aproach ([S]) for `Challenge-1` is also implemented. Limitation will be disussed and some suggestions for improvement will be stated.

# Methodology

## Challenge 1:

## Challenge 2: 

# Implementation

# Experiment

# Analysis

# Achievement

# Limitations

# Future plan

# References
1. [2017 Internet Threat Security Report | Symantec](https://www.symantec.com/security-center/threat-report)
1. [2016 Internet Threat Security Report | Symantec](https://www.symantec.com/content/dam/symantec/docs/reports/istr-21-2016-en.pdf)
1. [Cyber Risk Report 2016 - Executive summary | Hewlett Packard](https://hpe-enterpriseforward.com/wp-content/uploads/2016/04/16-HPE-3100-HPECyberRiskReport_ExecutiveSummary.pdf)
2. [US-CERT, Top 30 Targeted High Risk Vulnerabilities](https://www.us-cert.gov/ncas/alerts/TA15-119A)
2. [National Vulnerability Databse](https://nvd.nist.gov)
2. https://www.whitesourcesoftware.com/whitesource-blog/open-source-security-vulnerability/
