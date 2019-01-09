* The approach of particular students is very different
see. e.g. hw20 Henn,Tolar,marta

* Sometimes the solutions are too complicated, Python is quite straightforward language
* Be universal - so after several first homeworks it is the best to use a method with parameters, e.g. in case of HW14 - integer split - consider all possibilities e.g. _int_split(999999999999999)_ i.e. no prime number found. Some of you created endless loop there.
* In case of input, let a user to make mistake and to repeat the choice, in that case you must also allow him to quit.
e.g. Sylvia
```diff
def user_input():
    while True:
        ui = input("Type an integer which is at least 15 digits long: ")
        try:
            ui = int(ui)
            ui = str(ui)
            if len(ui) < 15:
                print("{} digit(s).".format(len(str(ui))))
                continue
        except:
            print("It is not an integer.")
            continue
        break

    return ui
```
* If you know, use error handling to avoid not-handled errors to occur.
* If you know some library, use it but you must understand what you are doing.
* Use comments in the program (Nick Tolar). These programs are easy to understand but in case of a bit more complicated programs, comments are necessary.
```diff
# HW16 tolar

def ipSplit(ip):                        #here I split string into 4 integers

    retS = ip[0].split(sep='.')
    for i in range(len(retS)):
        retS[i]=int(retS[i])

    return retS

def ipOrder(ip):

    retS = ipSplit(ip)                  # now I just return the integers in order in wich I want to compare them
    return retS[0],retS[1],retS[2],retS[3]

def numA(ip):

    retS = ipSplit(ip)
    return ip[1], retS[0],retS[1],retS[2],retS[3]
        


ip_attempts = [("180.237.210.112", 9),("180.237.210.54", 5),("180.237.210.13", 12),("180.237.210.30", 5)]

ip_attempts.sort(key = ipOrder)
print ("for i):",ip_attempts)

ip_attempts.sort(key = numA)
print ("for ii):",ip_attempts)


'''
    I see what I did wrong now. I thought that it does not matter if I compare
    the whole string or each part individualy but it actually does because
    the parts do not have to be the same size. So now the program comapres each
    box of IP integer individualy with the first one being prioritized.
    
'''
```

* Do not create too complicated commands - it is difficult to understand, use more commands instead.
* Read carefully what is required - e.g. generate number of numbers instead generate numbers up to the number value...
* Do not be shy. Help each others and ask us for help or consultations.
* Be attentive - it is easy to make mistake 
* PRACTICE, MAKE MISTAKES  