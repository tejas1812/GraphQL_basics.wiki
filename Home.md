# Welcome to the GraphQL_basics wiki!
## What is GraphQL?

By definition, GraphQL is a query language for APIs and server-side runtime that was developed by Facebook in 2012. But, what does that mean? GraphQL is a language used by developers for querying data in a structured format. GraphQL API runs on a server that executes queries by using a schema defined for the data.  It is data source agnostic which means that it is not dependent on a particular database; We can use any database or microservice to fetch data. GraphQL is becoming a more and more popular choice for developing applications since it offers a more effective, potent, and adaptable approach to communicating with APIs.

<p align="center"><img alt=Data Flow through the GraphQL server" src="https://www.apollographql.com/blog/static/c964f7d6c9935364925866420898f32b/Untitled-2.png"></p>  

### Example Query
![Screen Shot 2023-03-22 at 6 39 46 PM](https://user-images.githubusercontent.com/112455718/227073033-1140cd64-1765-4e5f-baed-c40433be70bd.png)

### Result
![Screen Shot 2023-03-22 at 6 40 07 PM](https://user-images.githubusercontent.com/112455718/227073134-f4c68083-4875-4981-a7b3-e08ecccad0ac.png)



Now, Let’s dive into some core concepts in GraphQL



## How does GraphQL work?

### Schema

GraphQL provides a strongly typed schema that allows developers to define the structure of the data being queried. This makes it easier to understand the data being returned and provides better documentation for the API. The schema can also be used to enforce data validation and ensure that only valid data is returned.

Let's add a `Book` type to the schema from the previous example

The schema for the above example would be
``` 
  type Book {
    id: Int
    title: String
    author: String
  }

  type Query {
    books: [Book]
    hello: String
  }
;
```

Here, the `Book` type is used to define all the fields which are queryable for every book. Each type in the schema is defined by the fields it contains and their datatypes. 

`Query` is a special type that lists every possible query a client can execute, along with its return type. In this example, `books` query will return an array of 0 or more books and `hello` query will return a string. 

### Resolver

A resolver is a function that is responsible for fetching the data for a particular field in a GraphQL query. When a client sends a query to a GraphQL server, the server determines which resolver functions to call based on the fields requested in the query.

Let's take a look at the resolver function for the above example

```
const books = [
  {
    id: 1,
    title: 'To Kill a Mockingbird',
    author: 'Harper Lee',
  },
  {
    id: 2,
    title: 'Dune',
    author: 'Frank Herbert',
  },
];


const resolvers = {
  Query: {
    books: () => books,
    hello: () => "Hello CSCI-5828",
  },
};
```
Resolvers are used to define how to fetch the types defined in your schema. In this example, This resolver retrieves books from the `books` array above and the string `Hello CSCI-5828` for the `hello` query. Resolvers would be much more complex when we fetch data from multiple external sources.

### Queries and mutations

Queries and Mutations are operations that allow clients to communicate with the server and retrieve or modify data.

In simple terms, a query is a request for data from the server. They are read-only operations, i.e, they do not modify any data on the server.

However, A mutation is used to modify data on the server. It is used to create, update, or delete data on the server. Mutations can also return data, so clients can use them to update data on the server and receive updated data in response.

Now, Let's add a mutation `createBook` to add a new book to the array.

The Schema needs a new entry to support `Mutation`
```  
  type Mutation {
    createBook(title: String, author: String): Book
  }
```
Here we are defining `createBook` to take `title` and `author` as input and return the `book` it just added.

The resolver needs to be updated with the implementation of `createBook`
```
const resolvers = {
  Query: {
    books: () => books,
    hello: () => "Hello CSCI-5828",
  },
  Mutation: {
    createBook: (parent, args) => {
      const newBook = {
        id: books.length + 1,
        title: args.title,
        author: args.author,
      };

      books.push(newBook);

      return newBook;
    }
  }
};
```
Mutation from the client to add a new book

![Screen Shot 2023-03-22 at 9 32 42 PM](https://user-images.githubusercontent.com/112455718/227095480-65ef82a3-6b57-44fa-a30f-bd5807a72268.png)

The response from the GraphQL server

![Screen Shot 2023-03-22 at 9 32 59 PM](https://user-images.githubusercontent.com/112455718/227095309-06c5d048-f5f5-495d-b78a-6f150b3f2059.png)

## Key Benefits

### Prevents Over-fetching and under-fetching

Over-fetching occurs when an API returns more data than what is needed. This results in slower performance and increased bandwidth usage. From the previous example if we have to get just the book `title`, the traditional approaches can only retrieve the whole record. But with `GraphQL` we can specify the field that needs to be returned i.e, `title` which ensures that we get exactly what we asked for. 

Under-fetching occurs when an API doesn't return enough data. This means that the client would have to make additional requests to fetch data. In more complex scenarios where there are multiple types in the schema and there is a complex query from the client to fetch data, REST may not get all the required data through a single request. GraphQL solves this issue by retrieving the data in one go. Refer to this [article](https://medium.com/@AshKamdar/16-can-graphql-solve-rest-apis-underfetching-problem-529bc2d419c5) for how GraphQL is efficient in solving the under-fetching problem

### Strongly typed schema

The structure of the data retrieved from the REST endpoint may not be known beforehand. This issue is addressed by GraphQL using a well-defined schema. This strongly typed schema allows developers to define the structure of the data being queried. This makes it easier to understand the data being returned and provides better documentation for the API. The schema can also be used to enforce data validation and ensure that only valid data is returned. 

This defines the API contract between the client and server which means that changes to the server's implementation won't necessarily break the client's queries as long as the schema remains the same. This ensures easier collaboration between front-end and back-end developers, as they can work independently on their respective parts of the codebase.


### Support

Graph QL server implementation is supported in the majority of the languages which has resulted in the widespread industry adoption

## Disadvantages

### Caching

One of the drawbacks of using GraphQL is that it does not have native support for caching, unlike REST APIs which can leverage HTTP caching for multiple endpoints. This means that GraphQL requires additional setups to implement caching, such as using a separate library or creating a unique identifier system for the backend. This additional setup can be time-consuming and may require more expertise from the developer.

### Complexity

GraphQL introduces additional layers of complexity to your application architecture. The need to define a schema and write resolver functions can be daunting for developers who are unfamiliar with GraphQL. This can lead to longer development times and higher costs.


## When to use GraphQL?

GraphQL should be used when there are complex data requirements, as it provides fine-grained control over data fetching. It is also useful in scenarios where rapid development and iteration are required, as its schema-based development and declarative queries can help reduce communication overhead and speed up development. Additionally, GraphQL is beneficial when developing applications that need to be used across multiple platforms or use a microservices architecture. 
## References
* Code samples - https://github.com/tejas1812/GraphQL_basics
* https://www.apollographql.com/blog/graphql/basics/what-is-graphql-introduction/
* https://graphql.org/learn/
* https://dev.to/mrfrontend/graphql-microservices-architecture-by-apollo-1m75
* https://www.youtube.com/@WebDevSimplified
* https://netflixtechblog.com/beyond-rest-1b76f7c20ef6
* https://medium.com/@AshKamdar/16-can-graphql-solve-rest-apis-underfetching-problem-529bc2d419c5