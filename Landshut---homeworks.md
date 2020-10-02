
 Profile picture of Landshut - Python courses.
General





Meet 


Excercises and optional homeworks
Last edited: 44m ago
Optional HW1: HTML table - easy
Create Python program, which generates simple html table, which in Internet browser displays thje table with boundaries. Headlines and table content are listed bellow. The structure is namedtuple - easily take the structure to a clipboard (copy and paste) and put it into your program. 

Here you can see how HTML structure is created, if you do not know.

The output will be the file stured in your home directory, which you will also add to the moodle to your program.  hw10_yourname.html. If you want to open it e.g.:

f = open("hw10_yourname.html", "w", encoding="utf8")

 
import collections
GoT = collections.namedtuple("noble_houses","house_name noble_name noble_surname house_motto")
houses= []
houses.append(GoT("House Baratheon", "extinct", "extinct", "Ours Is the Fury"))
houses.append(GoT("House Bolton", "extinct" , "extinct", "Our Blades Are Sharp")) 
houses.append(GoT("House Lannister", "Jaime", "Lannister", "Hear Me Roar!"))
houses.append(GoT("House Martell", "Ellaria", "Sand", "Unbowed, Unbent, Unbroken"))
houses.append(GoT("House Stark", "Sansa", "Stark", "Winter Is Coming"))
houses.append(GoT("House Targaryen", "Daenerys", "Targaryen", "Fire and Blood"))
houses.append(GoT("House Tully", "Edmure", "Tully", "Family, Duty, Honor"))
houses.append(GoT("House Greyjoy", "Euron", "Greyjoy", "We Do Not Sow"))
houses.append(GoT("House Arryn", "Robin", "Arryn", "As High as Honor"))
houses.append(GoT("House Stokeworth", "Tanda", "Stokeworth", "Proud to Be Faithful"))
Help: For output in html structure, I recommend you to use format.
Optional HW2: Cycle - easy
 
For 10 random numbers from 19 to 999 and for number 27 create the function cycle with the following rules:

 

if the number n is even count n/2
if the number n is odd count  3n + 1
do the cycle until n == 1
Compare how many steps you needed to reach 1 for all numbers. 

Print all the steps for the number n with the most steps.

Optional HW3: Generate prime numbers - moderate
 List all positive prime numbers between any two user-input integers (inclusive).

For example, if 10 and 31 are the user-input integers, the list should look as below.

For solution use keyword any

Output: 

The list of prime numbers from 10 to 31 are 11, 13, 17, 19, 23, 29, 31
Optional HW4: Affine cipher - moderate
Task
Create Python program, which enables to encrypt and decrypt text according to the Affine cipher. Do not keep small and capital letter, other letters (spaces, question marks etc. ) must be kept.

The program will be called affine_cipher(text,en), where text is ascii text and en is boolean (True means ciphering, False means defiphering).

The program can be tried with the following text.

text="zwmcp zwmcp, nepvwvm npwmrz,wv zrc hapcuzu ah zrc vwmrz;oriz wqqapzil rivx ap cyc,saelx hpiqc zry hciphel uyqqczpy?wv oriz xwuzivz xccfu ap ugwcu.nepvz zrc hwpc ah zrwvc cycu?av oriz owvmu xipc rc iufwpc?oriz zrc rivx, xipc ucwdc zrc hwpc?ivx oriz uraelxcp, ivx oriz ipz,saelx zowuz zrc uwvcou ah zry rcipz?ivx orcv zry rcipz ncmiv za nciz,oriz xpcix rivx? ivx oriz xpcix hccz?oriz zrc riqqcp? oriz zrc sriwv,wv oriz hepvisc oiu zry npiwv?oriz zrc ivjwl? oriz xpcix mpiuf,xipc wzu xcixly zcppapu sliuf!orcv zrc uzipu zrpco xaov zrcwp ufcipuivx oizcp’x rcijcv owzr zrcwp zcipu:xwx rc uqwlc rwu oapg za ucc?xwx rc ora qixc zrc liqn qigc zrcc?zwmcp zwmcp nepvwvm npwmrz,wv zrc hapcuzu ah zrc vwmrz:oriz wqqapzil rivx ap cyc,xipc hpiqc zry hciphel uyqqczpy?"
Theory
 

