#Search



 1. [Search documents](#search_docs)
 2. [Add documents to Search](#add_docs)
 3. [Delete documents from Search](#delete_docs)
 4. [Update documents on Search](#update_docs)

###About the Search API

About: The Search API will let you access the search engine on http://www.antwerpen.be. It will display all results from this platform, but you will also be able to add/update/delete content, if it is **owned** by you.


* **notice**: for these actions you will need a OAuth token - which can be obtained by filling in this form http://opendata.antwerpen.be/aanvraag-token .

##<a name="search_docs"></a>Search documents

Find posts on Solr via various criteria.
```
GET search/0.0.1/documents
```
**Parameters**

Name | Type | Description
-----|------|----------------
q | string | 	The search keywords

**Optional parameters**

Name | Type | Description
:--------|:--------:|:------------
limit | int | Optional, limits the number of returned results, default: 5
group | string | Optional, can be used to search only certain domains of results, ex: 'astad', default: empty
offset | int | Optional, number of posts to skip, default: 0


**Example:**

Suppose you want to search for fubar. Your query might look like this.

http://services.antwerpen.be/search/0.0.1/documents?q=fubar&limit=10&group=&offset=0

In this request, we’re searching for documents with the word 'fubar' in the name, the description, or content. We’re limiting the results to only find the first 10 items.

**Example response:**
```
Status Code: 200 OK
Access-Control-Allow-Headers: X-Application-Id
Access-Control-Allow-Methods: POST, GET
Access-Control-Allow-Origin: [URL]
Connection: Keep-Alive
Content-Length: 1751
Content-Type: application/json; charset=utf-8
Date: Mon, 12 Jan 2015 12:18:59 GMT
Keep-Alive: timeout=5, max=100


{
  "success": true,
  "limit": "10",
  "offset": 0,
  "group": false,
  "results": [
  {
    "app": "vrijetijdskalender",
    "context": "astad",
    "results": [
    {
      "id": "9dc890f8-058a-477c-80cc-35f0a2551986",
      "title": "Gunman & Judah present ANDY C",
      "url": "/vrijetijdskalender/detail/9dc890f8-058a-477c-80cc-35f0a2551986",
      "thumbnail": "http://media.uitdatabank.be/20140903/0096bf22-9e10-49e7-baa1-2028d34406eb.jpg",
      "text": "Gunman & Judah invite ANDY C: de meester, de heerser! Andy C (UK, Ram Records) Gunman & Judah One87 & MC Mush M&T Fubar Drumderground Shadow Crooks"
    }
    ],
    "total": 1
  }
  ]
}
```


----------
##<a name="add_docs"></a>Add documents to Search

Add new item to Solr, this is done via cURL request, sending valid JSON data along with the request.

* **Notice**: You need to be authenticated to be able to execute this action, otherwise you will receive a **http 401-error**.

```
POST search/0.0.1/documents
```

**Required parameters:**

Name | Type | Description
:-----|:------:|:-----------------
app | string | The name of the application in which to post
categories | array | Array containing tags for the post
groupfield | string | Group results based on app name, content-type, ... or freely chosen when adding posts
id | string | Your unique identifier for the post
site | string | Your application name
title | string | The title for the post
thumbnail | string | Url with the thumbnail image
url | string | Absolute url to the post


**Optional parameters:**

Name | Type | Description
:----|:----:|:---------------
languages | array | Array containing language setting for the post, default: "nl"
summary | string | Short summary for the post
body | string | The contents of the post


**Example:**
```
curl --header "Content-Type:application/json"
-r "Accept: application/json" --header "Authorization: [OAUTH TOKEN]"
-X POST
-d '{"app": "kanalen", "groupfield": "astad", "id": "testid_1", "site": "astad", "summary": "summary", "body": "this is some text", "thumbnail": "https://assetsbeta.antwerpen.be/srv/assets/api/image/fabc995a-b9ef-446e-acde-07aed54f6260/Bell_klein.jpg", "title": "Title", "url": "/kanalen/selectiecentrum-stad-antwerpen", "keywords":["kw1", "kw2"], "categories": [], "languages": ["nl"]}' http://services.antwerpen.be/search/0.0.1/documents
```

**Example response:**
```
Status Code: 200 OK
Access-Control-Allow-Headers: X-Application-Id
Access-Control-Allow-Methods: POST, GET
Access-Control-Allow-Origin: [URL]
Connection: Keep-Alive
Content-Length: 1751
Content-Type: application/json; charset=utf-8
Date: Mon, 12 Jan 2015 12:18:59 GMT
Keep-Alive: timeout=5, max=100

{
    "success": true / false,
    "data": [],
    "msgs": [
        {
            "type": "S",
            "message": "Post successfully added!" / "Post could not be added!",
            "location": "bar",
            "persistance": "page"
        }
    ]
}
```


----------

##<a name="delete_docs"></a>Delete documents from Search
Delete an existing document from Solr, by passing the post_id through the call.

* **Notice** : You need to be authenticated to be able to execute this action, otherwise you will receive a  **http 401-error**.
```
DELETE search/0.0.1/documents/[id]
```

**Example:**
```
curl --header "Authorization: [OAUTH TOKEN]" -X DELETE http://services.antwerpen.be/search/0.0.1/documents/[id]
```
**Example response:**
```
Status Code: 200 OK
Access-Control-Allow-Headers: X-Application-Id
Access-Control-Allow-Methods: POST, GET
Access-Control-Allow-Origin: [URL]
Connection: Keep-Alive
Content-Length: 1751
Content-Type: application/json; charset=utf-8
Date: Mon, 12 Jan 2015 12:18:59 GMT
Keep-Alive: timeout=5, max=100

{
    "success": true / false,
    "msgs": [
        {
            "type": "E",
            "message": "Post successfully deleted!" / "Item could not be deleted!",
            "location": "bar",
            "persistance": "page"
        }
    ]
}
```

-------
##<a name="update_docs"></a>Update documents on Search

Update an existing document on Solr, by passing an (existing) id and JSON postdata to the call.

* **Notice:** You need to be authenticated to be able to execute this action, otherwise you will receive a **http 401-error** .


```
PUT search/0.0.1/documents/[id]
```
**Example:**

```
curl --header "Content-Type:application/json" -r "Accept: application/json" --header "Authorization: [OAUTH TOKEN]" -X PUT -d '{"app": "kanalen", "groupfield": "astad", "id": "id_1", "lastmodified": "", "site": "astad", "summary": "test summary - 3", "body": "this is some text - 3", "thumbnail": "https://assetsbeta.antwerpen.be/srv/assets/api/image/fabc995a-b9ef-446e-acde-07aed54f6260/Bell_klein.jpg", "title": "Title", "url": "/kanalen/selectiecentrum-stad-antwerpen", "keywords":["kw1", "kw2"], "categories": [], "languages": ["nl"]}' http://services.antwerpen.be/search/0.0.1/documents/[id]
```
* **Notice:** If **fields** are **ommited** in the JSON input array, the ommited fields will become **EMPTY** in the **saved result**!

**Example result:**
```
Status Code: 200 OK
Access-Control-Allow-Headers: X-Application-Id
Access-Control-Allow-Methods: POST, GET
Access-Control-Allow-Origin: [URL]
Connection: Keep-Alive
Content-Length: 1751
Content-Type: application/json; charset=utf-8
Date: Mon, 12 Jan 2015 12:18:59 GMT
Keep-Alive: timeout=5, max=100

{
  "success": true / false,
  "data": [],
  "msgs": [
  {
    "type": "S",
    "message": "Post updated." / "Post could not be updated",
    "location": "bar",
    "persistance": "page"
  }
  ]
}
```

**Example result 'post not found':**
```
{
  "success": false,
  "data": [],
  "msgs": [
  {
    "type": "S",
    "message": "No result with matching id found",
    "location": "bar",
    "persistance": "page"
  }
  ]
}
```

* **Notice:** when no matching post is found, it will return a **http 404-error**.
