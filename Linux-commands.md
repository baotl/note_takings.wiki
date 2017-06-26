# @aptitude
1. Searching for a package in repository with 'python2.7' in the name of package and '2.7' in its description.
```Shell
$ aptitude search '~npython2.7 ~d2.7'
p   idle-python2.7                   - IDE for Python (v2.7) using Tkinter       
i   libpython2.7                     - Shared Python runtime library (version 2.7
p   libpython2.7:i386                - Shared Python runtime library (version 2.7
p   libpython2.7-dbg                 - Debug Build of the Python Interpreter (ver
p   libpython2.7-dbg:i386            - Debug Build of the Python Interpreter (ver
i A libpython2.7-dev                 - Header files and a static library for Pyth
p   libpython2.7-dev:i386            - Header files and a static library for Pyth
i   libpython2.7-minimal             - Minimal subset of the Python language (ver
p   libpython2.7-minimal:i386        - Minimal subset of the Python language (ver
i   libpython2.7-stdlib              - Interactive high-level object-oriented lan
p   libpython2.7-stdlib:i386         - Interactive high-level object-oriented lan
p   libpython2.7-testsuite           - Testsuite for the Python standard library 
i   python2.7                        - Interactive high-level object-oriented lan
p   python2.7:i386                   - Interactive high-level object-oriented lan
p   python2.7-dbg                    - Debug Build of the Python Interpreter (ver
p   python2.7-dbg:i386               - Debug Build of the Python Interpreter (ver
i A python2.7-dev                    - Header files and a static library for Pyth
p   python2.7-dev:i386               - Header files and a static library for Pyth
p   python2.7-doc                    - Documentation for the high-level object-or
p   python2.7-examples               - Examples for the Python language (v2.7)   
i   python2.7-minimal                - Minimal subset of the Python language (ver
p   python2.7-minimal:i386           - Minimal subset of the Python language (ver
```
Here '~n' indicates name and '~d' indicates description. Other form of same command is:
```Shell
$ aptitude search '?name(python2.7) ?description(2.7)'

    ~i or ?installed(): Searching for a package in the list of installed packages only.
    ~U or ~Upgradable: Lists all the packages which are upgradable with their latest available versions.
    ~E or ?Essential(): Those packages either installed or available, which are essential.
```

```Shell
$ aptitude versions '?Upgradable' | head -n 12
Package apache2:
ph  2.4.7-1ubuntu4                                trusty                    500 
ph  2.4.7-1ubuntu4.5                              trusty-security           500 
ih  2.4.7-1ubuntu4.8                                                        100 
ph  2.4.7-1ubuntu4.9                              trusty-updates            500 
Package apache2-bin:
p A 2.4.7-1ubuntu4                                trusty                    500 
p A 2.4.7-1ubuntu4.5                              trusty-security           500 
i A 2.4.7-1ubuntu4.8                                                        100 
p A 2.4.7-1ubuntu4.9                              trusty-updates            500 
```

Like a short list shown here of 3 packages with installed version (indicated with 'i') and their upgradable version present (indicated with 'p').
2. Finding all packages that provide a particular service

To find all packages those provide smtp service:

    $ aptitude search '?provides(smtp)'
    p   libghc-smtpclient-dev            - Simple Haskell SMTP client library        
    p   libghc-smtpclient-dev:i386       - Simple Haskell SMTP client library        
    p   libghc-smtpclient-prof           - Simple Haskell SMTP client library; profil
    p   libghc-smtpclient-prof:i386      - Simple Haskell SMTP client library; profil
    p   syslog-ng-mod-smtp               - Enhanced system logging daemon (SMTP plugi
    p   syslog-ng-mod-smtp:i386          - Enhanced system logging daemon (SMTP plugi

3. Finding all packages that suggest a certain package

Like here, we list all packages that suggest ‘gcc’ package.

    `$ aptitude search '~DSuggests:gcc' | head -n10`
    `p   bochs                           - IA-32 PC emulator                         `
    `p   bochs:i386                      - IA-32 PC emulator                         `
    `p   cpp-4.4                         - GNU C preprocessor                        `
    `p   cpp-4.4:i386                    - GNU C preprocessor                        `
    `p   cpp-4.6                         - GNU C preprocessor                        `
    `p   cpp-4.6:i386                    - GNU C preprocessor                        `
    `p   cpp-4.7                         - GNU C preprocessor                        `
    `p   cpp-4.7:i386                    - GNU C preprocessor                        `
    `p   cpp-4.7-arm-linux-gnueabi       - GNU C preprocessor                        `
    `p   cpp-4.7-arm-linux-gnueabi:i386  - GNU C preprocessor` 

4. To investigate further as to why certain action is getting blocked or why or why-not a certain action should be taken, Aptitude offers 'why' and ‘why-not’ commands.

Like: Aptitude can find you the reason to install a certain package by looking in the list of installed packages and checking if any of their suggested packages has a dependencies or any of their dependencies suggests that package or so on.
```Shell
$ aptitude why yaws-wiki
i   doc-base  Suggests   dhelp | dwww | doc-central | yelp | khelpcenter4
p   dwww      Depends    apache2 | httpd-cgi
p   yaws      Provides   httpd-cgi
p   yaws      Suggests   yaws-wiki
```
Like here it searched for the reason to install a package named 'yaws-wiki' to be that it is suggested by a dependency (yaws) which provides a virtual package (httpd-cgi) on which package (dwww) has dependency and package (dwww) is suggested by one of the installed packages named 'doc-base'