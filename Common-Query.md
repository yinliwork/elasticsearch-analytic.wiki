This is a simple example of how to use Elasticsearch to analyze data.

# Common Usage

## Query

### Simple Query
```java
    @Test
    void test_query_data(){ // first query
        DefaultSearch<Object> search = new DefaultSearch<>();
        QueryBuilder<Object> main = new QueryBuilders<>()
                .common()
                .from(Arrays.asList("xiaohongshu_contents"))
                .limit(0, 10);
        QueryResult<YinliSearchResponse> result = search.search(main);
        String dsl = result.getData().getDsl();
        Assertions.assertNotNull(dsl);
        System.out.println(dsl);
    }
```
### Simple Query With Where
```java
    @Test
    void test_query_data_with_where() {
        DefaultSearch<Object> search = new DefaultSearch<>();
        QueryBuilder<Object> main = new QueryBuilders<>()
                .common()
                .from(Arrays.asList("xiaohongshu_contents"))
                .where(new WhereBuilder().like("content", "美味")) // fuzzy search
                .limit(0, 10);
        QueryResult<YinliSearchResponse> result = search.search(main);
        String dsl = result.getData().getDsl();
        Assertions.assertNotNull(dsl);
        System.out.println(dsl);
    }
```

