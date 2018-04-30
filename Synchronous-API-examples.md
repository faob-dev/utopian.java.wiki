####  Creating utopian service object
``` Java
System.setProperty("API_KEY", "your-key");
System.setProperty("API_KEY_ID", "your-key-id");

UtopianService service = new DefaultUtopianService();
```

#### 1. Get and print all moderator's names
``` Java
//Using JsonArray API
JsonArray results = service
                .moderators()
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("account").getAsString());
}

//Using java type mapping API
List<Moderator> moderators = service
                .moderators()
                .asJavaListType()
                .get();

for (Moderator moderator : moderators) {
    System.out.println(moderator.getAccount());
}
```
#### 2. Get and print all sponsor's names
``` Java
//Using JsonArray API
JsonArray results = service
                .sponsors()
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("account").getAsString());
}

//Using java type mapping API
List<Sponsor> sponsors = service
                .sponsors()
                .asJavaListType()
                .get();

for (Sponsor sponsor : sponsors) {
    System.out.println(sponsor.getAccount());
}
```
#### 3.  Get stats and print id
``` Java
//Using JsonObject API        
JsonObject statsJson = service
                .stats()
                .asJsonObject()
                .get();

System.out.println(statsJson.get("_id").getAsString());

//Using java type mapping API
Stats stats = service
                .stats()
                .asJavaType()
                .get();

System.out.println(stats.getId());
```
#### 4.  Get moderator and print how many projects he/she moderated
``` Java
//Using JsonObject API
JsonObject moderatorJson = service
                .moderator("espoem")
                .asJsonObject()
                .get();

System.out.println(moderatorJson.get("total_moderated").getAsString());

//Using java type mapping API
Moderator moderator = service
                .moderator("espoem")
                .asJavaType()
                .get();

System.out.println(moderator.getTotalModerated());
```
#### 5.  Get sponsor and print STEEM received
``` Java
//Using JsonObject API
JsonObject sponsorJson = service
                .sponsor("freedom")
                .asJsonObject()
                .get();

System.out.println(sponsorJson.get("total_paid_rewards_steem").getAsDouble());

//Using java type mapping API
Sponsor sponsor = service
                .sponsor("freedom")
                .asJavaType()
                .get();

System.out.println(sponsor.getTotalPaidRewardsSteem());
```
#### 6.  Get first 50 posts titles in All category
``` Java
//Using JsonArray API
JsonArray results = service
                .posts(new HashMap<>())
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("title").getAsString());
}

//Using java type mapping API
List<Post> posts = service
                .posts(new HashMap<>())
                .asJavaListType()
                .get();

for (Post post : posts) {
    System.out.println(post.getTitle());
}
```
#### 7.  Get first 5 posts titles in Tutorials category
``` Java
Map<String, Object> filterOptions = new HashMap<>();
filterOptions.put("sortBy", "created");
filterOptions.put("type", "tutorials");
filterOptions.put("limit", 5);

//Using JsonArray API
JsonArray results = service
                .posts(filterOptions)
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("title").getAsString());
}

//Using java type mapping API
List<Post> posts = service
                .posts(filterOptions)
                .asJavaListType()
                .get();

for (Post post : posts) {
    System.out.println(post.getTitle());
}
```
#### 8.  Get post and check is reviewed or not
``` Java
//Using JsonObject API
JsonObject postJson = service
                .post("kabooom", "utopian-java-v0-1-0-utopian-api-for-java-and-android")
                .asJsonObject()
                .get();

System.out.println(postJson.get("reviewed").getAsBoolean());

//Using java type mapping API
Post post = service
                .post("kabooom", "utopian-java-v0-1-0-utopian-api-for-java-and-android")
                .asJavaType()
                .get();

System.out.println(post.isReviewed());
```
#### 9.  Get total posts count
``` Java
int count = service
                .totalPostsCount()
                .get();

System.out.println("Total posts count: " + count);
```
#### 10.  Get post url
``` Java
String url = service
                .postURL("40498539")
                .get();

System.out.println("URL of post: " + url);
```
#### 11.  Get all posts by author
``` Java
//Using JsonArray API
JsonArray results = service
                .postsByAuthor("kabooom", new HashMap<>())
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("title").getAsString());
}

//Using java type mapping API
List<Post> posts = service
                .postsByAuthor("kabooom", new HashMap<>())
                .asJavaListType()
                .get();

for (Post post : posts) {
    System.out.println(post.getTitle());
}
```
#### 12.  Get posts on github repo "faob-dev/utopian.java"
``` Java
//Using JsonArray API
JsonArray results = service
                .postsByGithubProject("faob-dev/utopian.java", new HashMap<>())
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("title").getAsString());
}

//Using java type mapping API
List<Post> posts = service
                .postsByGithubProject("faob-dev/utopian.java", new HashMap<>())
                .asJavaListType()
                .get();

for (Post post : posts) {
    System.out.println(post.getTitle());
}
```
#### 13.  Get top projects
``` Java
//Example using JsonArray
JsonArray results = service
                .topProjects(new HashMap<>())
                .asJsonArray()
                .get();

for (JsonElement result : results) {
    System.out.println(result.getAsJsonObject().get("_id").getAsString());
}

//Example using java type mapping
List<Project> topProjects = service
                .topProjects(new HashMap<>())
                .asJavaListType()
                .get();

for (Project project : topProjects) {
    System.out.println(project.getId());
}
```