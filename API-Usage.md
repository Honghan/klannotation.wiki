# KLAnnotation API Documentation
General RESTful query URL pattern is like the following.
```
/api/{func}/({param1}/{param2}/...)
```
Responses are `JSON` coded.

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
  "anns": JSON dictionary
}
```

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

