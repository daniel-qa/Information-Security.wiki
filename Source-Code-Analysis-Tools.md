https://owasp.org/www-community/Source_Code_Analysis_Tools

[Source code analysis](https://owasp.org/www-community/controls/Static_Code_Analysis) tools, also known as Static Application Security Testing **(SAST)** Tools, can help analyze source code or compiled versions of code to help find security flaws.



### [insider](https://github.com/insidersec/insider)  
* 免費版輸出資訊太少
```
# Check the correct release for your environment
$ wget https://github.com/insidersec/insider/releases/download/2.1.0/insider_2.1.0_linux_x86_64.tar.gz
$ tar -xf insider_2.1.0_linux_x86_64.tar.gz 
$ chmod +x insider
$ ./insider --tech javascript  --target <projectfolder>
```
* EX
```
./insider --tech javascript  --target sokradeo
```