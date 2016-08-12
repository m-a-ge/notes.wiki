
# Distributions

* http://distrowatch.com/
* https://technet.microsoft.com/
* https://www.dreamspark.com/


# Targets

* https://sourceforge.net/projects/metasploitable/


# Passive Reconnaissance

Web site | Purpose | Automatable?
-------- | ------- | ------------
http://archive.org/web/ | See history of changes for your target | Yes, low priority
https://www.linkedin.com/ | Gather info about company`s employees and technologies | Yes, high priority

## Gathering additional information about the target
It's worth checking the following things:
* `robots.txt` for `Disallow` content to see what parts of a website company administrators are trying to hide

# Google Hacking
GHDB:
* https://www.exploit-db.com/google-hacking-database/

Operator | Purpose
--------- | -------
`site:exmaple.com` | finds information using only target domain
`intitle:keyword` | finds keyword in `<title></title>` tag of the any indexed document
`inurl:keyword` | finds keyword within the url of the any indexed document
`intext:keyword` | finds specified keyword in text of the document
`ext:pdf` | returns only documents with specified extension
`-keyword` | exclude search specified search term from results
`"your keywords"` | search for specific set of keywords

# Tools

* Kali Linux
* https://sourceforge.net/projects/metasploitable/ (L: msfadmin and P: msfadmin)
* Microsoft Windows VMs - https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/