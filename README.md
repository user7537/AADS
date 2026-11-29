CS Practical File: Data Privacy

Vivaan Singh Adhikari

Roll No. 24/48029

1 Practical 1: Caesar Cipher (Substitution Cipher)

Listing 1: practical1.py

1 def caesar ( text , shift , decrypt = False ):

2 if decrypt :

3 shift = - shift

4 result = ""

5 for ch in text :

6 if ch . isalpha () :

7 base = ord (’A’) if ch . isupper () else ord(’a’)

8 result += chr (( ord ( ch ) - base + shift ) % 26 + base )

9 else :

10 result += ch

11 return result

12

13 msg = input (" Enter message : ")

14 s = int ( input (" Enter shift key: ") )

15

16 enc = caesar ( msg , s)

17 dec = caesar ( enc , s , decrypt = True )

18

19 print (" Encrypted :", enc )

20 print (" Decrypted :", dec )

Figure 1: Output of practical1.py

2 Practical 2: Rail Fence Cipher (Transposition Cipher)

Listing 2: practical2.py

1 def encrypt ( text , key ):

2 if key == 1:

3 return text

4 rails = [’’] * key

5 r , d = 0 , 1

6 for ch in text :

7 rails [r ] += ch

8 if r == 0:

9 d = 1

10 elif r == key - 1:

11 d = -1

12 r += d

13 return ’’. join ( rails )

14

15 def decrypt ( cipher , key ) :

16 if key == 1:

17 return cipher

18 pattern = []

19 r , d = 0 , 1

20 for _ in range ( len ( cipher )) :

21 pattern . append (r)

22 if r == 0:

23 d = 1

24 elif r == key - 1:

1 25 d = -1

26 r += d

27

28 rails = [’’] * key

29 idx = 0

30 for rail in range ( key ) :

31 for pos in pattern :

32 if pos == rail :

33 rails [ rail ] += cipher [ idx ]

34 idx += 1

35

36 result = ""

37 counters = [0] * key

38 for pos in pattern :

39 result += rails [ pos ][ counters [ pos ]]

40 counters [ pos ] += 1

41 return result

42

43 msg = input (" Enter message : ")

44 k = int ( input (" Enter key ( rails ): "))

45

46 enc = encrypt ( msg , k)

47 dec = decrypt ( enc , k)

48

49 print (" Encrypted :", enc )

50 print (" Decrypted :", dec )

Figure 2: Output of practical2.py

3 Practical 3: SHA-256 Password Hashing

Listing 3: practical3.py

1 import hashlib

2

3 def hash_password ( password ):

4 return hashlib . sha256 ( password . encode () ). hexdigest ()

5

6 pw = input (" Enter password : ")

7 hashed = hash_password ( pw )

8

9 print (" Plain :", pw )

10 print ("SHA -256 :", hashed )

Figure 3: Output of practical3.py

4 Practical 4: Password Breach Check using Have I Been Pwned

alice,password

bob,123456

charlie,MyS3cur3P@ss!

2 Listing 4: practical4.py

1

2 import hashlib

3 import requests

4

5 def check_password ( password ):

6 sha1 = hashlib . sha1 ( password . encode (’utf -8 ’)). hexdigest () . upper ()

7 prefix , suffix = sha1 [:5] , sha1 [5:]

8

9 url = f" https :// api . pwnedpasswords . com / range /{ prefix }"

10 response = requests . get ( url )

11 response . raise_for_status ()

12

13 for line in response . text . splitlines () :

14 h , count = line . split (’:’)

15 if h == suffix :

16 return int ( count )

17 return 0

18

19 # Read file : username , password per line

20 with open (’users .csv ’, ’r’) as f:

21 for line in f :

22 line = line . strip ()

23 if not line or ’,’ not in line :

24 continue

25 username , password = line . split (’,’, 1)

26 count = check_password ( password )

27 if count :

