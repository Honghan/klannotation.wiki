# KLAnnotation API Documentation
General RESTful query URL pattern is like the following.
```
/api/{func}/({param1}/{param2}/...)
```
Responses are `JSON` coded.

### NB: passphrase protected projects 
If your project has been setup to use passphrase, you will need to add `passphrase` to each function call as one URL parameter. For example, 
```python
import requests

url = 'http://localhost:8000/api/docs/?passphrase=123'
response = requests.get(url)
print(response.content)
```

## List of functions
### **get documents list: `/api/docs/`**
```python
import requests

url = 'http://localhost:8000/api/docs/'
response = requests.get(url)
print(response.content)
```
Response will be an array of document IDs.
### **get document details: `/api/doc_detail/`**
```python
import requests

url = 'http://localhost:8000/api/doc_detail/001.txt'
response = requests.get(url)
print(response.content)
```
Response will be a dictionary like the following.
```javascript
{
  "content": "full-text-of-the-document",
  "anns": {} //JSON dictionary, see details on the structure below.
}
```

`anns` is a structure like the following.
```json
{
  "sentences": [], 
  "annotations": [],
  "phenotypes": []
}
```

- `sentences` array contains the sentences start/end offsets.
- `annotations` array contains the UMLS concept mentions ([details](https://github.com/Honghan/klannotation/wiki/UMLS-concept-mention-structure)).
- `phenotypes` array contains the mentions of entities in the customised gazetteer.


### search documents: `/api/search_docs/{query}/`, where `query` can be regular expressions.
**NB: search might be slow when the documents are more than 10k**
```python
import requests

url = 'http://localhost:8000/api/search_docs/AFib/'
response = requests.get(url)
print(response.content)
```
Response will be a list of ids, which are of those matched to the searches.

### search annotations: `/api/search_anns/{query}/`, where `query` can be regular expressions.
`query` is matched to `preferred labels`, `CUI`, `str` (original string) and `customised dictionary term types` 
**NB: search might be slow when the documents are more than 10k**
```python
import requests

url = 'http://localhost:8000/api/search_anns/AFib/'
response = requests.get(url)
print(response.content)
```
Response will be a list of ids, which are of those whose annotations are matched to the searches.

### **get document details using a mapping: `/api/doc_content_mapping/`**
```python
import requests

url = 'http://localhost:8000/api/doc_content_mapping/001.txt/HPO mapping'
response = requests.get(url)
print(response.content)
```
Response will be a dictionary like the following. **Only mapped UMLS concepts are kept**
```javascript
{
  "content": "full-text-of-the-document",
  "anns": JSON dictionary
}
```

### get available mappings: `/api/mappings/`
```python
import requests

url = 'http://localhost:8000/api/mappings/'
response = requests.get(url)
print(response.content)
```
Response will be a list of strings, denoting mapping names like `HPO mapping`

