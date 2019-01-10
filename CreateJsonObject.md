**Important Note:** The library the documentation has moved to [www.mockneat.com](www.mockneat.com). The information found on this wiki is quite outdated. Please check the new site.

***

The following example covers the generation of random JSON in a given format. This might prove useful if you are planning to mock a REST API.

By default MockNeat doesn't support `json` transformation at MockUnit interface level. The solution is to work with one of the existing libraries. 

In our case we will work with [gson](https://github.com/google/gson). 

Example:

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Profile {
    Integer profileId;
    Date profileAdded;
}
```

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class UserProfile {
    String name;
    String userName;
    String email;
    List<Profile> profiles;
}
```

```java
MockNeat mockNeat = MockNeat.threadLocal();
Gson gson = new GsonBuilder()
                        .setPrettyPrinting()
                        .create();

String json = mockNeat
                     .reflect(UserProfile.class)
                     .field("name", mockNeat.names().full())
                     .field("userName", mockNeat.users())
                     .field("email", mockNeat.emails())
                     .field("profiles",
                                mockNeat.reflect(Profile.class)
                                        .field("profileId", mockNeat.ints().range(100, 1000))
                                        .field("profileAdded", mockNeat.localDates().toUtilDate())
                                        .list(2))
                     .map(gson::toJson) /* Transforms the UserProfile class into a 'pretty' json. */
                     .val();

System.out.println(json);
```

Possible Output:

```json
{
  "name": "Cecila Starbird",
  "userName": "moistben",
  "email": "randiexyst@hotmail.co.uk",
  "profiles": [
    {
      "profileId": 964,
      "profileAdded": "Mar 19, 1973 12:00:00 AM"
    },
    {
      "profileId": 854,
      "profileAdded": "Jun 3, 1978 12:00:00 AM"
    }
  ]
}
```
