## Native support for user defined entities

Goms is potentially just an empty *casing* if you have not defined any entities. To use goms, you have to put down your domain design in paper and accordingly build goms.

Let's go through some examples to see how we can implement different use cases.


### Multi-user blogging system

To build a blogging site, consider the following entities:

- Blog : We are defining blog as a collection of "Post". Blog has a title and aggregated "view count".
- Post : Post has a title and content itself.
- Comment : Post can have many comments. A comment itself has "author name" and "comment body"

We defined the entities themselves and also their relations. The above schema would convert to JSON as follows:


```json
"tables": [
    {
      "tableName": "blog",
      "columns": [
        {
          "name": "title",
          "dataType": "varchar(500)",
          "columnType": "label"
        },
        {
          "name": "view_count",
          "dataType": "int(11)",
          "columnType": "measurement"
        }
      ]
    },
    {
      "tableName": "post",
      "columns": [
        {
          "name": "title",
          "dataType": "varchar(200)",
          "columnType": "label"
        },
        {
          "name": "body",
          "dataType": "text",
          "columnType": "content"
        }
      ]
    },
    {
      "tableName": "comment",
      "columns": [
        {
          "name": "body",
          "dataType": "text",
          "columnType": "content"
        },
        {
          "name": "likes_count",
          "columnName": "likes_count",
          "dataType": "int(11)",
          "columnType": "measurement"
        }
      ]
    }
  ],
  "relations": [
    {
      "subject": "comment",
      "relation": "belongs_to",
      "object": "post"
    },
    {
      "subject": "post",
      "relation": "belongs_to",
      "object": "blog"
    },
    {
      "subject": "blog",
      "relation": "has_one",
      "object": "post",
      "objectName": "current_post",
      "subjectName": "current_post_of"
    }
  ],

```

### Clotihng style management and order management 

We could come up with a design for say a "Clothing brand who maintains styles and their orders" Create extensively related entities, eg. "Clothing Style" has a "Style File", some "Orders" and "Costing", and Orders have "Vendors" associated to them. Checkout samples for these examples.

Skipping JSON for brevity.


```Goms is built to treat your entities as the base of its working.```



