####  Creating utopian service object
``` Java
System.setProperty("API_KEY", "your-key");
System.setProperty("API_KEY_ID", "your-key-id");

UtopianService service = new DefaultUtopianService();
```

#### 1. Get and print all moderator's names
``` Java
//Using JsonArray API
service
        .moderators()
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("account").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .moderators()
        .asJavaListType()
        .getAsync(moderators -> {
            for (Moderator moderator : moderators) {
                System.out.println(moderator.getAccount());
            }
        }, e -> {
            e.printStackTrace();
        });
    }
```
#### 2. Get and print all sponsor's names
``` Java
//Using JsonArray API
service
        .sponsors()
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("account").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .sponsors()
        .asJavaListType()
        .getAsync(sponsors -> {
            for (Sponsor sponsor : sponsors) {
                System.out.println(sponsor.getAccount());
            }
        }, e -> {
            e.printStackTrace();
        });
```
#### 3.  Get stats and print id
``` Java
//Using JsonObject API
service
        .stats()
        .asJsonObject()
        .getAsync(statsJson -> {
            System.out.println(statsJson.get("_id").getAsString());
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .stats()
        .asJavaType()
        .getAsync(stats -> {
            System.out.println(stats.getId());
        }, e -> {
            e.printStackTrace();
        });
```
#### 4.  Get moderator and print how many projects he/she moderated
``` Java
//Using JsonObject API
service
        .moderator("espoem")
        .asJsonObject()
        .getAsync(moderatorJson -> {
          System.out.println(moderatorJson.get("total_moderated").getAsString());
        }, e -> {
            e.printStackTrace();
        });
        
//Using java type mapping API
service
        .moderator("espoem")
        .asJavaType()
        .getAsync(moderator -> {
            System.out.println(moderator.getTotalModerated());
        }, e -> {
            e.printStackTrace();
        });
```
#### 5.  Get sponsor and print STEEM received
``` Java
//Using JsonObject API
service
        .sponsor("freedom")
        .asJsonObject()
        .getAsync(sponsorJson -> {
          System.out.println(sponsorJson.get("total_paid_rewards_steem").getAsDouble());
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .sponsor("freedom")
        .asJavaType()
        .getAsync(sponsor -> {
            System.out.println(sponsor.getTotalPaidRewardsSteem());
        },e -> {
            e.printStackTrace();
        });
```
#### 6.  Get first 50 posts titles in All category
``` Java
//Using JsonArray API
service
        .posts(new HashMap<>())
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("title").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .posts(new HashMap<>())
        .asJavaListType()
        .getAsync(posts -> {
            for (Post post : posts) {
                System.out.println(post.getTitle());
            }
        },  e -> {
            e.printStackTrace();
        });
```
#### 7.  Get first 5 posts titles in Tutorials category
``` Java
Map<String, Object> filterOptions = new HashMap<>();
filterOptions.put("sortBy", "created");
filterOptions.put("type", "tutorials");
filterOptions.put("limit", 5);

//Using JsonArray API
service
        .posts(filterOptions)
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("title").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .posts(filterOptions)
        .asJavaListType()
        .getAsync(posts -> {
            for (Post post : posts) {
                System.out.println(post.getTitle());
            }
        }, e -> {
            e.printStackTrace();
        });
```
#### 8.  Get post and check is reviewed or not
``` Java
//Using JsonObject API
service
        .post("kabooom", "utopian-java-v0-1-0-utopian-api-for-java-and-android")
        .asJsonObject()
        .getAsync(postJson -> {
            System.out.println(postJson.get("reviewed").getAsBoolean());            
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .post("kabooom", "utopian-java-v0-1-0-utopian-api-for-java-and-android")
        .asJavaType()
        .getAsync(post -> {
            System.out.println(post.isReviewed());
        }, e -> {
            e.printStackTrace();
        });
```
#### 9.  Get total posts count
``` Java
service
        .totalPostsCount()
        .getAsync(count -> {
            System.out.println("Total posts count: " + count);
        }, e -> {
            e.printStackTrace();
        });
```
#### 10.  Get post url
``` Java
service
        .postURL("40498539")
        .getAsync(url -> {
            System.out.println("URL of post: " + url);
        },e -> {
            e.printStackTrace();
        });
```
#### 11.  Get all posts by author
``` Java
//Using JsonArray API
service
        .postsByAuthor("kabooom", new HashMap<>())
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("title").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });
        
//Using java type mapping API
service
        .postsByAuthor("kabooom", new HashMap<>())
        .asJavaListType()
        .getAsync(posts -> {
            for (Post post : posts) {
                System.out.println(post.getTitle());
            }
        }, e -> {
            e.printStackTrace();
        });
```
#### 12.  Get posts on github repo "faob-dev/utopian.java"
``` Java
//Using JsonArray API
service
        .postsByGithubProject("faob-dev/utopian.java", new HashMap<>())
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("title").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });

//Using java type mapping API
service
        .postsByGithubProject("faob-dev/utopian.java", new HashMap<>())
        .asJavaListType()
        .getAsync(posts -> {
            for (Post post : posts) {
                System.out.println(post.getTitle());
            }
        }, e -> {
            e.printStackTrace();
        });
```
#### 13.  Get top projects
``` Java
//Example using JsonArray
service
        .topProjects(new HashMap<>())
        .asJsonArray()
        .getAsync(results -> {
            for (JsonElement result : results) {
              System.out.println(result.getAsJsonObject().get("_id").getAsString());
            }
        }, e -> {
            e.printStackTrace();
        });

//Example using java type mapping
service
        .topProjects(new HashMap<>())
        .asJavaListType()
        .getAsync(topProjects -> {
            for (Project project : topProjects) {
                System.out.println(project.getId());
            }
        }, e -> {
            e.printStackTrace();
        });
```
