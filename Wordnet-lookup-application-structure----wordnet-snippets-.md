# The snippets application in wordnet project    
## RESTful API design  
    
Word lookup is done through APIs which sit in the `snippets/views.py` module. A bootstrapped documentation is done through an API which shall be the only documentation here.    
    
### API endpoint  
`v1/wordnet/help/list_apis`    
This describes and enumerates the endpoint and input parameters(data types as well as valid values) for each of the APIs.

## Implementing new API designs    

From a developers perspective who is going to design and implement new APIs for wordnet, the only requirement is using the viewset(as is already done) in `snippets/views.py` module. And the documentation(whatever is needed, like API endpoint, input parameters, and anything more) should be specified as docstrings immediately after the particular view method definition. This would automatically picked by the help API and displayed as a part of the documentation process.    
  
  

