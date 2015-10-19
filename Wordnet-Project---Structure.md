# Structure of the Django Wordnet project.    
# Project Layout    
## **wordnet/:**    
This is the Django project. The apps we have are **snippets**, **searchapi** and **lookupword**.    
### 1. **wordnet/snippets/ :**    
This is the application that exposes APIs for looking up words, relations between words and similarity between the words.    
### 2. **wordnet/searchapi/ :**     
This application exposes APIs for searching users, organizations, lessons and items. This application uses elasticsearch which has indexed and stored the above mentioned data after pulling the same from learnapt's database.    
### 3. **wordnet/lookupword/ :**     
This application has a simple gui for looking up words, relations between words and word based similarities.     
### 4. **Other Applications:**    
There are other applications which are for future extensions. **wordnet/insertword/** is for a provisioning of editing or adding words and their characteristics.    
    

