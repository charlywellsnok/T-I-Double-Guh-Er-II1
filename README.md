T-I-Double Guh-Er: That spells Tigger! Write a function tiggerfy() that accepts a string word and returns a new string that removes any substrings t, i, gg, and er from word. The function should be case insensitive.

def tiggerfy(word):
	pass
Example Usage:

word = "Trigger"
tiggerfy(word)

word = "eggplant"
tiggerfy(word)

word = "Choir"
tiggerfy(word)




#function tiggerfy() that accepts string word and returns a new string that removes substring
#t, i, gg, er . The function should  be case insensitive.

def tiggerfy(word):
    result = word.lower()
    lst = ["t","i","gg", "er"]
    
    
    for lst1 in lst:
        result = result.replace(lst1, "")
    return result
        
word = "Trigger"
print(tiggerfy(word))

word = "eggplant"
print(tiggerfy(word))

word = "Choir"
print(tiggerfy(word))
    
