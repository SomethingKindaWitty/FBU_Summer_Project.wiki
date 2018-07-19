The News Parser backend is built using flask. Its repository can be found [here](https://github.com/SomethingKindaWitty/FBUNewsParser).

Here I will discuss some of the routes that the backend can accept and their return types:

***
GET
`/sources`

Returns: `[String, String...]

Description = Returns a list of strings of reputable sources.

EXAMPLE: https://fbu-api.herokuapp.com/sources
***
POST
`/getArticle`

Params: `"url":(the url for the article)`

Returns:

`{"text": String,`


`"keywords": List<String>,`


`"category": String`
`}`

Description = Returns the body of the article, the keywords, and the category.