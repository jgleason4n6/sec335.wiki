# CEWL
* Create custom wordlist based off of webpage
* If you want smaller (5ish) do this manually
* CEWL [TARGET Webpage] -w [File Location]

# RSMangler
* Mangles word list into possible passwords
* rsmangler -f [Input Word List] -o [Output File] 
* -m is minimum length, -x is maximum length

# Hydra
* hydra -l [Username] -P [Password List] (OPTIONS/TARGET)
* http-get for webpage
* SSH for SSH
* Keep track of words you use for ease of use