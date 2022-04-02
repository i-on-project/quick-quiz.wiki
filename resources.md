# Resources

## Elasticsearch
>"Each document is a collection of fields, which each have their own data type. When mapping your data, you create a mapping definition, which contains a list of fields that are pertinent to the document. A mapping definition also includes metadata fields, like the _source field, which customize how a document’s associated metadata is handled."

[Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)

![...](https://github.com/i-on-project/quick-quiz/blob/main/Documentation/Elastic.jpg)

[NoSQL Reference 1](https://medium.com/tech-tajawal/learning-mongodb-sql-vs-nosql-structure-part-1-bae411cce546)

Example of a possible User Index:

| USER |
| --- |
```json
{
	"_id": ObjectId,
	"name": String,
	"email": String,
	"templates": [ 
		{
			"type": String,
			"question": String,
			"option_count": Int,
			"options": [ 
				{
					"option": String,
					"correct": Boolean
				}	
			]
		}
	]
}
```

[NoSQL Reference 2](https://medium.com/tech-tajawal/nosql-modeling-database-structuring-part-ii-4c364c4bc17a) 

