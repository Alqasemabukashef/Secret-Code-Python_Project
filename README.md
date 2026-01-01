# Secret-Code-Python_Project

## Write a Python program to translate a message into secret code language. Use the rules below to translate normal English into secret code language

## Coding:
If the word contains at least 3 characters, remove the first letter and append it at the end
Now append three random characters at the start and the end  
else:
Simply reverse the string

# Decoding:
if the word contains less than 3 characters, reverse it
else:
Remove 3 random characters from start and end. Now remove the last letter and append it to the beginning

## Here is a solution:
```
st =input("Enter message : ")
words = st.split(" ")
coding = input(" 1 for Coding or 0 for Decoding ")
coding = True if (coding =="1") else False
if( coding):
   nwords = []
   for word in words:
       if(len(word) >= 3):
         e1 = "def"
         e2 = "zrt"
         stnew = e1 +word[1:] +word[0] + e2
         nwords.append(stnew)
       else:
           nwords.append(word[::-1])
   print((" ").join(nwords))

else:
    nwords = []
    for word in words:
        if(len(word) >= 3):
          stnew =  word[3:-3] 
          stnew = stnew[-1] +stnew[:-1]
          nwords.append(stnew)
        else:
            nwords.append(word[::-1])
    print((" ").join(nwords))
```
## Done by : Alqasem Abukashef

