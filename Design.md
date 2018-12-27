Disclaimer :

"This is meant to give hints, and give you an understanding of what I understood from the requirement document. 

There are multiple ways to do it. But the following is one of the many ways.  I am not sharing the code but just explaining the requirement. The idea is based on a NoSQL implementation. Not sure if it works in SQL. But the  logic must be the same."



This method makes use of schema and model generation on runtime. Then the DAO is constructed on runtime with a generic implementation.



Generally, the schema is defined  in  a file. You require it, load it, import it or whatever to load the schema into your model. 



But here, the major problem is that you never know the schema until you see the body of the request. 



Let's have a look at  one scenario 



Request 1 : 

say,

/api/student
{id: 1234,
name: "IAmGroot"
}


Request 2:



/api/student
{id: 3456,
name: "Hulk",
power: "I am Hulk"
}
The request body is transformed into a meta-schema or metadata of the table or collection for each request. 



For request 1 : 

table or collecion name student
{id: Number
name:  String     }


But request 2 has got a different schema for the same table or record student, the schema for the request should look like something as follows





For request 2 : 

table or collecion name student
{
 id: Number,
 name:  String,
 power: String,
}




If the existing schema and schema of the current document is different, then the metadata in the database must be updated.



In addition to the table records or collection documents

-  a collection or table to store the id of a table (name)

and the fields associated with it is required.



Steps:

1. if the table containing the metadata or the schema of the table on which query is to be performed is present,

then the field and field types must be fetched from the database.

2. Use the metadata to create a schema on runtime. 

3. Now, the schema is present, use the above and the collection or table name to generated a model on runtime

4. Finally, you have the model. Store this in a variable or constant. Now, access the methods for finding 

5. insert, update or delete the document based on the dao obtained before. 





Hence, you would need something as follows, 



In the database, 

A list of metadata for each table  must be created in the database 

[
 { table1 name:value,  fields: { {field1: type}, {field2: type }  }   },
 { table2 name:value,  fields: { {field1: type}, {field2: type }  }   },
]






Challenges in mapping table :

1. /api/table1/:table1Id/:table2/:table2Id
2. /api/table2/:table2Id/:table1/:table1Id


Both of the above endpoints must point to the same table to keep it simple. Figure out a way to construct a table name  irrespective of the order of table names in the request





Major disadvantage :

For each request, 

- Check if the collection  is present -> match the existing schema -> if `false` update and then insert a record or document

- But optimizing this by loading models and storing them on an array on server start and then updating is way out of the scope and 





I know this text is really long. Feel free to edit or fix typos if there are any. 

Thanks