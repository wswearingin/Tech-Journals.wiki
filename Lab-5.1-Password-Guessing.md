### Description
In this lab we explored basic password guessing techniques, covering word list generation, magling, and bruteforce guessing using hydra.

### Tools Used
* [dirb](https://www.kali.org/tools/dirb/) - A tool that scans web servers for directories using a provided dictionary containing directory names.   
     ```bash
     dirb HTTP://10.0.5.21/ /usr/share/wordlists/dirb/big.txt -r
     ```
     Crawls HTTP://10.0.5.21/ for the presence of any directories found in the provided word list. "-r" makes it non-recursive.
    
* [cewl](https://www.kali.org/tools/cewl/) - Crawls supplied websites to generate a wordlist.  
     ```bash
     cewl -d 1 -m 4  http://10.0.5.21/bios/frodo/ | grep '[A-Z]' > frodo.txt
     ```
     Output all words with a minimum length of 4 from the page HTTP://10.0.5.21/bios/frodo/. It will then grep for words
     containing a capital letter (aiming for proper nouns in our output) and output the result to frodo.txt.

* [rsmangler](https://www.kali.org/tools/rsmangler/) - Mangles a provided word list. Has switches to fine-tune options such as special characters and password length.  
     ```bash
     rsmangler --file pippin.short.txt --output pippin.mangled.txt -r -t -i -e -s -a -m 9 -x 12 
     ```
     Mangle the input "pippin.short.txt". Output values should have a minimum (-m) of 9 and a max (-x) of 12. Remaining flags disable various methods, such as leetspeak (-t) and adding "ed" (-e).
* [hydra](https://www.kali.org/tools/hydra/) - Brute force authentication tool. Supports multiple protocols and is extensible.
     ```bash
     hydra -l bilbo -P bilbo.mangled.txt 10.0.5.21 http-get /admin/
     ```
     Try all passwords in "bilbo.mangled.txt" against the "10.0.5.21/admin" page using the "bilbo" username. http-get is the module being used, the ssh module was also used in this lab.
