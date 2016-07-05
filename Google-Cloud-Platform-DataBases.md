### cloud.google.com

* Лицензия - платная. Цена зависит от использованного трафика.
* NoSQL, данные записываются и хранятся в JSON 

#### Пример кода, использующий Google Cloud Datastore на Java

 Программа извлекает и отображает IP-адреса посетителей.
```java
@SuppressWarnings("serial")
@WebServlet(name = "datastore", value = "")
public class DatastoreServlet extends HttpServlet {

  @Override
  public void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException,
      ServletException {
    // store only the first two octets of a users ip address
    String userIp = req.getRemoteAddr();
    InetAddress address = InetAddress.getByName(userIp);
    if (address instanceof Inet6Address) {
      // nest indexOf calls to find the second occurrence of a character in a string
      // an alternative is to use Apache Commons Lang: StringUtils.ordinalIndexOf()
      userIp = userIp.substring(0, userIp.indexOf(":", userIp.indexOf(":") + 1)) + ":*:*:*:*:*:*";
    } else if (address instanceof Inet4Address) {
      userIp = userIp.substring(0, userIp.indexOf(".", userIp.indexOf(".") + 1)) + ".*.*";
    }

    Datastore datastore = DatastoreOptions.defaultInstance().service();
    KeyFactory keyFactory = datastore.newKeyFactory().kind("visit");
    IncompleteKey key = keyFactory.kind("visit").newKey();

    // Record a visit to the datastore, storing the IP and timestamp.
    FullEntity<IncompleteKey> curVisit = FullEntity.builder(key)
        .set("user_ip", userIp).set("timestamp", DateTime.now()).build();
    datastore.add(curVisit);

    // Retrieve the last 10 visits from the datastore, ordered by timestamp.
    Query<Entity> query = Query.entityQueryBuilder().kind("visit")
        .orderBy(StructuredQuery.OrderBy.desc("timestamp")).limit(10).build();
    QueryResults<Entity> results = datastore.run(query);

    resp.setContentType("text/plain");
    PrintWriter out = resp.getWriter();
    out.print("Last 10 visits:\n");
    while (results.hasNext()) {
      Entity entity = results.next();
      out.format("Time: %s Addr: %s\n", entity.getDateTime("timestamp"),
          entity.getString("user_ip"));
    }
  }
}
```


#### Ссылки
 * [cloud DataStore](https://cloud.google.com/datastore/)
 * [using Cloud Datastore](https://cloud.google.com/appengine/docs/flexible/java/using-cloud-datastore)
 * [pricing](https://cloud.google.com/datastore/#pricing)
 

