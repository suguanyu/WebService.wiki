https://gist.github.com/leviwilson/2495636
```
    @Test
    public void itSucceedsWhenIncludingMillisecondsByDefault() {
        Date now = new Date();
        
        // I think this would fix the issue
        Gson gsonWithDateFormat = new GsonBuilder()
            .setDateFormat("yyyy-MM-dd HH:mm:ss.SSS")
            .create();
        
        final String jsonDate = gsonWithDateFormat.toJson(now, Date.class);
        
        assertThat(gsonWithDateFormat.fromJson(jsonDate, Date.class), is(now));
    }
```