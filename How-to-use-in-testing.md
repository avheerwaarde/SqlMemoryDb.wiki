# How to use in testing
The idea of this library has always been as a replacement for `SqlConnection`. The easiest way to achieve this is by using a factory pattern to create an instance of `DbConnection`, that will return either a `SqlConnection` or `MemoryDbConnection` instance. 

As the SOLID software principles dictate, we should create an interface for the factory and use two implementations. Use the `SqlConnectionFactory` in normal use and switch to `MemoryDbConnection` for (unit, integration or end-to-end) testing. 

The interface, IDbConnectionFactory: 
```C#
public interface IDbConnectionFactory
{
    DbConnection Create( );
}
```
The implementation for SqlConnection:
```C#
public class SqlConnectionFactory : IDbConnectionFactory
{
    private readonly string _ConnectionString;

    public SqlConnectionFactory( IConfiguration configuration )
    {
        _ConnectionString = configuration.GetConnectionString( "MyDbConnection" );
    }

    public DbConnection Create( )
    {
        return new SqlConnection( _ConnectionString );
    }
}
```
The implementation for MemoryDbConnection:
```C#
    public class MemoryDbConnectionFactory : IDbConnectionFactory
    {
        public DbConnection Create( )
        {
            return new MemoryDbConnection(  );
        }
    }
```
  