Clear text	a	f	f	i	n	e	 	c	i	p	h	e	r
x	0	5	5	8	13	4	 	2	8	15	7	4	17
5x+8	8	33	33	48	73	28	 	18	48	83	43	28	93
(5x+8) mod 26	8	7	7	22	21	2	 	18	22	5	17	2	15
Ciphered text	I	H	H	W	V	C	 	S	W	F	R	C	P
 

Ciphered text	I	H	H	W	V	C	 	S	W	F	R	C	P
y	8	7	7	22	21	2	 	18	22	5	17	2	15
21(y – 8)	0	-21	-21	294	273	-126	 	210	294	-63	189	-126	147
21(y - 8) mod 26	0	5	5	8	13	4	 	2	8	15	7	4	17
Clear text	a	f	f	i	n	e	 	c	i	p	h	e	r
 


 
Optional HW5: Sum of digits - elementary
Compute the sum of individual digits in a 6-digit user-input integer.

For example, if 123456 is the inputted integer print the following output.

Output: 1+2+3+4+5+6 = 21

 

Optional HW6: Integer splitting - moderate
Write a Python program to accept a user-input integer which is at least 15 digits long. Subsequently, follow the below steps.

1. Scan the user-input integer 3-digits at a time in a non-overlapping manner from left to right. Split the user-input integer into multiple integers at 3-digit prime numbers, and accumulate each integer in a list. If there are no 3-digit prime numbers in the user-input integer, then go to next step. Otherwise, print the list and terminate the program.

2. Scan the user-input integer 2-digits at a time in a non-overlapping manner from left to right. Split the user-input integer into multiple integers at 2-digit prime numbers, and accumulate each integer in a list. If there are no 2-digit prime numbers in the user-input integer, then go to next step. Otherwise, print the list and terminate the program.

3. Scan the user-input integer 1-digit at a time in a non-overlapping manner from left to right. Split the user-input integer into multiple integers at 1-digit prime numbers, and accumulate each integer in a list. If there are no 1-digit prime numbers, then simply add the user-input integer as the only list element and display the list.

Note:

a) If the last group has lesser number of digits than required, then simply append it with previous group if the previous group is non-prime or as separate group if the previous group is prime.

b) Do not explicitly use (hard code) the prime numbers in your program. 

c) 0 and 1 are non-prime numbers, whereas 2 is a prime number.

 

Example 1: If the user-input integer is 908263432139723, then the expected output is as follows.

Output:

The resultant list is [908263, 432139, 723]

 

Example 2: If the user-input integer is 908164432136316265231245, then the expected output is as follows.

Output:

The resultant list is [90816443,  213631, 626523, 1245]

 

Example 3: If the user-input integer is 9027163345724, then the expected output is as follows.

Output:

The resultant list is [902, 7, 163, 3, 45, 7, 2, 4]

Optional HW7: List sorting - elementary
Given the following list with IP addresses of clients and their corresponding number of connection attempts to a particular server.

ip_attempts = [("180.237.210.112", 9),
                             ("180.237.210.54", 5),
                             ("180.237.210.13", 12),
                             ("180.237.210.30", 5)]

 

Sort the list separately in the ascending order of (i) IP addresses, (ii) number of attempts first, and then IP addresses


 

Output for (i):

[("180.237.210.13", 12), ("180.237.210.30", 5),  ("180.237.210.54", 5), ("180.237.210.112", 9)]


 

Output for (ii):

[("180.237.210.30", 5),  ("180.237.210.54", 5), ("180.237.210.112", 9), ("180.237.210.13", 12)]

 

Note: remeber that IP is set of four numbers not a string....

Optional HW8: Python random password generator - advanced
Write the Python program, which will generate a random password according to the following password policy:


