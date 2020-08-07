# Example WebApplication
The repository contains a working example application to show you how end-to-end testing can be done. It is located inside the folder 'Example WebApplication' and contains the following projects
|Project|Description
--------|------------
|DotNetCoreSqlDb|This is a working .Net core 3.1 Web Application, based on the azure example ([https://github.com/azure-samples/dotnetcore-sqldb-tutorial](https://github.com/azure-samples/dotnetcore-sqldb-tutorial))
|ToDoDatabase|A database project for the application. In the solution explorer you can click on 'publish' in the context menu of the project ToDoDatabase and it will create all the tables (ToDo, ;-)) in an existing database of your choice.
|WebApplicationTests|The actual tests are located in this project.

## The tests, an opinionated implementation
There are several different ways of testing a web application. I like to test it end-to-end as much as possible. Use the Microsoft TestServer to instantiate a webserver for a test, while also allowing us to override any services from `ConfigureServices`. The next choice is how to invoke it, my personal preference is to call it directly via a `HttpClient`. This will allow us to test without an actual/head-less browser. The nuget package AngleSharp is used to parse the page and check / get values from the page.
### nuget packages used:
|package|use
--------|------
AngleSharp|Parse an Html page.
Dapper|Micro ORM to connect to the database.
FluentAssertions|Makes the tests actually readable.
Microsoft.AspNetCore.TestHost|Create a web test server for each test.

 
## WebTestBuilder
The magic for each test happens in the class `WebTestBuilder`. The class will construct a new system under test for each test. It needs to perform 3 distinct tasks: Initialize the database, host the application, create a HttpClient instance

### Initialize the database
We will start with an empty the database for each test. Clear the database and create the ToDo table. It currently is just a single table, but you may want to use an external file with a complete SQL create script and initial data inserts.
```C#
var connection = (MemoryDbConnection)new MemoryDbConnectionFactory(  ).Create(  );
Database = connection.GetMemoryDatabase( );
Database.Clear(  );
connection.Execute( _SqlCreateTable );
```

### Host the application
We create a new TestServer and use our own MemroyDbConnectionFactory implementation to force the web application in using MemroyDbConnection during the tests.
```C#
var hostBuilder =  Host.CreateDefaultBuilder(  )
    .ConfigureWebHostDefaults( webBuilder =>
    {
        webBuilder
            .UseTestServer()
            .UseStartup<Startup>()
            .UseEnvironment( "Development" )
            .ConfigureTestServices( services =>
             {
                 services.AddTransient<IDbConnectionFactory, MemoryDbConnectionFactory>();
             } ); ;
    } );

var host = hostBuilder.Build();
host.Start();
```
 
### Create a HttpClient instance
The web application uses cookies for session and anti forgery token. The HttpClient does not handle cookies automatically, but needs delegate class. The class TestHttpClientHandler contains a CookieCollection and will store new  cookies in it.
Warning: You may need a static HttpClient instance if you run out of sockets. 
```C#
Client = new HttpClient( new TestHttpClientHandler( Server.CreateHandler() ) ) { BaseAddress = Server.BaseAddress };
```

## The test method
The tests are written with the MS Test SDK, but you can use any test framework of your personal preference. A test consists of these 3 steps:
|Arrange|Setup the system under test, create an instance of WebTestBuilder.
-----|--------------
Act|Do a HTTP GET or HTTP POST via the HttpClient instance (Client) of the WebTestBuilder
Assert|Verify that the action is performed properly. This may mean verify the HTTP result code, page returned or database modifications

### example test method
```C#
/// <summary>
/// If we have a rows in the table, make sure they are shown in the table.
/// Steps:
/// 1) Build the system under test
/// 2) Fill the database with 3 rows.
/// 3) Call the method TodosController.Index
/// 4) Check the return code = 200
/// 5) Get the table with the rows from the response document
/// 6) Make sure we have the same amount of rows as in the database
/// 7) Make sure the description of the tasks is correct.
/// </summary>
[TestMethod]
public async Task Index_WithEntries_TableIsFilled()
{
    // Arrange: Build with 3 rows in the database table
    var todoArray = new Todo[]
    {
        new Todo{ Description = "Task 1", CreatedDate = DateTime.Now },
        new Todo{ Description = "Task 2", CreatedDate = DateTime.Now },
        new Todo{ Description = "Task 3", CreatedDate = DateTime.Now },
    };
    var webTest = new WebTestBuilder(  ).WithTodoEntries( todoArray ).Build(  );

    // Act: Get the index page
    var response = await webTest.Client.GetAsync( @"/Todos/Index" );

    // Assert: Check that all went as expected
    response.EnsureSuccessStatusCode();
    var document = await HtmlHelpers.GetDocumentAsync( response );
    var table = document.QuerySelector( "#todoTable tbody" );
    table.Children.Should().HaveCount( todoArray.Length );
    foreach ( var row in table.Children )
    {
        row.Children[ 0 ].InnerHtml.Should( ).Contain( "Task " );
    }
}
```