28 print (f"[ LEAKED ] { username }: found { count : ,} times ")

29 else :

30 print (f"[ SAFE ] { username }: not found ")

Figure 4: Output of practical4.py

5 Practical 5: Dictionary-Based Passphrase Generator

Listing 5: practical5.py

1 import secrets

2

3 with open (’wordlist . txt ’, ’r’) as f :

4 words = [ w. strip () for w in f if w . strip () ]

5

6 num_words = int ( input (" How many words ? "))

7 separator = input (" Separator (e.g. -): ") or "-"

8

9 chosen = [ secrets . choice ( words ) for _ in range ( num_words ) ]

10 passphrase = separator . join ( chosen )

11

12 print (" Passphrase :", passphrase )

13

14 import math

15 entropy = num_words * math . log2 (len ( words ))

16 print (f" Entropy : { entropy :.1 f} bits ")

6 Practical 6: Brute-Force Password Simulator

Listing 6: practical6.py

1 import itertools

2 import string

3 import time

3 Figure 5: Output of practical5.py

4

5 def brute_force ( target , max_len =4 , charset = string . ascii_lowercase ) :

6 start = time . time ()

7 attempts = 0

8 for length in range (1 , max_len + 1) :

9 for combo in itertools . product ( charset , repeat = length ) :

10 attempts += 1

11 guess = ’’. join ( combo )

12 if guess == target :

13 elapsed = time . time () - start

14 return guess , attempts , elapsed

15 return None , attempts , time . time () - start

16

17 target = input (" Enter password to crack ( lowercase , max 4 chars ): ")

18 charset_name = input (" Charset [ lower / digits / all ]: "). strip () . lower ()

19

20 charsets = {

21 " lower ": string . ascii_lowercase ,

22 " digits ": string . digits ,

23 " all ": string . ascii_letters + string . digits ,

24 }

25 charset = charsets . get ( charset_name , string . ascii_lowercase )

26

27 guess , attempts , elapsed = brute_force ( target , max_len = len ( target ) , charset = charset )

28 print (f" Cracked : ’{ guess } ’ in { attempts : ,} attempts , { elapsed :.4 f} sec")

Figure 6: Output of practical6.py

7 Practical 7: Digital Signature Demonstration

Listing 7: practical7.py

1 from cryptography . hazmat . primitives . asymmetric import rsa , padding

2 from cryptography . hazmat . primitives import hashes

3

4 private_key = rsa . generate_private_key ( public_exponent =65537 , key_size =2048)

5 public_key = private_key . public_key ()

6

7 document = b" Agreement : Pay $100 to Alice . Signed : Bob "

8 print (" Original document :", document . decode () )

9

10 signature = private_key . sign (

11 document ,

12 padding . PSS ( mgf = padding . MGF1 ( hashes . SHA256 () ) , salt_length = padding . PSS . MAX_LENGTH ) ,

13 hashes . SHA256 () ,

14 )

15 print (" Signature (hex , first 64 chars ):", signature . hex () [:64] , "... ")

16

17 try :

18 public_key . verify (

19 signature , document ,

4 20 padding . PSS ( mgf = padding . MGF1 ( hashes . SHA256 () ) , salt_length = padding . PSS . MAX_LENGTH ) ,

21 hashes . SHA256 () ,

22 )

23 print ("[ VALID ] Original document is authentic .")

24 except Exception :

25 print ("[ INVALID ] Verification failed .")

26

27 tampered = b" Agreement : Pay $9999 to Alice . Signed : Bob "

28 try :

29 public_key . verify (

30 signature , tampered ,

31 padding . PSS ( mgf = padding . MGF1 ( hashes . SHA256 () ) , salt_length = padding . PSS . MAX_LENGTH ) ,

32 hashes . SHA256 () ,

33 )

34 print ("[ VALID ] Tampered document is authentic .")

35 except Exception :

36 print ("[ INVALID ] Tampered document rejected - signature does not match .")