1. 2 alphabets in upper case
2. 3 numericals between 0 and 9
3. 3 special characters from the set [ !"#$%&'()*+,-./:;<=>?@[]^_`{|}~ ]  
help:  string.punctuation
4. 2 alphabets in lower case

5. Placing of the required small and capital letters, numbers, and punctuations in the password must be random

The characters must be placed in a string as per the following conditions:

1. The upper case alphabets are at least 4 positions away from each others,
and the sum of their position indexes is equal to 7

2. Each lower case alphabet appears immediately before an upper case alphabet

3. The special characters are placed at the tail end of the password
Generate the random password acc.to the password policy

Check that it applies the password policy

Optional HW9: Big digits - elementary
Task: From input or from random function print the big digits. Help is the shape of bigdigits.

`Zero = ["  ***  ",`
        `" *   * ",`
        `"*     *",`
        `"*     *",`
        `"*     *",`
        `" *   * ",`
        `"  ***  "]`
`One = [" * ", "** ", " * ", " * ", " * ", " * ", "***"]`
`Two = [" *** ", "*   *", "*  * ", "  *  ", " *   ", "*    ", "*****"]`
`Three = [" *** ", "*   *", "    *", "  ** ", "    *", "*   *", " *** "]`
`Four = ["   *  ", "  **  ", " * *  ", "*  *  ", "******", "   *  ",`
        `"   *  "]`
`Five = ["*****", "*    ", "*    ", " *** ", "    *", "*   *", " *** "]`
`Six = [" *** ", "*    ", "*    ", "**** ", "*   *", "*   *", " *** "]`
`Seven = ["*****", "    *", "   * ", "  *  ", " *   ", "*    ", "*    "]`
`Eight = [" *** ", "*   *", "*   *", " *** ", "*   *", "*   *", " *** "]`
`Nine = [" ****", "*   *", "*   *", " ****", "    *", "    *", "    *"]`

`Digits = [Zero, One, Two, Three, Four, Five, Six, Seven, Eight, Nine]`
Optional HW10: Read bits
Try this  *”0100100100100000011000010110110100100000011010000110111101101110011011110111001001100101011001000010000001110100011011110010000001110111011001010110110001100011011011110110110101100101001000000111100101101111011101010010000001100001011011000110110000100000011010010110111000100000011101000110100001100101001000000101000001111001011101000110100001101111011011100010000001100011011011110111010101110010011100110110010100111010”

or *”010101100110000101101100011000010111001000100000010011010110111101110010011001110110100001110101011011000110100101110011001000000101011001100001011011000110000101110010001000000100010001101111011010000110000101100101011100100110100101110011”

Every letter has 8 digits and represents one letter in binary.

Print the text (sentence) on the screen.

Optional HW11: Lightning tubes - challenging
You have a device that uses a Seven-segment display to display 2 digit numbers. However, some of the segments aren't working and can't be displayed.

You will be given information on the lit and broken segments. You won't know whether the broken segment is lit or not. You have to count and return the total number that the device may be displaying.

The input is a set of lit segments (the first argument) and broken segments (the second argument).

Uppercase letters represent the segments of the first out two digit number.
Lowercase letters represent the segments of the second out two digit number.
topmost: 'A(a)', top right: 'B(b)', bottom right: 'C(c)', bottommost: 'D(d)', bottom left: 'E(e)', top left: 'F(f)', middle: 'G(g)'
 


 
Example:

seven_segment({'B', 'C', 'b', 'c'}, {'A'}) == 2    #11, 71

seven_segment({'B', 'C', 'a', 'c', 'd', 'f', 'g'}, {'A', 'D', 'G', 'e'}) == 6    #15, 16, 35, 36, 75, 76

seven_segment({'A', 'B', 'C', 'D', 'E', 'F', 'a', 'b', 'c', 'd', 'e', 'f'}, {'G', 'g'}) == 4    #0, 8, 80, 88


 
13

 

Input: Two arguments. The first one contains the lit segments as a set of letters representing segments. The second one contains the broken segments as a set of letters representing segments.

Output: The total number that the device may be displaying.

Precondition:

all(re.match('[A-Ga-g]', s) for s in lit | broken)
len(lit & broken) == 0
Challenge - Maze - difficult optional
Challenge HW: optional, difficult
 

 

Input is  Ordered Dictionary, which you can download here.

Particular items are represented by ((0, 0), False) coordinates and boolean value, where True means "Can go" and False means "Wall, cannot go".

Graphical shape of the maze you can see here, to be able to imagine it.

Create the Python 3 program,which find and convert into Ordered Dictionary and graphically draw the path from the maze. The output will be Ordered Dictionary and png file, In the link you can see example (animation is not necessary). 

The program will be tested in different maze shapes.

HW1: Integer operation - elementary
 
HW1: Integer operation - elementary
homework

Due October 30, 2020 11:59 PM
Instructions
1. Take a 4-digit integer from the keyboard denoted as abcd, where a is the first digit, b is the second digit, and so on.

2. Calculate (ab-cd)(ad-bc). In case any of these subtractions is negative, ignore the negative sign and take its positive counterpart

3. Display the final output as The resultant of this operation is ___ with the result filling the blank.

For example, if 1234 is the inputted integer, a = 1, b = 2, c = 3, d = 4. Hence (ab-cd) = 12-34 = -22 (to be considered as 22),  (ad-bc) = 14-23 = -9 (to be considered as 9). Resultant = 229 .

Output: The resultant of this operation is 1207269217792

HW4: find words with the pattern - easy
HW4: find words with the pattern - easy
homework

Due September 29, 2020 11:59 PM
Instructions
Make the Python program which will:

From The dictionary txt file is here.  Find and print on the screen all the words from the file with the following pattern:

012324567    
Pattern are done like these e.g. ‘0.0.1.2.3’ [‘AARON’, ‘LLOYD’, ‘OOZED’] 

HW3 easier: Modulo 11 - easy
HW3 easier: Modulo 11 - easy
Due September 29, 2020 11:59 PM
Instructions
Modulo 11 is the check of e.g. bank accounts to avoid mistyping. The principle is:


 

Algorithm of the number ABCDEFGHIJ for the modulo 11 checking is:

Numbers

A

B

C

D

E

F

G

H

I

J

Weights

6

3

7

9

10

5

8

4

2

1

Position

10

9

8

7

6

5

4

3

2

1

 

Because the number could have 10 digits or less, the checking is counted from right position.


 

The number ABCDEFGHIJ is checked for the Modulo 11 compatibility if the sum S is divided by 11 without rest.


 

S = J*1 + I*2 + H*4 + G*8 + F*5 + E*10 + D*9 + C*7 + B*3 + A*6


 

Example:


 

Number = 2727

S = 7*1 + 2*2 + 7*4 + 2*8   (result is 55)

S / 11 = 5    (no rest)   The number 2727 is Modulo 11 compatible.


 

Tasks:

Define the function modulo11_check which will check the account for the Modulo 11
From the text file accounts.txt read the accounts numbers, each is in one row. Get rid of the bank number behind the / e.g. from 2727/2700 take the 2727 for the Modulo 11 check. The accounts, which are Modulo 11  compatible, including the / and the bank no. write to the output text file. I.e. 2727 is Modulo 11 compatible, so write 2727/2700 into the output text file named accounts_verified.txt.
Download the file accounts.txt from github https://raw.githubusercontent.com/MartaVohnoutovaBukovec/IOS-655-Python-a-Bash/master/accounts.txt
HW3 harder: Keys and keyholes - moderate
HW3 harder: Keys and keyholes - moderate
Due October 30, 2020 11:59 PM
Instructions
As input you are getting two multi-line strings

first is a keyhole scheme of the keyhole
second is a key scheme
Your task is to create Python3 program containing the function

key_and_keyhole()

which will return True if the key fits the lock and False if not. The key and keyhole are represented by the 'X' symbols, and '0' shows the empty space around the key and the door material around the keyhole. Pay attention that the key and keyhole can be displayed both vertically and horizontally.

 

keyhole

key turn

                       key

0X00000XX0

0XXXXXXXX0

0X00000XX0

 

clockwise 1800

 
0XX00000X0

0XXXXXXXX0

0XX00000X0


 

0X00000XX0

0XXXXXXXX0

0X00000XX0

 

==

0X00000XX0

0XXXXXXXX0

0X00000XX0


 

XX0

0XX

0X0

 

counterclockwise  900
00X0

XXX0

0X00


 

XX0

0XX

0X0

 

==

000

XX0

0XX

0X0

 

 

 

 

 

The checking is (or similar)
assert key_and_keyhole('''

0XX0

0XX0

00X0

00XX

00XX''',

'''

00000

000XX

XXXXX

XX000

00000''') == True

 

