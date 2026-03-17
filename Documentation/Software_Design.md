---
header_enum: true
---

[[_TOC_|levels = 3]]


# Layers


```mermaid
architecture-beta
    group frontend(internet)[Frontend]
    
    service html(web)[HTML] in frontend
    service css(web)[CSS] in frontend
    service js(web)[JavaScript] in frontend
    
    html:R -- L:css
    js:R -- L:html
    
    
    group backend(server)[Backend]
    
    service db(database)[Database] in backend
    service python(server)[Python] in backend
    
    python:B -- T:db
    
    
    junction communication
    junction jscomm
    
    communication:B --> T:python{group}
    communication:T --> B:html{group}
    communication:L -- R:jscomm
    jscomm:T --> B:js{group}
    
```



## The Frontend





## The Backend






## Data Transfer

### Sending an Update
[<img align="right" src="./../Images/sending_update.jpg" />]
If the backend decides to send updated data to the frontend the dict/object to send should have the following format.


```json
{
    'reload': False,
    'status': 'error',
    category_key: {
        key_1: value,
        key_2: value,
        key_3: value
    }
}
```

The frontend then handles the request to reload the full page, evaluates the status and processes the category_key and its data.


### Requesting an Edit
[<img align="right" src="./../Images/requesting_edit.jpg" />]
When the user makes an input, the data will be collected in js and packaged into an object/dict. It is then send to the backend and should have the following format.


```json
{
    method: 'POST',
    headers: {'Content-Type':'application/json'}
    body: {
        category_key: {
            key: value
        }
    }
}
```
