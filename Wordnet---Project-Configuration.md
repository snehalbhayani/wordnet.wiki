# Project level Configuration    
### 1. **wordnet/wordnet/settings.py :**    
This file holds the project level settings for wordnet. This includes variety of database backends, logging settings, active applications, etc.     
    
### 2. **wordnet/wordnet/urls.py :**    
This file defines the base url prefixes for each of the applications.    
    
# Application level configuration    
### 1.  **wordnet/snippets/urls.py :**    
Snippets has RESTful API design and hence this file defines the API endpoints for word lookup.   
    
### 2.  **wordnet/snippets/staticpaths.py :**    
This file lists various variable values for graph database NEO4J's database distribution path, corpus_for_examples and url_for_pronunciation.    
    
### 3. **wordnet/searchapi/urls.py :**    
Searchapi has RESTful API design and hence this file defines the API endpoints for search.   
    




