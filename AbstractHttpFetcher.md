# Documentation

## `public abstract class AbstractHttpFetcher<D> implements HttpFetcher<D>`

This HttpFetcher will fetch a Http Request

## `protected Reader request(Methods method, HttpConnection uri) throws IOException`

Normal data request method that only return data

## `protected Reader request(Methods method, HttpConnection uri, int tries) throws IOException`

Normal data request method that only return data, try until max tries has been reached

## `protected Reader request(Methods method, D object, HttpConnection uri) throws IOException`

Data request method that give data and returns data

## `protected Reader request(Methods method, D object, HttpConnection uri, int tries) throws IOException`

Data request method that give data and returns data, try until max tries has been reached

## `@Override public <T> void get(HttpConnection url, Type type, Callback<T> callback)`

HTTP get method with async request

## `@Override public <T> T get(HttpConnection url, Type type) throws Exception`

HTTP get method with sync request

## `@Override public <T> void post(HttpConnection url, D data, Type type, Callback<T> callback)`

HTTP post method with async request

## `@Override public <T> T post(HttpConnection url, D data, Type type) throws Exception`

HTTP post method with sync request

## `@Override public <T> void put(HttpConnection url, D data, Type type, Callback<T> callback)`

HTTP put method with async request

## `@Override public <T> T put(HttpConnection url, D data, Type type) throws Exception`

HTTP put method with sync request

## `@Override public <T> void delete(HttpConnection url, D data, Type type, Callback<T> callback)`

HTTP delete method with async request

## `@Override public <T> T delete(HttpConnection url, D data, Type type) throws Exception`

HTTP delete method with sync request

## `protected abstract <T> T reader(Reader reader, Type type)`

Make sure the derived class know how to read the data for {@link Type}

## `protected abstract <T> T reader(Reader reader, Class<T> type)`

Make sure the derived class know how to read the data for {@link Class}

## `protected abstract String serialize(D object)`

Allow the data to be serialize by derived class

## `String value()`

The content type that will be used when sending data to the server

## `@SuppressWarnings("unchecked") public abstract static class AbstractBuilder<T, R extends AbstractBuilder> implements Builder<T>`

A abstract builder that will help in creating {@link AbstractBuilder}

## `public R executorService(ExecutorService executorService)`

Set the executor service for the callback function

## `public R maxTries(int maxTries)`

Set the max tries to fetch a resource before throwing an error
